# From Revit to Meta Quest: streaming architect's house models into mixed reality and placing them reliably

**Project:** DEZNAR, an AR Design App for **Sahar Home Design** (Meta Quest, mixed reality with passthrough)
**My role:** I took over the project, designed and built the remote house pipeline and the placement chain (AI-assisted development), and fixed every placement problem below on the headset.
**Stack:** Unity 6000.0 · C# · Meta XR SDK · Meta MR Utility Kit · XR Interaction Toolkit · XR Hands · glTFast · Cloudflare Workers + R2 (content dashboard)

![Picking a house from the content dashboard's list and having it appear in the room](images/pick-house-and-place.gif)

| | Before (inherited) | After |
|---|---|---|
| Where houses came from | Prefabs built into the app | **Uploaded to a web dashboard**, streamed and imported at runtime |
| Adding a new house | New app build | Export from Revit to `.glb`, upload, done |
| House loader | 74 lines: spawn a prefab, keep y = 0 | **1,239 lines**: a 9-step placement chain |
| Placing a new model | Hand-tuned position offset per house | Automatic: aligned by the **door**, grounded on the **real floor** |
| Scale | Fixed | **Configurable**, calibrated against real-world size |

---

## 1. Context
Sahar Home Design creates interiors (salons, houses) that architects model in **Revit**. DEZNAR lets a client put on a Meta Quest, see a house **in their own space through passthrough**, walk into it, and change floors, walls, lighting and furniture.

I **inherited** the project with a working mixed-reality scene. House loading at that point was a 74-line script that spawned a house **prefab already built into the app** inside a grabbable object and kept it at floor height zero.

![The house list from the dashboard, shown over passthrough](images/house-list-passthrough.jpg)

## 2. The problem
- **Every new house meant a new app build.** The architects' models had to be imported into Unity by a developer.
- **Every model had a different pivot.** A position offset that put one house in the right spot put the next one metres away.
- Models from Revit arrive in **feet-based units**, with no guarantee of roofs, floor tags or a sensible origin.
- The headset is unforgiving: a house **10 cm under the floor**, **facing the wrong way**, or a menu that **never comes back** ruins the experience.

## 3. The pipeline

```mermaid
flowchart LR
    R["Revit model<br/>(architect)"] -->|"export .glb"| G[".glb file"]
    G -->|"upload + name + rotation"| D["Web dashboard"]
    D --> S[("Cloudflare R2<br/>+ house records")]
    S -->|"GET /houses"| L["House list in the headset"]
    L -->|"pick"| M["RemoteModelLoader<br/>download → disk cache → glTFast"]
    M --> P["Placement chain<br/>(9 steps)"]
    P --> Q["House in passthrough<br/>on the real floor"]
```

### Download and import (`RemoteModelLoader`)
- Downloads the `.glb` once, **caches it on disk** under a **stable hash of its URL** (not `string.GetHashCode`, which isn't guaranteed to be stable across runs), and keeps an **in-memory** copy per URL.
- **Checks the file really is glTF** (binary glTF starts with the ASCII magic `glTF`) before importing, so an HTML error page saved as `.glb` fails clearly.
- Imports with **glTFast** into an inactive "prefab source" that survives scene loads, so a saved project can re-spawn the same house without downloading it again.

## 4. The placement chain
Each step owns exactly one thing, so the steps compose instead of fighting.

```mermaid
flowchart TD
    A["1. Choose source<br/>prefab → Resources → download"] --> B["2. Scale<br/>configurable, guarded (no 0 / negative / NaN)"]
    B --> C["3. Face the door<br/>door's face in the grab handle's wall plane"]
    C --> D["4. Choose the side<br/>house body beyond the door, player in the doorway"]
    D --> E["5. Per-house rotation from the dashboard<br/>applied as a turn about the door"]
    E --> F["6. Align the door<br/>door centre onto the grab handle (X/Z only)"]
    F --> G["7. Ground it (Y only)<br/>ray from the head to the real floor"]
    G --> H["8. Add a roof if the model has none"]
    H --> I["9. Report 'finished' — always, exactly once"]
```

### 4.1 Align by a landmark, not by an offset
A house's **orientation** is consistent across models that share an export convention, but its **pivot** isn't. So instead of a position offset per house, the chain finds a **landmark you name**, typically the **door** mesh (`MainDoor`), and moves the house so the door's centre sits on the grab handle. The house is turned so the door lies in the handle's wall plane, then the remaining half-turn is chosen so **the house body is on the far side** and the player stands **in the doorway looking in**. A per-house rotation from the dashboard is applied **as a turn about the door**, then the door is put back on the handle.

### 4.2 Ground it on the real floor
Door alignment puts the door's **centre** at the handle's height (about 1.08 m). Scale a house up until its door is 3.4 m tall and the floor lands about **0.67 m under the passthrough floor**, and the error grows with scale. A doorway can't tell you where the floor is, so the floor is **measured**:
- a ray is cast **down from the player's head**, **ignoring every collider of the house and its grab handle** (otherwise the house is measured against itself and grounding does nothing), taking the topmost surface under the head;
- fallbacks: a floor reference object, then a fixed height, with a **warning** when a requested raycast misses ("the floor is at 0" looks exactly like a correct reading otherwise);
- the house's underside is the **top of its lowest floor-tagged slab** (where a person stands) or its lowest rendered point;
- only **Y** changes, so the door keeps the X/Z the alignment gave it.

The same step is **re-run every frame during a two-hand resize** and once on release, using the settings of the loader that actually placed this house.

### 4.3 Configurable scale
The `.glb` files arrive with a 0.3048 root scale (feet to metres). The scale applied in the app is **configurable** in the scene. The shipped value, **0.38**, was set after we found a difference between Revit's and Unity's measurements against real-world size. The value is **guarded**: zero, negative or NaN is refused with a warning, because every later step reads world-space bounds. A house scaled to zero collapses every measurement onto one point, and the chain would carry on "confidently" placing nothing.

### 4.4 A roof when the export has none
Some exports arrive **without a ceiling**, so ceiling-mounted items such as lights have nothing to attach to. The chain adds a **ceiling cap**: a box across the top of the house, built in the model's local space so it follows every later scale and rotation, and **tagged as ceiling** so ceiling placement finds it.
- By default the cap is **collider-only**, because a visible roof hides the interior when the house is viewed from outside and above. Each scene can choose to draw it (a mid-grey roof, so it reads as concrete rather than a light source).
- It is built from Unity's cube **mesh**, not `CreatePrimitive`. A primitive brings its own collider, and `Destroy` only takes effect at the end of the frame. The grab interactable rescans its colliders in the same frame, so the roof's temporary collider would briefly join the grabbable and then be destroyed underneath it.

### 4.5 Always report "finished"
The house list hides itself while a house loads and waits for a **finished** event. If the build threw part-way, the event never came and the list **stayed hidden until a watchdog fired minutes later**. Worse, on the download path the exception was swallowed inside the loader's coroutine. Now a single guarded method raises the event **on every exit**: success, nothing to load, download failed, or an exception, **exactly once**.

## 5. Problems found on the headset, and their fixes
| Problem on the Quest | Cause | Fix |
|---|---|---|
| House **sank below the passthrough floor** when scaled up | Door alignment fixes the door's centre height, not the floor | Measured grounding step (4.2), re-run during resize |
| House landed in the **wrong place** for each new model | Every model's pivot is different | Align by a named landmark (the door) instead of an offset (4.1) |
| House **faced the wrong way**, or the player ended up **outside** | The facing step leaves two half-turns open | "Choose the side" step: body beyond the door, player in the doorway |
| **No roof** on some Revit exports | The model has no ceiling mesh, so ceiling items had nothing to attach to | Synthesised ceiling cap, tagged for ceiling placement (4.4) |
| Something worked in the Editor but **was missing in the headset build** | `Shader.Find("Standard")` returns null when no material in the build references the shader: it was **stripped** | Keep a material that references the shader in the build, and resolve once |
| House list **stayed hidden** after a failed load | Exception inside the build skipped the "finished" event | Guarded build that always reports exactly once (4.5) |

![Inside a loaded salon model](images/inside-loaded-house.jpg)

## 6. Code examples
Small, standalone versions of the techniques, written for this repository.

### Align a house so a named landmark sits on a target
```csharp
using System.Linq;
using UnityEngine;

public static class LandmarkAlignment
{
    /// Moves houseRoot so the centre of the named landmark lands on target's centre.
    /// Position only: rotation is handled by a separate step.
    public static bool Align(Transform houseRoot, string landmarkName, BoxCollider target, out string report)
    {
        var renderers = houseRoot.GetComponentsInChildren<Renderer>(true)
            .Where(r => r.name.Equals(landmarkName, System.StringComparison.OrdinalIgnoreCase))
            .ToList();
        if (renderers.Count == 0)                       // fall back to "name contains", combined
            renderers = houseRoot.GetComponentsInChildren<Renderer>(true)
                .Where(r => r.name.IndexOf(landmarkName, System.StringComparison.OrdinalIgnoreCase) >= 0)
                .ToList();
        if (renderers.Count == 0) { report = $"landmark '{landmarkName}' not found"; return false; }

        Bounds b = renderers[0].bounds;
        foreach (var r in renderers.Skip(1)) b.Encapsulate(r.bounds);

        Vector3 delta = target.bounds.center - b.center;
        houseRoot.position += delta;
        report = $"moved by {delta}";
        return true;
    }
}
```

### Ground a house on the real floor, ignoring its own colliders
```csharp
using UnityEngine;

public static class HouseGrounding
{
    public static bool Ground(Transform moveRoot, Transform houseModel, Transform head,
                              LayerMask floorMask, float fallbackFloorY)
    {
        float floorY = fallbackFloorY;
        var hits = Physics.RaycastAll(head.position, Vector3.down, 10f, floorMask, QueryTriggerInteraction.Ignore);
        float best = float.NegativeInfinity;
        foreach (var h in hits)
        {
            if (h.collider.transform.IsChildOf(moveRoot)) continue;   // never measure the house against itself
            if (h.point.y > best) best = h.point.y;                   // topmost surface under the head
        }
        if (best > float.NegativeInfinity) floorY = best;
        else Debug.LogWarning("[Grounding] floor raycast missed; using fallback height");

        // Underside of the house: lowest point of anything tagged as floor, else lowest renderer.
        float underside = float.PositiveInfinity;
        foreach (var r in houseModel.GetComponentsInChildren<Renderer>())
            if (r.gameObject.tag == "Floor") underside = Mathf.Min(underside, r.bounds.max.y);  // top of the slab
        if (float.IsPositiveInfinity(underside))
            foreach (var r in houseModel.GetComponentsInChildren<Renderer>())
                underside = Mathf.Min(underside, r.bounds.min.y);
        if (float.IsPositiveInfinity(underside)) return false;

        moveRoot.position += Vector3.up * (floorY - underside);   // Y only: keeps the door's X/Z
        return true;
    }
}
```
> Compare tags as strings (`gameObject.tag == "Floor"`) when the tag may not exist in the project: `CompareTag` throws for undefined tags, and tags can't be created at runtime.

### Report "finished" exactly once, whatever happens
```csharp
public event System.Action<bool> LoadFinished;

void BuildGuarded(GameObject source)
{
    bool ok = false;
    try { ok = Build(source); }                 // may throw part-way through
    catch (System.Exception e) { Debug.LogException(e); }
    finally { LoadFinished?.Invoke(ok); }        // every exit reports, exactly once
}
```

## 7. Results
- New houses go from **Revit to the headset without an app build**: export a `.glb`, upload it in the dashboard, pick it in the headset.
- Houses land **at the doorway, facing the right way, on the real floor**, whatever pivot the model was exported with.
- **Configurable scale**, calibrated against real-world size, guarded against invalid values.
- All six headset problems above **fixed and verified on the Quest**.
- Delivered to the client with a full **Revit → Quest workflow guide**, QA evidence and handover documentation.

## 8. Lessons
1. **Align by something meaningful in the model** (a door), not by per-model offsets. Pivots differ; doors are doors.
2. **Give each placement step one responsibility** (facing, side, rotation, X/Z, Y) so they compose. Height in particular needs an owner.
3. **Measure the real floor, and never measure an object against itself.** Exclude its colliders from the raycast.
4. **Guard numbers that every later step depends on.** A zero scale doesn't crash; it produces confident nonsense.
5. **Events that UI waits on must fire on every exit**, including exceptions inside coroutines.
6. **`Shader.Find` only sees shaders compiled into the player.** If no material references a shader, the headset build won't have it.
7. **Use a stable hash for anything persisted** (cache file names). Don't rely on `string.GetHashCode`.
8. **Make scale explicit and configurable**, and document where each factor comes from (export unit, root scale, app scale, user resize).

## 9. Reusable checklist
- [ ] Remote `.glb` download with a magic-byte check and disk cache.
- [ ] Landmark-based alignment instead of per-model offsets.
- [ ] A floor raycast from the head that excludes the model's own colliders, with a warning on fallback.
- [ ] A guarded, configurable scale.
- [ ] A roof or cap fallback for incomplete exports.
- [ ] A finished event raised on every exit.
- [ ] Shaders used only from code are referenced by a material in the build.
