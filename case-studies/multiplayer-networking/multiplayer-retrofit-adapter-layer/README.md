# Adding Photon Fusion multiplayer to a finished single-player game without rewriting it

**Project:** The AutoVerse, an open-world mobile game (Unity 6, Android/iOS)
**My role:** I designed and shipped the multiplayer layer (AI-assisted development) and tested it on physical phones.
**Stack:** Unity 6000.0 · C# · Photon Fusion 2 (Shared Mode) · Photon Voice · Opsive Ultimate Character Controller · Realistic Car Controller · assembly definitions

![Two players in the same city room. The other player is waving with an emote.](images/two-players-city.jpg)
*Two phones in one room: the other player (centre, waving) is drawn as a lightweight networked stand-in. Their name tag is blurred.*

| | |
|---|---|
| Networking code | Its own assembly: **31 files, about 9,400 lines**, which **never references game code** |
| Game-side adapters | **25 files, about 8,100 lines**, in one folder |
| Existing single-player scripts touched | **16 files, about 31 lines** (mostly "am I in a room?" checks) |
| Third-party character and vehicle packages modified | **None** |
| Multiplayer switched off | The game runs exactly as before; the bootstrap does nothing |

---

## 1. Context
The AutoVerse was built as a **single-player** game: an Opsive third-person character, Realistic Car Controller vehicles, traffic and pedestrian AI, missions, mini-games, a wardrobe and combat. Then the client wanted **multiplayer**: rooms, seeing other players, chat and voice, combat, shared traffic, and riding in each other's cars.

## 2. The problem
The obvious route is to make the player, the cars and the AI into Fusion network objects. Here that was risky:
- **Opsive and RCC weren't built for Fusion.** Making them networked means changing third-party code that the whole game relies on, and making upgrades painful.
- **The single-player game already worked and had to stay intact.** Multiplayer was an addition, and it needed an off switch.
- **No game servers.** Fusion **Shared Mode** has no authoritative server to host or pay for, but every client then owns its own objects, which shapes the whole design.

## 3. The design: a network layer that only talks through interfaces

```mermaid
flowchart LR
    subgraph Game["Game assembly (single-player code)"]
        Opsive["Opsive character"]
        RCC["RCC cars"]
        AI["Traffic / NPC AI"]
        Missions["Missions, combat, HUD"]
        subgraph Adapters["NetBridge adapters (25 files)"]
            PS["PlayerSource<br/>reads the Opsive player"]
            AF["AvatarFactory<br/>builds stand-ins"]
            Cars["Cars, Combat, NPC world,<br/>Safety, InputGate..."]
        end
        Boot["NetBridgeBootstrap"]
    end
    subgraph Net["Autoverse.Network assembly (Fusion + Photon Voice only)"]
        Bridge["NetworkBridge<br/>15 interfaces"]
        Mgr["AutoVerseNetworkManager<br/>(one NetworkRunner)"]
        Presence["NetworkPlayerPresence<br/>(Global)"]
        Avatar["NetworkPlayerAvatar<br/>(area of interest)"]
    end
    PS -.reads.-> Opsive
    Cars -.reads/drives.-> RCC
    Cars -.reads/drives.-> AI
    Boot -->|"registers adapters at start-up"| Bridge
    Mgr --> Presence
    Mgr --> Avatar
    Avatar -->|"ILocalPlayerSource"| Bridge
    Presence -->|"ILocalIdentitySource, ILocalLookSource"| Bridge
```

### The rules
1. **The network assembly references only Fusion, Photon Voice, UI and a small content assembly.** It cannot see Opsive, RCC or any gameplay class, so the compiler enforces the boundary.
2. **Everything it needs from the game goes through an interface**: read the local player, build a remote stand-in, build a car replica, local combat, the NPC world, cars and seats, input blocking, player safety (mute/block), portraits.
3. **The game provides adapters** in one folder (`NetBridge`). A bootstrap registers them at start-up, after the game's content has downloaded. **If multiplayer is switched off in config, the bootstrap does nothing**, and the game is pure single-player.
4. **The existing code is read, not changed.** The player adapter reads the Opsive character's position (from the car or bike while driving) and its animator every network tick. The character itself is never touched.
5. **Other players are lightweight stand-ins**, not full Opsive characters: a model, an animator fed with networked values, the chosen outfit, a name tag and a 3D voice source.

