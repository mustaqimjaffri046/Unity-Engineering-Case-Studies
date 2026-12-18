# Four players, one car: race-free seat arbitration in Photon Fusion Shared Mode

**Project:** The AutoVerse, a multiplayer open-world mobile game (Unity 6, Android/iOS)
**My role:** I designed and shipped the system (AI-assisted development) and tested it on **3 physical phones plus ParrelSync** editor clones.
**Stack:** Unity 6000.0 · C# · Photon Fusion 2 (Shared Mode) · ParrelSync

> *Video coming soon. Until then, the diagrams below show the protocol.*

| | |
|---|---|
| Players per car | Up to **4** (driver + front + rear left + rear right) |
| Who can sit where | Anyone may take any free seat in any car, **including the wheel of a parked car someone else left** |
| Two players tap the same seat at the same moment | **Exactly one** gets it. The other sees "Someone just took that seat." |
| Transport for requests and answers | **Networked state**, after both RPCs and reliable messages failed in testing |

---

## 1. Context
The AutoVerse started as a single-player game. Multiplayer was added later with Photon Fusion 2 in **Shared Mode**: there is no authoritative server, and every player has **state authority** over their own objects.

Cars came from the single-player game, so **every phone has its own copy of every car** in the scene. Multiplayer had to make those copies behave like **one shared car**.

## 2. The problem
Players wanted to ride together: one drives, friends sit in the other seats, and anyone can take over the wheel of a car someone parked. That raises three hard questions in Shared Mode:

1. **Whose car is it right now?** Only one phone can run the real car physics. The others must draw it.
2. **Who decides who gets a seat?** With no server, two players tapping the same seat at the same moment can both "win" locally.
3. **How do the messages get there?** A seat request that gets lost leaves a player stuck waiting at a car door.

## 3. Design: the "holder" decides
I gave every car a **holder**: the one phone that runs the working car (driving it, or with it parked). Every other phone draws a visual replica.

- A car is identified by **(owner, key)**: the player whose car it first was, and the vehicle's scene name. It keeps its owner even when someone else holds it, so it can be handed on or back.
- **All seat requests go to the holder, and only the holder decides.** One decider means two players can never get the same seat.
- **Taking the wheel moves the car to the new driver's phone.** The holder releases its copy, and the answer carries the car's exact **position and rotation**, so the new driver's phone creates its copy at the same spot and becomes the new holder.

```mermaid
flowchart LR
    subgraph A["Phone A (holder)"]
        CarA["Working car<br/>(physics)"]
    end
    subgraph B["Phone B"]
        RepB["Replica<br/>(visual only)"]
    end
    subgraph C["Phone C"]
        RepC["Replica<br/>(visual only)"]
    end
    CarA -- "pose, speed, doors<br/>(networked state)" --> RepB
    CarA -- "pose, speed, doors" --> RepC
    RepB -. "seat request" .-> CarA
    RepC -. "seat request" .-> CarA
```

## 4. The debugging story: two transports failed before one worked

### Attempt 1: Fusion RPCs → `MethodAccessException`
The networking code lives in its **own assembly** (an `.asmdef`), separate from the game. With Fusion 2.1, RPC calls from that assembly failed at runtime with a **`MethodAccessException`**: Fusion's code weaver turns every RPC call into a call to an internal Fusion method, which Unity's Mono runtime refuses to call from another assembly. So the project uses **Fusion reliable data** (`SendReliableDataToPlayer`) for one-off messages instead. It works for chat, combat hits and NPC events.

### Attempt 2: reliable data → every seat request went unanswered
The seat requests were first sent as reliable data too. In a **3-phone test**, **every request went unanswered**, even though the same transport works elsewhere in the game.

**I didn't find the root cause.** Instead, I changed the design so it doesn't depend on a one-shot message arriving at all.

### Attempt 3: requests and answers as networked state ✅
Positions always arrived, because networked state is **re-sent until every client has the latest value**. So I put requests and answers **into each player's networked state**, next to their position:

- Each player's presence object has one **`Ask`** field: *car, seat, request id*.
- Each holder's presence object has a small **ring buffer of 6 `Answers`**: *to whom, which request id, which seat, the answer, and the car pose (for the wheel)*.

Every phone reads everyone else's presence every frame. A request is "sent" by writing your own `Ask`, and an answer by writing a slot in your own `Answers`. No message can be lost, because the state keeps being synced until it arrives.

> **Lesson:** when a one-shot message is critical and flaky, turn it into **state**. State syncs converge; messages can be lost.

## 5. Implementation details

### 5.1 The protocol
```mermaid
sequenceDiagram
    participant B as Phone B (asker)
    participant A as Phone A (holder)
    Note over B: tap "DRIVER" on A's parked car
    B->>B: Ask = {car, seat 0, id 17}  (own networked state)
    A->>A: sees B.Ask.id 17 ≠ last answered for B
    A->>A: Decide(): car not driven, no live grant → Granted
    A->>A: hold the grant for 4 s, release own copy of the car
    A->>A: Answers[cursor] = {to B, id 17, seat 0, Granted, pose}
    B->>B: finds its answer in A.Answers (to = B, id = 17)
    B->>B: spawn the car at that pose, sit at the wheel → B is now the holder
```

- **Request ids** go 1..255 and wrap (0 means "no request"). The holder remembers the **last id it answered for each asker**, so a request that stays in state for many frames is answered **exactly once**.
- **Answers are matched** by recipient, id and seat, so a stale answer can't be taken for a new request.
- **Timeout:** if no answer arrives within **6 seconds**, the asker gives up and shows "No answer - try again."
- **Typed refusals** give the player a clear reason: `Taken`, `SomeoneDriving`, `Moving` (over **2.5 m/s**), `Gone`.

### 5.2 Passenger seats: sit first, ask in the background
Waiting a network round-trip before sitting down feels slow. So **passenger seats are optimistic**: the player sits down at once, and the request still goes to the holder. Only if the holder refuses (two players took that seat at the same moment) does the later one **get out again**, with a notice. The driver's seat is never optimistic, because it moves the car between phones.

```mermaid
sequenceDiagram
    participant B as Phone B
    participant A as Phone A (holder)
    participant C as Phone C
    B->>B: sits in REAR LEFT at once, Ask id 4
    C->>C: sits in REAR LEFT at once, Ask id 9
    A->>A: B's request first → Granted, hold grant 4 s
    A->>A: C's request → grant held for B → Taken
    A-->>B: Granted (nothing changes)
    A-->>C: Taken
    C->>C: gets out: "Someone just took that seat."
```

### 5.3 Why grants are held for 4 seconds
When the holder grants a seat, the new occupant's **own** state ("I'm in seat 2 of this car") takes a moment to reach the holder. Without a reservation, a second request arriving in that window would see the seat as free and be granted too. Each grant is therefore **held for 4 seconds**, enough time for the occupant's state to arrive and become the source of truth.

### 5.4 Who sits where is derived, not stored
No phone keeps a seat table that could go out of sync. Each player's presence says **what they drive** or **which car and seat they ride in**. The occupants of any car are **read from all players' presence** each frame, and the driver is whoever holds the car and is driving it. If a player leaves the room, their seat is freed automatically, because their presence is gone.

## 6. Code example
A small, standalone version of the "request/answer as networked state" pattern, written for this repository. It assumes one `SeatProtocol` on each player's networked presence object, with state authority on that player.

