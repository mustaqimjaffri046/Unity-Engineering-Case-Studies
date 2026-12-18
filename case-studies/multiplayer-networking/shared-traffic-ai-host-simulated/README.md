# One city, one traffic: sharing single-player traffic AI across phones in Photon Fusion

**Project:** The AutoVerse, a multiplayer open-world mobile game (Unity 6, Android/iOS)
**My role:** I designed and shipped the system (AI-assisted development), tested it on phones, and used a record-and-replay harness I built for it.
**Stack:** Unity 6000.0 · C# · Photon Fusion 2 (Shared Mode, master client) · Gley Traffic System

| | |
|---|---|
| Traffic cars shared per room | up to **32** (plus up to 32 townspeople the host is moving) |
| Size of one car's state | **12 bytes** (all 32 cars: 384 bytes) |
| Traffic lights and walking NPCs sent over the network | **none**: a shared room clock drives them identically everywhere |
| What happens when the host leaves | the next player takes over and the street **keeps flowing** |
| Traffic AI rewritten for multiplayer | **no**: the single-player AI runs on the host |

---

## 1. Context
The AutoVerse city is full of AI traffic and pedestrians from a third-party traffic system (Gley). It was built for **single-player**: it spawns cars around the camera, drives them along waypoints, and switches its own traffic lights.

When multiplayer was added (see [the retrofit case study](../multiplayer-retrofit-adapter-layer/README.md)), **every phone still ran its own traffic**.

## 2. The problem
With separate traffic on each phone:
- players saw **different cars in different places** at the same junction;
- a crash on one screen **made no sense on the other**. One player hit a car that, for their friend, wasn't there;
- traffic lights and pedestrians were out of step between phones.

The world needed **one traffic** that everyone sees, on a mobile bandwidth budget, in Fusion **Shared Mode** where there is no server to run it.

## 3. Design: the host simulates, everyone else follows

```mermaid
flowchart LR
    subgraph Host["Host phone (Fusion master client)"]
        G["Gley traffic AI<br/>(unchanged single-player system)"]
        Cams["Cameras: host + every other player<br/>(from their coarse positions)"]
        W["Room world object<br/>clock · 32 cars · 32 people"]
        Cams --> G --> W
    end
    subgraph Others["Every other phone"]
        Off["Own traffic manager: OFF"]
        F["Follower<br/>own copies of car 0..31 moved to match"]
    end
    W -- "networked state (Global interest)" --> F
    F -- "'my car hit traffic car 7'<br/>(reliable data)" --> Host
```

### 3.1 Reuse the AI: every player becomes a "camera"
Gley spawns and despawns cars **around its cameras**. On the host, I pass Gley **one extra viewpoint per other player**, taken from their coarse position (whole metres, which every player sends to everyone). Traffic now comes and goes **around every player**, and the AI itself didn't change.

### 3.2 Slot *i* is the same car everywhere
Every phone builds the traffic pool **in the same order**, so slot *i* is the same model on every screen, and the network only needs to send **state**, never which model a car is. A **fingerprint** of the pool is sent as well. A phone whose pool differs (for example, a different build) **keeps its own local traffic** and logs a warning, instead of drawing the wrong cars.

### 3.3 Don't send what can be computed: a room clock
The world object carries one **room clock** (network ticks since the room began). Traffic lights and waypoint walkers are driven from that clock, so they are **identical on every phone without being sent at all**. Only the few townspeople the host is actively moving (running away, knocked down, shot) take space in the state.

## 4. Implementation details

### 4.1 Twelve bytes per car
| Field | Type | Encoding |
|---|---|---|
| Position | 3 × `short` | **decimetres**, enough for a city ±3 km across |
| Heading | `byte` | 256 steps per turn (about 1.4°) |
| Nose pitch, front-wheel steer | 2 × `sbyte` | **half degrees** |
| Speed | `byte` | **quarter metres per second** |
| Flags | `byte` | active, brake, reverse, left/right indicator, skid, horn, driver shout |
| Spawn counter | `byte` | goes up when a car is placed somewhere new |

The **spawn counter** tells followers that a car was **re-spawned**, not that it drove. They then **snap** to the new spot instead of sliding the car across the city. The **horn** and **shout** flags are edge-triggered: a follower plays the sound when the bit turns on.

### 4.2 Followers: interpolate, then predict ahead
On other phones, Gley's own traffic manager is **off**. Each of their copies of car *i* is made **kinematic** (its physics and front trigger switched off, since driving decisions are the host's) and moved every frame:

1. **Interpolate** between Fusion's two latest snapshot buffers of the car array (`TryGetSnapshotsBuffers` plus its alpha), blending only if the car is active in both and the **spawn counter didn't change**.
2. **Predict ahead** along the car's own heading and speed by the **network lead time**.
3. Turn the wheels, set brake, reverse and indicator lights, and drive the engine sound from the speed.
4. Draw only cars within **350 m** of the camera.

#### The bug: traffic lagged behind where it really was
Fusion draws remote state **a little late**: the trip through Photon's relay plus the interpolation buffer. At city speeds that's a visible gap, so players hit cars that weren't quite where they appeared.

**Fix:** measure that delay **from Fusion's own clocks every frame**, **smooth** it so it follows the connection without jumping, **cap** it (0.3 s by default; 0 switches prediction off), and move every remote car **ahead along its own speed** by that much. The same lead time is used for remote players and townspeople, so everything moves in step.

```mermaid
flowchart LR
    S1["snapshot A"] --> L["lerp by alpha<br/>(skip if spawn counter changed)"]
    S2["snapshot B"] --> L
    L --> P["+ forward * speed * lead<br/>lead = Fusion delay, smoothed, ≤ 0.3 s"]
    P --> D["kinematic copy of car i"]
```

### 4.3 Crashes: detected where they happen, applied by the host
A player's own car is simulated on **their** phone, so contact is detected there:
- **Player's car hits traffic car 7** → reliable message to the host → the **host's** car 7 is shoved and skids (capped to what one hit could do) → everyone sees it.
- **Traffic car runs a player over** on their screen → the player is thrown **at once** locally, and the host's car skids to a stop.
- On other phones, the copies are kinematic and moved into place rather than pushed by physics, so on their own they would never knock anyone over. Each visible copy is therefore **box-tested** against the local player on foot, who is thrown the same way as in single-player.

### 4.4 When the host leaves, the traffic stays
The world object is a **master-client object**: Fusion hands it to the next player when the host leaves. That phone turns its followed copies back into **real Gley traffic at the same spots**, with physics and triggers restored, and carries on as the new host. A player who leaves the room does the same with their copies.

**The bug this fixed:** traffic **vanished** when the host left, because every follower's own traffic was off and nobody was writing the world any more.

```mermaid
sequenceDiagram
    participant H as Host (master client)
    participant N as Next player
    participant O as Others
    H-->>O: world state every tick
    Note over H: leaves the room
    Note over N: Fusion makes N the master client
    N->>N: followed copies → real Gley traffic, same spots
    N->>N: add the remaining players as cameras
    N-->>O: world state every tick (street keeps flowing)
```

### 4.5 Testing traffic with one phone: record and replay
Multiplayer bugs are slow to reproduce with several phones, so I built a harness I used throughout:
- **Record:** as host, record exactly what this phone writes into the room's world.
- **Replay:** outside a room, play the recording back **through the follower code** (traffic manager off, copies moved), the same path another phone takes.
- **Scripted scenario:** join an unlisted test room, record, disturb pedestrians, leave, replay, and print a report.
- **Remote-player test:** add a pretend player at a road about **500 m away** and check that traffic starts appearing there too.

## 5. Code examples
Small, standalone versions of the techniques, written for this repository.

### Packing a car into 12 bytes
```csharp
using Fusion;
using UnityEngine;

public struct NetCar : INetworkStruct
{
    public short X, Y, Z;      // decimetres
    public byte  Yaw;          // 256 steps per turn
    public sbyte Pitch, Steer; // half degrees
    public byte  Speed;        // quarter m/s
    public byte  Flags;        // bit 0 active, 1 brake, 2 reverse, 3/4 blinkers, 5 skid, 6 horn
    public byte  Spawn;        // bumps on teleport: followers snap instead of sliding

    public const byte Active = 1, Brake = 2, Reverse = 4;

    static short Dm(float m) => (short)Mathf.Clamp(Mathf.RoundToInt(m * 10f), short.MinValue, short.MaxValue);
    static byte  Angle(float deg) => (byte)(Mathf.RoundToInt(Mathf.Repeat(deg, 360f) / (360f / 256f)) & 0xFF);
    static sbyte Half(float deg) => (sbyte)Mathf.Clamp(Mathf.RoundToInt(Mathf.DeltaAngle(0f, deg) * 2f), -128, 127);

    public void Write(Vector3 pos, Quaternion rot, float steerDeg, float signedSpeed, byte flags)
    {
        X = Dm(pos.x); Y = Dm(pos.y); Z = Dm(pos.z);
        Vector3 e = rot.eulerAngles;
        Yaw = Angle(e.y); Pitch = Half(e.x); Steer = Half(steerDeg);
        Speed = (byte)Mathf.Clamp(Mathf.RoundToInt(Mathf.Abs(signedSpeed) * 4f), 0, 255);
        Flags = (byte)(flags | Active | (signedSpeed < 0f ? Reverse : 0));
    }

    public Vector3    Position => new Vector3(X, Y, Z) * 0.1f;
    public Quaternion Rotation => Quaternion.Euler(Pitch * 0.5f, Yaw * (360f / 256f), 0f);
    public float      SignedSpeed => Speed * 0.25f * ((Flags & Reverse) != 0 ? -1f : 1f);
}
```