## 4. Implementation details

### 4.1 One entry point to the network
`AutoVerseNetworkManager` owns **the only `NetworkRunner`** and survives scene loads. Everything else asks it to join or leave, and nothing else creates runners. That single owner is also where reconnect, room PINs and the room browser live.

### 4.2 Two kinds of player state, two interest settings
| Object | Interest | What it carries | Why |
|---|---|---|---|
| `NetworkPlayerPresence` | **Global** (everyone) | name, look, health, weapon, seats, **coarse position (whole metres)** | The player list, name tags and seats work even for far-away players. It changes rarely, so it costs almost nothing after the first send. |
| `NetworkPlayerAvatar` | **Area of interest** (nearby only) | position, rotation, velocity, turn rate, animation values, vehicle | The expensive per-tick data goes only to players who can see you. |

The coarse position in the global object lets the room's host run traffic and pedestrians around **every** player, even ones too far away for their detailed avatar to reach the host.

### 4.3 The bug: other players "rocked back and forth"
On phones, remote players visibly **rocked back and forth** while walking and driving.

**Root cause:** the character moves in **physics steps at 50 Hz**, but state is sent on **network ticks at 32 Hz**. Some ticks contain one physics step and some contain two, so **a speed calculated from the change in position jumps** from tick to tick. Smoothing that noisy speed produced the rocking.

**Fix:**
1. **Send the real velocity** (the character controller's own velocity, or the car's rigidbody velocity) and turn rate. Don't derive them.
2. Draw the stand-in at the **newest** position received, not one interpolated from a buffer in the past.
3. **Extrapolate** along the sent velocity for a short, **capped** time: about one trip from the other player, at most **0.12 s on foot** and **0.3 s in a car**.
4. Smooth with a **critically damped spring** (**0.09 s** on foot, **0.06 s** in a car).

The stand-in is drawn **on its own object**, not on the networked transform, so the smoothing never fights the network code.

```mermaid
flowchart LR
    T["Tick arrives:<br/>position p, velocity v, age a"] --> E["target = p + v * min(a, cap)<br/>cap = 0.12 s foot / 0.3 s car"]
    E --> S["critically damped spring<br/>toward target"]
    S --> D["draw stand-in"]
```

### 4.4 Ship-safety tooling
- A build-time warning fires if the **multiplayer test panel** would be inside a release build.
- A menu item **checks that phone builds still compile** with the network layer, since an editor-only reference can slip into the separate assembly.
- One-click setup menus wire multiplayer, fight mode, voice chat and shared traffic into the scenes.
- Development: **ParrelSync** editor clones for quick iteration, and **physical phones** for real tests.

## 5. Code examples
Small, standalone versions of the techniques, written for this repository.

### The seam: interfaces in the network assembly, adapters in the game
```csharp
using UnityEngine;

// ---- Network assembly (references Fusion, never game code) ----
namespace MyGame.Network
{
    public struct LocalPlayerState
    {
        public bool Visible;          // false while driving, in a cutscene...
        public Vector3 Position;
        public Quaternion Rotation;
        public Vector3 Velocity;      // the real velocity, not derived from positions
        public float TurnRate;        // degrees per second
        public float Forward, Strafe; // animator values
    }

    public interface ILocalPlayerSource
    {
        bool TryRead(out LocalPlayerState state);   // false when there is no player (menus, mini-games)
    }

    public interface IRemoteAvatar
    {
        void Show(Vector3 position, Quaternion rotation, float forward, float strafe);
        void Destroy();
    }

    public interface IRemoteAvatarFactory
    {
        IRemoteAvatar Create(byte gender, string look, Transform parent);
    }

    /// The only place the two sides meet. The game fills it at start-up.
    public static class NetworkBridge
    {
        public static ILocalPlayerSource LocalPlayer;
        public static IRemoteAvatarFactory Avatars;
    }
}

// ---- Game assembly (knows the character controller) ----
public sealed class CharacterPlayerSource : MyGame.Network.ILocalPlayerSource
{
    readonly Transform anchor;           // the character, or the vehicle while driving
    readonly Rigidbody body;
    readonly Animator animator;

    public CharacterPlayerSource(Transform anchor, Rigidbody body, Animator animator)
    { this.anchor = anchor; this.body = body; this.animator = animator; }

    public bool TryRead(out MyGame.Network.LocalPlayerState s)
    {
        s = default;
        if (anchor == null) return false;
        s.Visible  = anchor.gameObject.activeInHierarchy;
        s.Position = anchor.position;
        s.Rotation = anchor.rotation;
        s.Velocity = body != null ? body.linearVelocity : Vector3.zero;
        s.TurnRate = body != null ? body.angularVelocity.y * Mathf.Rad2Deg : 0f;
        s.Forward  = animator.GetFloat("Forward");
        s.Strafe   = animator.GetFloat("Strafe");
        return true;
    }
}

static class MultiplayerBootstrap
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    static void Init()
    {
        if (!GameConfig.MultiplayerEnabled) return;        // single-player stays untouched
        var player = Object.FindFirstObjectByType<PlayerRoot>();
        MyGame.Network.NetworkBridge.LocalPlayer = new CharacterPlayerSource(player.Anchor, player.Body, player.Animator);
        MyGame.Network.NetworkBridge.Avatars     = new StandInFactory();
        // ...then create the network manager
    }
}
```