```csharp
using Fusion;
using UnityEngine;

public struct SeatAsk : INetworkStruct
{
    public NetworkId Car;   // the car being asked about
    public byte Seat;       // 0 = driver
    public byte Id;         // 1..255, new per request; 0 = none
}

public struct SeatAnswer : INetworkStruct
{
    public PlayerRef To;
    public byte Id;
    public byte Seat;
    public byte Result;     // 0 = granted, otherwise a refusal reason
}

public class SeatProtocol : NetworkBehaviour
{
    public const int AnswerSlots = 6;

    [Networked] public SeatAsk Ask { get; set; }                                    // written by this player
    [Networked, Capacity(AnswerSlots)] public NetworkArray<SeatAnswer> Answers => default; // written by this player as holder
    [Networked] public byte AnswerCursor { get; set; }

    static byte lastId;

    /// Asker: "send" a request by writing our own state. It is synced until it arrives.
    public void RequestSeat(NetworkId car, byte seat)
    {
        if (!HasStateAuthority) return;
        lastId = (byte)(lastId % 255 + 1);
        Ask = new SeatAsk { Car = car, Seat = seat, Id = lastId };
    }

    /// Holder: answer a request by writing the next slot of our own ring buffer.
    public void WriteAnswer(PlayerRef to, SeatAsk ask, byte result)
    {
        if (!HasStateAuthority) return;
        int slot = AnswerCursor % AnswerSlots;
        Answers.Set(slot, new SeatAnswer { To = to, Id = ask.Id, Seat = ask.Seat, Result = result });
        AnswerCursor = (byte)((slot + 1) % AnswerSlots);
    }

    /// Asker: look for our answer in the holder's state.
    public static bool TryReadAnswer(SeatProtocol holder, PlayerRef me, SeatAsk mine, out byte result)
    {
        for (int i = 0; i < AnswerSlots; i++)
        {
            SeatAnswer a = holder.Answers[i];
            if (a.To == me && a.Id == mine.Id && a.Seat == mine.Seat) { result = a.Result; return true; }
        }
        result = 0;
        return false;
    }
}
```

The holder side, run every frame on the phone that holds the car:

```csharp
// Answer each asker exactly once per request id.
readonly Dictionary<PlayerRef, byte> lastAnswered = new();

void AnswerRequests(SeatProtocol me, IEnumerable<(PlayerRef player, SeatProtocol presence)> others)
{
    foreach (var (player, p) in others)
    {
        SeatAsk ask = p.Ask;
        if (ask.Id == 0 || !IHoldCar(ask.Car)) continue;
        if (lastAnswered.TryGetValue(player, out byte done) && done == ask.Id) continue;

        lastAnswered[player] = ask.Id;
        byte result = Decide(player, ask);   // free? not moving? no live grant for someone else?
        me.WriteAnswer(player, ask, result);
    }
}
```

## 7. Results
- **Up to 4 players per car**, with driver handoff between phones and passengers seated in the right seats on every screen.
- **No double-booked seats**, including two taps at the same moment.
- **No lost requests**: state-based requests either get an answer or time out cleanly after 6 s with a clear message.
- Verified on **3 physical phones**, with **ParrelSync** clones for fast iteration in the editor.

## 8. Lessons
1. **In Shared Mode, pick one decider per shared object.** Here the holder decides, and that alone removes most races.
2. **Turn critical one-shot messages into state** when message delivery is flaky. Sync converges; messages can be lost.
3. **Give every request an id, and answer each id once.** State is seen many frames in a row, so de-duplication is essential.
4. **Reserve what you grant** until the grantee's own state confirms it, to close the propagation window.
5. **Be optimistic where a refusal is cheap** (a passenger seat) and strict where it isn't (taking the wheel moves the car).
6. **Derive shared facts** (who sits where) from each player's own state, so a player leaving cleans up automatically.
7. **Be honest about unknowns.** I never found why the reliable-data seat messages were lost. The state-based design made the answer unnecessary, but that is still an open question worth investigating.
8. **Fusion 2.1 + separate assemblies:** if RPCs throw `MethodAccessException`, check whether the RPC call sits in another `.asmdef` from the one Fusion weaves.

## 9. Reusable checklist
- [ ] One authority (holder) per shared object; everyone else asks.
- [ ] Requests carry an id; answers name recipient and id.
- [ ] The holder de-duplicates per asker; the asker times out.
- [ ] Grants are reserved until confirmed by the grantee's state.
- [ ] Transfer of authority carries the exact pose.
- [ ] Occupancy derived from player state, not stored separately.
- [ ] Tested on physical devices, not only editor clones.
