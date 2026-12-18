# Cutting an Android APK from 700+ MB to 67 MB with Addressables and Unity CCD

**Project:** The AutoVerse, a multiplayer open-world mobile game (Unity 6, URP, Android/iOS)
**My role:** I designed and shipped the change (AI-assisted development) and verified it through repeated on-device testing.
**Stack:** Unity 6000.0 · Addressables · Unity Cloud Content Delivery (CCD) · Android IL2CPP · URP

![The AutoVerse city](images/autoverse-city.jpg)

| | Before | After |
|---|---|---|
| Android APK | **700+ MB** | **67.3 MB** (measured test build) |
| Scenes and heavy content | Inside the APK | 30 bundles on CCD (409 MB), downloaded on demand and cached |
| Code calling `Resources.Load` | 34 files | 15 files (only small settings that must work before any download) |

> The **install** got about 90% smaller. The content still has to be downloaded, but it now arrives on demand, after install, and is cached for later launches.

---

## 1. Context
The AutoVerse is an open-world city game with driving, mini-games (rally, mine, temple and others), customisable avatars and multiplayer. Most of the world (the city scene, mini-game scenes, wardrobe pieces, sound libraries and effects) shipped inside the app, partly through `Assets/Resources`, which Unity always includes in the build.

## 2. The problem
The Android build had grown past **700 MB**. That is a problem for two reasons:

- **Store limits.** App stores cap how large the base app download can be.
- **First-install conversion.** A large download loses players before they ever open the game.

## 3. Investigation
Two things were inflating the APK:

1. **`Assets/Resources`.** Everything in it ships, whether a scene uses it or not, and the game loaded its catalogues, wardrobe, sound and effect assets from there.
2. **Import settings.** Many models, textures and audio clips used uncompressed or full-resolution settings, and the build included 32-bit ARM code.

To keep measuring, I wrote a small editor tool that builds a **test APK** to a separate folder, so the real APK is never overwritten. It then reads Unity's last build report (`Library/LastBuild.buildreport`) and lists what fills the app.

## 4. The real challenge: the app was written assuming everything is local
Moving content out of the APK is the easy half. The hard half is that a lot of game code assumed two things:

- `Resources.Load<T>(path)` returns **at once**.
- `SceneManager.LoadScene("City", LoadSceneMode.Additive)` makes the city exist **in the same frame**.

Neither holds for remote Addressables content. After the first switch, the **city and its tasks sometimes broke**. As an Addressable scene, the city now **streamed in over several frames**. Code that ran straight after the load, and players who tapped quickly, reached city objects that didn't exist yet. It was a **race condition**, so it depended on device speed and cache state, and it only happened sometimes. I traced it and fixed it through repeated on-device testing.

## 5. Solution architecture

```mermaid
flowchart TD
    subgraph APK["APK (67 MB)"]
        Boot["BootScene<br/>(only scene in Build Settings)"]
        Small["Small settings left in Resources<br/>(task catalogue, server settings, word filter)"]
    end
    subgraph CCD["Unity CCD (409 MB, 30 bundles)"]
        Scenes["Addressable scenes<br/>City, mini-games"]
        Content["'Game Content' group<br/>catalogues, wardrobe, SFX"]
        Shared["Duplicate Asset Isolation<br/>(shared assets, downloaded once)"]
    end
    Boot -->|"1. check catalog updates"| CCD
    Boot -->|"2. get download size; ask first on mobile data"| CCD
    Boot -->|"3. download city + content label, show progress, Retry"| Cache[(On-device cache)]
    Cache --> Loader["SceneLoader<br/>(one API for every scene)"]
    Cache --> GC["GameContent.Load&lt;T&gt;(oldResourcesPath)"]
    Loader -->|"block input until the city is in"| Game[Gameplay]
    GC --> Game
```

### The release pipeline (one menu item)
Getting the order wrong ships an APK whose catalogue doesn't match what is on CCD, so the release runs as one fixed sequence:

```mermaid
flowchart LR
    A["Isolate shared assets<br/>(no duplicates across bundles)"] --> B["Addressables Build<br/>+ upload to CCD"] --> C["Build APK last<br/>(catalogue + link.xml match CCD)"]
```

## 6. Implementation details