### Smoothing a remote player: newest sample, capped extrapolation, damped spring
```csharp
using UnityEngine;

/// Draws a remote player from the latest networked sample.
public sealed class RemoteSmoother
{
    Vector3 drawn, springVelocity;
    bool started;

    public Vector3 Update(Vector3 newestPosition, Vector3 sentVelocity, float sampleAge,
                          bool driving, float deltaTime)
    {
        float cap    = driving ? 0.3f : 0.12f;           // never guess further than this
        float smooth = driving ? 0.06f : 0.09f;

        Vector3 target = newestPosition + sentVelocity * Mathf.Min(sampleAge, cap);

        if (!started || (target - drawn).sqrMagnitude > 25f) // first sample or teleport: snap
        { drawn = target; springVelocity = Vector3.zero; started = true; }
        else
            drawn = Vector3.SmoothDamp(drawn, target, ref springVelocity, smooth, Mathf.Infinity, deltaTime);

        return drawn;
    }
}
```
> `Vector3.SmoothDamp` is a critically damped spring: it approaches the target as fast as possible without overshooting, which is what removes the rocking.

## 6. Results
- Multiplayer built into a large existing game over **about three weeks** (first multiplayer commit 5 Nov, shared car seats 23 Nov).
- **16 single-player scripts touched (about 31 lines)**. Opsive and RCC **unmodified**.
- Multiplayer can be **switched off in config**, leaving the single-player game exactly as it was.
- **Rocking fixed** on phones by sending real velocity and smoothing with capped extrapolation and a damped spring.
- The same seam later carried chat, proximity voice, combat, shared traffic and pedestrians, and [shared cars with 4 seats](../shared-car-seats-fusion-shared-mode/README.md).

## 7. Lessons
1. **Put networking in its own assembly** and let the compiler enforce the boundary. If it can't see game code, it can't grow hidden dependencies on it.
2. **Read existing systems through adapters instead of converting them.** A third-party character controller stays upgradable, and single-player stays safe.
3. **Separate "who someone is" from "where they are"**: global interest for the cheap, rarely changing state, area of interest for the expensive per-tick state.
4. **Send velocity; don't derive it**, especially when the physics rate and the network tick rate differ (50 Hz vs 32 Hz here).
5. **Draw remote players on their own object**, from the newest sample, with capped extrapolation and a critically damped spring.
6. **Have one owner for the `NetworkRunner`.** Joining, leaving, reconnecting and room handling all live in one place.
7. **Guard release builds** against shipping debug and test panels.

## 8. Reusable checklist
- [ ] Network code in its own `.asmdef`, with no references to gameplay assemblies.
- [ ] Interfaces for everything the network needs from the game; adapters registered at start-up.
- [ ] A config switch that leaves single-player untouched.
- [ ] One runner owner.
- [ ] Global object for identity, area-of-interest object for movement.
- [ ] Real velocity sent; remote smoothing capped and damped.
- [ ] Tested on physical devices; build-time guard for test UI.
