# Two-hand pinch scaling on Meta Quest that ignores hand-tracking noise

**Project:** DEZNAR, an AR Design App for **Sahar Home Design** (Meta Quest, mixed reality with passthrough)
**My role:** I designed and built the gesture (AI-assisted development) and tested it on **Quest 3** (mine) and the client's **Quest 3 and Quest 2**.
**Stack:** Unity 6000.0 · C# · Meta XR SDK (`OVRHand`, `OVRSkeleton`) · XR Interaction Toolkit

| | |
|---|---|
| Gesture | Pinch with both hands, move them apart or together: like pinch-zoom on a phone |
| Range | **0.25× to 4×** of the size the house was spawned at |
| What stays put | The **floor under the house's centre**: the house grows out of the floor, never through it |
| Noise handling | Release frames ignored · impossible hand speeds dropped · same two hands for the whole gesture |
| Works with | The house placement chain from the [Revit → Quest case study](../revit-to-quest-house-placement/README.md): re-grounded on the real floor every frame |

---

## 1. Context
In DEZNAR, a client stands in their own space with a Quest on and a house from the architect's Revit model placed around them in passthrough (see [the placement case study](../revit-to-quest-house-placement/README.md)). They need to **resize the house** naturally, without controllers and without menus.

## 2. The problem: hand tracking is least reliable exactly when it matters
A two-hand pinch is simple in principle: *scale = current hand distance ÷ starting hand distance*. On real hand tracking, several things break that:

- **Letting go is noisy.** To release, you open your fingers, which **moves the fingertips** the gesture is measured between, at the moment tracking is **least certain**. Taken literally, the last few frames describe the release, not the size the user chose. Because the result is a ratio, a jump can push the size straight into the min or max limit and leave it there.
- **Tracking glitches.** A low-confidence hand can **teleport** for a frame. A jump in either hand is a jump in the house's size.
- **Swapping points mid-gesture.** If the measured point changes kind (fingertips vs hand root, about a hand's length apart), or a different hand is picked up, the distance jumps.
- **Conflicts.** The XR grab interactor writes the same transform, and the Quest system gesture (palm-up menu) is also a pinch.
- **The house must stay on the floor** while it grows, or it sinks through the passthrough floor or floats above it.

## 3. Design

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Scaling: both pinch firmly, confident, 5 cm+ apart, not grabbed
    Scaling --> Scaling: firm frame, follow hands and commit size
    Scaling --> Holding: either pinch < 90% of its peak
    Holding --> Holding: keep last committed size
    Scaling --> Scaling: impossible speed, discard frame
    Scaling --> Ended: 6 discarded frames in a row
    Holding --> Ended: either pinch released
    Scaling --> Ended: either hand lost
    Ended --> Idle: re-ground on floor
```

### 3.1 Keep the size the user chose, not the release
Each pinch's **strength** is tracked during the gesture, along with the **firmest it has been**. As soon as either pinch weakens below **90% of its own peak**, the size **stops following the hands** and holds the **last measurement taken while both pinches were firm**. When the fingers finally open, the house is already at the intended size.

```mermaid
flowchart LR
    A["pinch strength<br/>both ≥ 90% of peak?"] -- yes --> B["follow hands<br/>commit this distance"]
    A -- no --> C["hold committed distance<br/>(fingers are opening)"]
```

### 3.2 Hands are physical: drop impossible readings
The gap between two real hands **can't change faster than about 6 m/s**. A frame that reports more is **tracking noise and is discarded**: the house stays where the last clean frame put it. If **6 frames in a row** are discarded (about a tenth of a second on a Quest), the gesture ends at the last clean size instead of guessing.

### 3.3 Fix the inputs for the whole gesture
- The **two hands** are chosen once, at the start, and only those two can continue or end it. Another hand starting to pinch is not a substitute, however plausible its position looks.
- Two components that belong to the **same physical hand** are never a pair.
- Whether each hand is measured at its **fingertips** (between thumb and index tip) or its **root** is decided once. If the fingertip data becomes unreadable mid-gesture, the frame is **discarded** rather than switching to the root, which would be a jump of a hand's length.
- Only **high-confidence** tracking counts. The gesture is ignored during the **system gesture** and while the house is **grabbed**.

### 3.4 Smooth the input, not the output
The **hand distance** is smoothed with a frame-rate-independent exponential filter, and the scale is computed from it. Because the size is a pure function of where the hands are now, letting go never leaves the house **drifting** towards a size the hands have already left.

### 3.5 Limits that mean the same thing every time
Limits are measured from the **size the house was spawned at**, not from the start of the current gesture. Otherwise ten small gestures could walk the house past "4×". A gesture can't start with the hands **closer than 5 cm**: the ratio is measured against the starting distance, and a near-zero start turns a centimetre of movement into an enormous house.

### 3.6 Grow out of the floor
The pivot is the **floor point under the centre of the house's footprint**, so the house grows outward and upward from where it stands. The **grabbable root** is scaled, so furniture already placed inside scales with the room. Every frame of the gesture, and once on release, the house is **re-grounded** on the real floor by the same step that placed it. If the component is switched off mid-gesture, the house is still left on the floor.

### 3.7 Headset-only costs
Finding "the current house" uses a scene-wide search when the loader can't provide it. That is **rate-limited**: before the first house loads, the search would otherwise run every frame, a cost that never shows in the Editor but does on a Quest.

## 4. Code example
A small, standalone version of the gesture core, written for this repository. Hands are behind a tiny interface, so it works with Meta's `OVRHand` or with XR Hands.

```csharp
using UnityEngine;

public interface IPinchHand
{
    bool  IsTrackedConfidently { get; }   // e.g. OVRHand.IsTracked && high confidence
    float PinchStrength        { get; }   // 0..1, index-to-thumb
    bool  TryGetPinchPoint(out Vector3 p);// midpoint of thumb and index tips
}

public sealed class TwoHandScaleCore
{
    public float MinMultiplier = 0.25f, MaxMultiplier = 4f;   // relative to spawn size
    public float MinStartDistance = 0.05f;                    // metres
    public float ReleaseHoldFraction = 0.9f;                  // of each pinch's own peak
    public float MaxSeparationSpeed = 6f;                     // m/s; faster = noise
    public int   MaxGlitchFrames = 6;
    public float Smoothing = 20f;                             // per second; 0 = off

    IPinchHand a, b;
    float startDistance, smoothed, committed, lastRaw, startMultiplier;
    float peakA, peakB;
    int glitches;
    public bool Active { get; private set; }

    public bool TryBegin(IPinchHand handA, IPinchHand handB, float currentMultiplier)
    {
        if (!handA.IsTrackedConfidently || !handB.IsTrackedConfidently) return false;
        if (!handA.TryGetPinchPoint(out var pa) || !handB.TryGetPinchPoint(out var pb)) return false;
        float d = Vector3.Distance(pa, pb);
        if (d < MinStartDistance) return false;

        a = handA; b = handB;                                  // fixed for the whole gesture
        startDistance = smoothed = committed = lastRaw = d;
        peakA = a.PinchStrength; peakB = b.PinchStrength;
        startMultiplier = currentMultiplier; glitches = 0;
        return Active = true;
    }

    /// Returns the size multiplier (relative to spawn size) to apply this frame.
    public float Update(float dt, out bool ended)
    {
        ended = false;
        if (!a.IsTrackedConfidently || !b.IsTrackedConfidently ||
            a.PinchStrength <= 0.1f || b.PinchStrength <= 0.1f)
        { ended = true; Active = false; return ToMultiplier(committed); }

        if (!a.TryGetPinchPoint(out var pa) || !b.TryGetPinchPoint(out var pb))
            return Discard(ref ended);                         // never switch point type mid-gesture

        float raw = Vector3.Distance(pa, pb);
        if (Mathf.Abs(raw - lastRaw) / Mathf.Max(dt, 1e-4f) > MaxSeparationSpeed)
            return Discard(ref ended);                         // hands can't move that fast
        lastRaw = raw; glitches = 0;

        // Smooth the input distance, frame-rate independent.
        smoothed = Smoothing <= 0f ? raw : Mathf.Lerp(smoothed, raw, 1f - Mathf.Exp(-Smoothing * dt));

        peakA = Mathf.Max(peakA, a.PinchStrength);
        peakB = Mathf.Max(peakB, b.PinchStrength);
        bool firm = a.PinchStrength >= peakA * ReleaseHoldFraction &&
                    b.PinchStrength >= peakB * ReleaseHoldFraction;
        if (firm) committed = smoothed;                        // fingers opening? keep the last firm size

        return ToMultiplier(committed);
    }

    float Discard(ref bool ended)
    {
        if (++glitches >= MaxGlitchFrames) { ended = true; Active = false; }
        return ToMultiplier(committed);
    }

    float ToMultiplier(float distance) =>
        Mathf.Clamp(startMultiplier * (distance / startDistance), MinMultiplier, MaxMultiplier);
}
```

Applying it about a floor pivot and re-grounding:

```csharp
// pivot = floor point under the house footprint's centre, captured at gesture start
void ApplyScale(Transform root, Vector3 spawnScale, float multiplier, Vector3 pivot)
{
    Vector3 before = root.localScale;
    Vector3 after  = spawnScale * multiplier;
    float k = after.x / before.x;
    root.position   = pivot + (root.position - pivot) * k;   // scale about the pivot
    root.localScale = after;
    RegroundOnFloor(root);   // e.g. HouseGrounding.Ground from the placement case study
}
```

## 5. Results
- Natural, controller-free resizing from **0.25× to 4×**, planted on the real floor the whole time.
- The house keeps the size the user chose **at the moment of release**, not a size produced by opening the fingers.
- Tracking glitches, other hands, the system menu and grabbing **can't hijack the size**.
- Tested on **Quest 3** and the client's **Quest 3 and Quest 2**.

## 6. Lessons
1. **Design for the release.** In hand-tracked gestures, the end of the gesture is the noisiest part. Commit the value while the input is firm, then hold it.
2. **Use physics as a filter.** Hands have a top speed; anything faster is noise.
3. **Lock a gesture's inputs at the start**: which hands, which point on them.
4. **Smooth inputs, not outputs**, so nothing drifts after the user stops.
5. **Measure limits from a fixed reference** (spawn size), not from each gesture's start.
6. **Scale about the floor, then re-ground.** In mixed reality, the floor is the one thing users notice instantly.
7. **Rate-limit scene searches.** What is free in the Editor is not free on a Quest 2.

## 7. Reusable checklist
- [ ] Commit-while-firm, hold-on-release.
- [ ] A speed limit on input changes, with a glitch counter that ends the gesture.
- [ ] Hand pair and measurement point fixed for the gesture.
- [ ] High-confidence tracking only; system gesture and grab excluded.
- [ ] Smoothing on the input distance, frame-rate independent.
- [ ] Limits relative to spawn size, and a minimum starting distance.
- [ ] Floor pivot plus re-grounding every frame.