### 6.1 One boot scene, everything else on CCD
Only `BootScene` stays in Build Settings. On first launch it:
- checks for catalogue updates;
- asks Addressables for the **download size** of the city and the content label;
- on **mobile data**, asks the player before downloading;
- downloads with **size, speed and time left** on screen, and offers **Retry** when offline or after a failure;
- keeps its screen up until the city is fully loaded.

Later launches find everything in the cache and go straight to loading.

### 6.2 Keeping `Resources.Load` callers working: a synchronous facade
Rewriting about 20 call sites to async would have touched gameplay code everywhere. Instead:
1. An editor tool moved each heavy folder out of `Assets/Resources`, **keeping GUIDs** so every reference survived.
2. Each asset got its **old Resources path as its Addressables address**, plus a shared label.
3. Boot downloads that label **before** gameplay starts.
4. `GameContent.Load<T>(path)` loads by address and calls `WaitForCompletion()`. The bundle is already on disk, so it returns about as fast as `Resources.Load` did. Anything not yet moved **falls back to Resources**.

### 6.3 One scene loader, and no first-frame assumptions
Every scene change (rally, mine, temple, loading screen) goes through one `SceneLoader`:
- Callers pass a **scene name**. The loader decides between Addressables and Build Settings, so callers never need to know.
- It returns an operation with `IsDone`, `Progress` and `Failed`, replacing the old "scene not in build settings" log line.
- **The race-condition fix:** while the city streams in, input is blocked with a "Loading city..." message, and the city's dependents start only once the load has completed.

### 6.4 Re-runnable size budget tools
Six menu items. Each one changes only what is still over budget, so they can be run again after new content arrives:

| Step | What it does |
|---|---|
| 1 | Android **ARM64 only** (drops the 32-bit ARMv7 code) |
| 2 | Mesh compression **Medium**, animation compression **Optimal** (three large city meshes kept at full precision) |
| 3 | Texture caps for Android and iOS: **1024**, skies **2048** |
| 4 | Audio: **Vorbis at 60% quality** |
| 5 | **Shader variant stripping** switched on in URP Global Settings (unused post-processing, debug and screen-coordinate variants) |
| 6 | Moves unused folders out of `Resources` |

These only touch assets that ship **inside** the app (what the boot scene and `Resources` pull in). Content on CCD is handled by the Addressables groups.

## 7. Code examples
These are small, standalone versions of the techniques, written for this repository.

### A synchronous loader over pre-downloaded Addressables, with a Resources fallback
```csharp
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.ResourceLocations;

/// Drop-in replacement for Resources.Load when content has moved to Addressables.
/// Precondition: the bundles behind ContentLabel were downloaded at boot
/// (Addressables.DownloadDependenciesAsync(ContentLabel)), so WaitForCompletion
/// reads from the local cache instead of blocking on the network.
public static class ContentLoader
{
    public const string ContentLabel = "game-content";

    public static T Load<T>(string oldResourcesPath) where T : Object
    {
        // Is there an Addressable entry with this address and type?
        var find = Addressables.LoadResourceLocationsAsync(oldResourcesPath, typeof(T));
        var locations = find.WaitForCompletion();
        bool isAddressable = locations != null && locations.Count > 0;
        IResourceLocation location = isAddressable ? locations[0] : null;
        Addressables.Release(find);

        if (!isAddressable)
            return Resources.Load<T>(oldResourcesPath); // not migrated yet

        // Kept loaded for the session (like Resources); release the handle if you unload it.
        return Addressables.LoadAssetAsync<T>(location).WaitForCompletion();
    }
}
```
> `WaitForCompletion()` on a bundle that hasn't been downloaded blocks the main thread on the network. That is why the boot download comes first. It isn't supported on WebGL.