### The room's world: one master-client object, sent to everyone
```csharp
public class RoomTraffic : NetworkBehaviour   // spawned as a master-client object, Global interest
{
    public const int MaxCars = 32;

    [Networked] public int ClockTicks { get; set; }              // drives lights & walkers everywhere
    [Networked] public int PoolFingerprint { get; set; }         // which model is in which slot
    [Networked, Capacity(MaxCars)] public NetworkArray<NetCar> Cars => default;

    public override void FixedUpdateNetwork()
    {
        if (!HasStateAuthority) return;                          // only the host writes
        ClockTicks++;
        for (int i = 0; i < MaxCars; i++)
            Cars.Set(i, LocalTraffic.ReadCar(i));               // from the unchanged single-player AI
    }
}
```

### Follower: interpolate, then predict by the measured lead
```csharp
void FollowCar(int i, NetCar a, NetCar b, float alpha, float lead, Transform copy)
{
    bool blend = (a.Flags & NetCar.Active) != 0 && a.Spawn == b.Spawn;   // re-spawned → snap
    Vector3    pos = blend ? Vector3.Lerp(a.Position, b.Position, alpha) : b.Position;
    Quaternion rot = blend ? Quaternion.Slerp(a.Rotation, b.Rotation, alpha) : b.Rotation;
    float    speed = blend ? Mathf.Lerp(a.SignedSpeed, b.SignedSpeed, alpha) : b.SignedSpeed;

    pos += rot * Vector3.forward * (speed * lead);   // drawn late by `lead` seconds: catch up
    copy.SetPositionAndRotation(pos, rot);           // the copy is kinematic on followers
}
```
`lead` comes from Fusion's own timing (how far behind remote state is drawn), smoothed every frame and capped, for example `Mathf.Min(smoothedDelay, 0.3f)`.

## 6. Results
- **One shared traffic per room**: the same cars in the same places on every phone, with crashes that make sense to everyone.
- **12 bytes per car**, and **no bandwidth at all** for traffic lights and waypoint walkers.
- Remote cars appear **where they really are**, not a fraction of a second behind.
- When the host leaves, the **street keeps flowing**.
- The **single-player traffic AI is unchanged**: it runs on the host, with other players as extra cameras.
- Developed with a **record-and-replay harness**, so the follower path could be tested on one device.

## 7. Lessons
1. **Reuse the single-player AI on one machine** instead of making every agent a network object. Here, "other players are extra cameras" was all the AI needed.
2. **Send state, not identity.** If every client builds the same pool in the same order, a slot index is the identity. Protect it with a fingerprint.
3. **Derive whatever can be derived.** A shared clock replaces every traffic light and waypoint walker on the wire.
4. **Pack for the real range**: decimetres, half degrees, quarter metres per second, bit flags.
5. **Interpolated state is always late.** Measure the delay and predict ahead by it, capped, or players will collide with ghosts.
6. **Plan for the host leaving.** Followers must be able to turn back into the real simulation at the same spots.
7. **Build a replay harness** for networked systems. Reproducing bugs with several phones is slow; replaying recorded state on one device is fast.

## 8. Reusable checklist
- [ ] One authority runs the AI; the others follow kinematic copies.
- [ ] Identical pool order on every client, plus a fingerprint check.
- [ ] Shared clock for anything deterministic (lights, patrols).
- [ ] Compact struct, with a spawn counter so teleports snap.
- [ ] Interpolation plus measured, capped lead prediction.
- [ ] Interactions detected locally and applied by the authority.
- [ ] Host-leave handover back to real simulation.
- [ ] Record/replay harness for single-device testing.