### Boot: size check, mobile-data prompt, download with progress
```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

public class BootDownloader : MonoBehaviour
{
    [SerializeField] string[] keys = { "City", "game-content" };

    IEnumerator Start()
    {
        var sizeOp = Addressables.GetDownloadSizeAsync((IEnumerable)keys);
        yield return sizeOp;
        long bytes = sizeOp.Result;
        Addressables.Release(sizeOp);

        if (bytes > 0)
        {
            if (Application.internetReachability == NetworkReachability.NotReachable)
            { ShowRetry("You're offline."); yield break; }

            if (Application.internetReachability == NetworkReachability.ReachableViaCarrierDataNetwork)
                yield return AskPlayer($"Download {bytes / 1048576f:F0} MB on mobile data?");

            var dl = Addressables.DownloadDependenciesAsync((IEnumerable)keys, Addressables.MergeMode.Union, false);
            while (!dl.IsDone)
            {
                var s = dl.GetDownloadStatus();
                ShowProgress(s.DownloadedBytes, s.TotalBytes);
                yield return null;
            }
            bool ok = dl.Status == AsyncOperationStatus.Succeeded;
            Addressables.Release(dl);
            if (!ok) { ShowRetry("Download failed."); yield break; }
        }
        // Content is cached: load the city, keep this screen up until it is fully in.
    }

    void ShowProgress(long got, long total) { /* UI */ }
    void ShowRetry(string message) { /* UI with a Retry button */ }
    IEnumerator AskPlayer(string question) { yield break; /* UI */ }
}
```

### Don't let gameplay start before a streamed scene is in
```csharp
// Before: synchronous, so the city existed on the next line.
// SceneManager.LoadScene("City", LoadSceneMode.Additive);

// After: Addressable scenes stream in over several frames. Wait for them.
var op = Addressables.LoadSceneAsync("City", LoadSceneMode.Additive);
inputBlocker.Show("Loading city...");
yield return op;                       // the city's objects exist only after this
inputBlocker.Hide();
TaskSystem.StartForCity(op.Result.Scene);
```

### An editor budget pass you can run again
```csharp
#if UNITY_EDITOR
using UnityEditor;

static class TextureBudget
{
    const int Cap = 1024;

    [MenuItem("Tools/Build Size/Cap Android Textures")]
    static void CapAndroidTextures()
    {
        foreach (var guid in AssetDatabase.FindAssets("t:Texture2D", new[] { "Assets" }))
        {
            var path = AssetDatabase.GUIDToAssetPath(guid);
            if (AssetImporter.GetAtPath(path) is not TextureImporter ti) continue;

            var android = ti.GetPlatformTextureSettings("Android");
            int current = android.overridden ? android.maxTextureSize
                                             : ti.GetDefaultPlatformTextureSettings().maxTextureSize;
            if (current <= Cap) continue;      // already in budget: re-running changes nothing

            android.overridden = true;
            android.maxTextureSize = Cap;
            ti.SetPlatformTextureSettings(android);
            ti.SaveAndReimport();
        }
    }
}
#endif
```

## 8. Results
- **APK: 700+ MB → 67.3 MB** (test build of 2026-12-17).
- Remote content: **30 bundles, 409 MB** on CCD, downloaded on first launch for the city (with consent on mobile data) and **cached**.
- The city/task race condition **fixed and verified on devices**.
- Releases are **one menu item**, in a fixed order, so the catalogue and CCD can't drift apart.

## 9. Lessons and what I'd do next
1. **The hard part of Addressables is the code that assumed "local and instant", not the asset moves.** Look for synchronous `Resources.Load` and `SceneManager.LoadScene` followed by code that touches the new scene in the same frame.
2. **A synchronous facade over pre-downloaded content** is a practical migration path. Keep old paths as addresses and add a Resources fallback, so you can migrate in stages.
3. **Keep GUIDs when moving assets** (`AssetDatabase.MoveAsset`), so scene and prefab references survive.
4. **Build the APK after the content, every time.** Otherwise the shipped catalogue (and `link.xml`, which keeps types that bundles need from being stripped) can disagree with what is on CCD.
5. **Watch the size of the shared bundle.** "Duplicate Asset Isolation" put shared assets into **one 164 MB bundle**. That avoids duplicates, but a change to any shared asset makes players download all 164 MB again. Next step: split shared assets by area or by how often they change, so updates stay small.
6. **Make budget tools re-runnable.** New content arrives every week; a tool that only fixes what is over budget can run before every release.

## 10. Reusable checklist
- [ ] Only a boot scene in Build Settings; everything else Addressable.
- [ ] `Resources` holds only small settings needed before the first download.
- [ ] Download size is shown, consent asked on mobile data, Retry offered.
- [ ] No code reads a scene's objects before its load operation completes.
- [ ] Shared assets isolated, and the shared bundle's size watched.
- [ ] Order: content build → CCD upload → APK.
- [ ] ARM64 only, texture caps, Vorbis audio, mesh and animation compression, shader stripping.
