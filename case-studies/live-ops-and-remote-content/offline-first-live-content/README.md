# An offline-first, tamper-safe live-content pipeline for a Unity game

**Project:** The AutoVerse, a multiplayer open-world mobile game used by real players and car dealerships (Unity 6, Android/iOS)
**My role:** I designed and shipped the system (AI-assisted development) and verified it through code review, automated tests and on-device testing.
**Stack:** Unity 6000.0 · C# · AssetBundles · UnityGLTF (runtime `.glb`) · Newtonsoft JSON · Cloudflare Workers + R2 (TypeScript, zod) · NUnit (Unity EditMode) · Vitest

![A dealership grand-opening event delivered as live content](images/live-content-dealership-event.jpg)
*Balloons, confetti and lighting for a dealership's grand opening, placed in the world from the content server with no app update.*

| | Before | After |
|---|---|---|
| Changing a model, picture, light or mission | New app build and store review | Publish to the server; players get it on next launch or while playing |
| A bad change in production | Ship a fix build | Roll back one layer, or switch off one entry |
| Content per dealership | Hard-coded | A shared base layer + one layer per dealership, chosen at login |
| No internet | n/a | The game plays from the last good content saved on the device |
| Tests | n/a | **88** Unity EditMode tests + **130** server tests, sharing **75** manifest fixture files |

---

## 1. Context
In The AutoVerse, real car dealerships appear in the game world: their buildings, branding, cars on display, billboards, events and missions. Dealerships change constantly (new models, promotions, events), and each one wants its own look.

## 2. The problem
Every one of those changes meant a **new app build and a store review**, which is days of delay for something like a new billboard picture. A mistake in production was equally slow to undo.

I needed a way to **add, move, switch off and roll back** in-game content **without shipping a new APK**, while keeping these guarantees:
- The game must **never break** because of a bad or partial download.
- It must **work offline**, from the last content it saw.
- A newer server must **never lock out an older app version**.
- A mission must **never change while someone is playing it**.

## 3. Why not only Addressables + CCD?
The project already uses Addressables + Unity CCD for the large base game (see the [APK size case study](../../build-size-and-content-delivery/apk-700mb-to-67mb/README.md)). Live dealership content needed things Addressables doesn't give on its own:

- **Non-developers publish content.** A `.glb` model or a picture uploaded from a web dashboard must appear in the game **with no Unity build step**. Addressables content has to be built in Unity first.
- **Much of the content is data, not assets:** where things go, when they appear (dates, mission progress, app version, distance to a dealership), per-dealership overrides and mission tuning.
- **Operations:** validation before publishing, revision history, one-command rollback and a **kill switch per entry**.

So each tool does what it is best at: **Addressables + CCD for the big, rarely-changing base game**, and a **custom manifest system for fast-changing live content**.

## 4. Solution architecture

```mermaid
flowchart LR
    subgraph Authoring
        U["Unity: bundles from<br/>RemoteContentSource/&lt;id&gt;/"] --> Up[upload]
        D["Web dashboard:<br/>.glb, pictures, placement"] --> Pub
        J["JSON layers:<br/>base + one per dealership"] --> V["validate (zod schema)"] --> Pub["publish → new revision"]
    end
    Up --> S[(Content server<br/>manifest + files)]
    Pub --> S
    S -->|"GET manifest (ETag → 304)"| C
    subgraph C["Unity client"]
        Upd["Updater<br/>validate again → crash-safe save"] --> Store[("Device store<br/>manifest, previous, files by SHA-256")]
        Store --> Plan["Planner (pure C#)<br/>what should exist now, and why not"]
        Plan --> Spawn["Spawner<br/>bundles / glTF on demand, near the player"]
    end
```

### Startup and update flow

```mermaid
sequenceDiagram
    participant G as Game
    participant St as Device store
    participant Sv as Server
    G->>St: load best saved manifest (no network)
    St-->>G: current, else interrupted save, else previous (each validated)
    G->>G: play with it immediately (works offline)
    G->>Sv: GET manifest with If-None-Match (in background)
    alt 304 / offline / error / fails validation
        G->>G: keep the saved content
    else newer revision
        G->>St: save (temp file → previous → swap)
        G->>G: world changes now, mission changes wait for the next launch
    end
    loop every 60 s while playing
        G->>Sv: check again
    end
```

## 5. Implementation details

### 5.1 The manifest and its layers
The server serves one JSON **manifest** per platform. It is built from a **base layer** (everyone) plus the player's **dealership layer** (brand, its own entries, overrides of base entries, mission tuning). The dealership comes from the player's login. Entries have a type (prop, decoration, vehicle, light, effect, audio, billboard, scene object and more), a placement relative to named **anchors** in the city, an optional bundle asset or `.glb` file, and **spawn conditions**.

### 5.2 Never trust a download: validate on both sides
The server validates every layer **before** publishing (a zod schema). The game validates **again** after downloading, with its own C# port of the same rules, so a corrupt or tampered manifest is refused and the last good one stays in use. To keep the two implementations identical, **both test suites run against the same 75 fixture files** (valid and invalid manifests, each invalid file with an expected error).

Checks include strict field sets, SHA-256 and size formats, per-file-type size limits, ISO dates, platform-specific bundle paths, and revision/dealership consistency.

### 5.3 Forward compatibility: `minContentApi`
Each entry can declare the minimum content API it needs. An older app version **skips** entries it doesn't understand instead of rejecting the whole manifest, so a newer server never locks old app versions out of their content. Tests cover this for every newer feature (billboards, uniform logos, intro videos, mini-game switches).

### 5.4 Crash-safe saves and recovery
The device keeps `manifest.json`, `manifest.previous.json` and a small meta file (ETag, revision, platform, server, dealership), **in a separate folder per server environment** so local, staging and production content never mix.

A save writes and **flushes a temp file first**, copies the current file to *previous*, and only then moves the temp file into place. A crash at any point leaves something readable. On startup the store offers **candidates in order** (current, then an interrupted save, then previous); each is validated and the first good one wins.

### 5.5 Content-addressed downloads with SHA-256
Bundles, pictures, models and sounds are stored **under their SHA-256**, so a cached file can never be stale. A download:
1. goes to a `.part` file;
2. is checked for the **exact size** from the manifest;
3. is **hashed off the main thread** (bundles can be tens of MB);
4. is moved into place **only if the hash matches**.

Two callers asking for the same file **share one download**. Bundles are opened with the **CRC** from the manifest, and HTTPS is required outside the local test server.

### 5.6 Missions never change mid-game
A newer manifest applies **at once** if nothing has used content yet this session. After that, its **world** changes (models, pictures, lights, branding) apply immediately, but its **mission** changes wait for the **next launch**. The game re-checks every 60 seconds while running.

### 5.7 A pure-logic planner
`Planner.Plan(input, whyNot)` decides which entries should exist **right now**, highest priority first. It looks at dates, app version, the player's mission progress, the state of the game's sites, and distance to a dealership. For each entry it leaves out, it records **why**. Because it is pure C# with the game state behind an interface, the rules are **unit-tested without Unity scenes**, and the "why not" text makes the content team's questions ("why isn't my banner showing?") answerable.

### 5.8 Memory: load near the player, free when they leave
- **Bundles** are opened once and **shared** by everything placed from them, with a reference count. When the last user lets go, the bundle is closed with `Unload(true)`, so a dealership's models leave memory when the player drives away.
- **`.glb` models** are imported once at runtime (UnityGLTF) into a hidden original. Every placement is a copy that **shares meshes, materials and textures**, and the original is destroyed when the last copy goes.
- **A subtle leak:** Unity only calls `OnDestroy` on objects that were **once active**. Hidden originals, and copies removed before they were shown, never get it. So the importer's use count is decremented explicitly instead of relying on `OnDestroy`.
- **A build gotcha:** the runtime glTF importer finds shaders by name, so shaders that nothing in the build references get stripped. A small materials asset references them so they ship, and it is loaded only when the first model is imported.

### 5.9 Publishing operations
Command-line scripts and the dashboard cover the whole flow: upload bundles, validate, publish a layer with a note (unchanged layers are skipped), **promote staging → production**, list history, **roll back** a layer to a revision, and **toggle a single entry off**. Production commands need an explicit confirmation flag. If a layer was changed on the server since this machine last synced, publishing stops and asks for a pull with a merge entry by entry ("the server wins"), so nobody silently overwrites a teammate's or a dealership's change.

## 6. Code examples
These are small, standalone versions of the techniques, written for this repository.

### Crash-safe JSON save with a previous copy
```csharp
using System.IO;
using System.Text;

public sealed class SafeJsonStore
{
    readonly string current, previous, temp;

    public SafeJsonStore(string folder, string name)
    {
        Directory.CreateDirectory(folder);
        current  = Path.Combine(folder, name + ".json");
        previous = Path.Combine(folder, name + ".previous.json");
        temp     = current + ".tmp";
    }

    public void Save(string json)
    {
        using (var fs = new FileStream(temp, FileMode.Create, FileAccess.Write))
        {
            var bytes = Encoding.UTF8.GetBytes(json);
            fs.Write(bytes, 0, bytes.Length);
            fs.Flush(flushToDisk: true);          // really on disk before we touch the good copy
        }
        if (File.Exists(current))
        {
            File.Copy(current, previous, overwrite: true);
            File.Delete(current);
        }
        File.Move(temp, current);
    }

    /// Best first. The caller validates each and keeps the first that passes.
    public System.Collections.Generic.IEnumerable<string> Candidates()
    {
        foreach (var path in new[] { current, temp, previous })
            if (File.Exists(path)) yield return File.ReadAllText(path);
    }
}
```

### Verified, de-duplicated, content-addressed download
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Security.Cryptography;
using System.Threading.Tasks;

public sealed class VerifiedFileCache
{
    readonly string root;
    readonly Func<string, string, Task> downloadTo;   // (url, path) — e.g. UnityWebRequest + DownloadHandlerFile
    readonly Dictionary<string, Task<string>> inFlight = new();
    readonly object gate = new();

    public VerifiedFileCache(string root, Func<string, string, Task> downloadTo)
    { this.root = root; this.downloadTo = downloadTo; Directory.CreateDirectory(root); }

    public Task<string> EnsureAsync(string url, string sha256, long size)
    {
        string path = Path.Combine(root, sha256);     // named by content: never stale
        if (File.Exists(path) && new FileInfo(path).Length == size) return Task.FromResult(path);

        lock (gate)
        {
            if (inFlight.TryGetValue(sha256, out var running)) return running;  // share one download
            var task = DownloadAsync(url, path, sha256, size);
            inFlight[sha256] = task;
            task.ContinueWith(_ => { lock (gate) inFlight.Remove(sha256); });
            return task;
        }
    }

    async Task<string> DownloadAsync(string url, string path, string expectedSha, long expectedSize)
    {
        string part = path + ".part";
        await downloadTo(url, part);
        if (new FileInfo(part).Length != expectedSize) { File.Delete(part); throw new IOException("size mismatch"); }

        string sha = await Task.Run(() => Sha256Hex(part));   // hash big files off the main thread
        if (sha != expectedSha) { File.Delete(part); throw new IOException("SHA-256 mismatch"); }

        File.Move(part, path);                                // only verified files reach the cache
        return path;
    }

    static string Sha256Hex(string file)
    {
        using var s = File.OpenRead(file);
        using var h = SHA256.Create();
        return BitConverter.ToString(h.ComputeHash(s)).Replace("-", "").ToLowerInvariant();
    }
}
```

### A reference-counted AssetBundle handle
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using UnityEngine;

public sealed class SharedBundles
{
    sealed class Entry { public AssetBundle Bundle; public int Users; }
    readonly Dictionary<string, Entry> open = new();

    public async Task<T> LoadAsync<T>(string path, uint crc, string asset) where T : Object
    {
        if (!open.TryGetValue(path, out var e))
        {
            var req = AssetBundle.LoadFromFileAsync(path, crc);   // CRC from the manifest
            while (!req.isDone) await Task.Yield();
            if (req.assetBundle == null) throw new System.Exception("bundle failed to open: " + path);
            e = open[path] = new Entry { Bundle = req.assetBundle };
        }
        e.Users++;
        return e.Bundle.LoadAsset<T>(asset);
    }

    /// Call once per successful LoadAsync, after its objects are destroyed.
    public void Release(string path)
    {
        if (!open.TryGetValue(path, out var e) || --e.Users > 0) return;
        e.Bundle.Unload(true);    // frees the assets too: the area's content leaves memory
        open.Remove(path);
    }
}
```
> In a real project, guard against two callers opening the same bundle at the same time (store the load task, not just the result). Unity refuses to load the same bundle twice.

### Planning with "why not" reasons
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public sealed class Entry
{
    public string Id; public int Priority;
    public DateTime? ActiveFrom, ActiveUntil;
    public Version MinAppVersion;
    public string AfterTask;              // show only once this task has been reached
}

public interface IGameState { int CompareTaskOrder(string a, string b); string CurrentTask { get; } }

public static class ContentPlanner
{
    public static List<Entry> Plan(IEnumerable<Entry> entries, IGameState game, DateTime utcNow,
                                   Version appVersion, IDictionary<string, string> whyNot = null)
    {
        var show = new List<Entry>();
        foreach (var e in entries)
        {
            string reason =
                e.ActiveFrom  is { } from  && utcNow < from               ? "starts " + from :
                e.ActiveUntil is { } until && utcNow >= until             ? "ended " + until :
                e.MinAppVersion != null && appVersion < e.MinAppVersion   ? "needs app " + e.MinAppVersion :
                e.AfterTask != null && (game == null ||
                    game.CompareTaskOrder(game.CurrentTask, e.AfterTask) < 0) ? "after task " + e.AfterTask :
                null;
            if (reason == null) show.Add(e); else whyNot?.Add(e.Id, reason);
        }
        return show.OrderByDescending(e => e.Priority).ToList();   // stable: manifest order within a priority
    }
}
```

## 7. Results
- **Live in production**, used by real players and dealerships.
- Content, branding, events and mission tuning change **without a new app build**. Mistakes are undone with **one rollback or one switch**.
- The game **keeps working offline** and **never applies** a manifest or file that fails validation or its SHA-256 check.
- Older app versions keep receiving the content they understand.
- **218 automated tests** (88 Unity EditMode + 130 server), with **75 shared fixture files** keeping the client and server validators in agreement.

## 8. Lessons
1. **Validate on both sides, from one set of fixtures.** A schema on the server isn't enough: the client must refuse bad data too, and shared fixtures stop the two rule sets from drifting apart.
2. **Name cached files by their hash.** Cache invalidation goes away, and verifying a file is just comparing its name.
3. **Save state so that a crash at any point leaves a readable copy.** Temp file, flush, keep the previous copy, then swap.
4. **Separate "what the world looks like" from "what the rules are".** World changes can apply live; rule (mission) changes wait for a safe moment.
5. **Make the planner pure and make it explain itself.** "Why isn't my content showing?" becomes a lookup, not a debugging session.
6. **Reference-count everything you load at runtime, and don't rely on `OnDestroy`** for objects that were never active.
7. **Use each tool for what it's good at:** Addressables + CCD for heavy base content, a manifest system for fast-changing live content.

## 9. Reusable checklist
- [ ] Last good content is loaded from disk before any network call.
- [ ] Conditional GET (ETag / 304) for the manifest.
- [ ] The client re-validates the manifest; a failure keeps the old one.
- [ ] Downloads are checked for size and SHA-256 before entering the cache.
- [ ] Atomic save with a previous copy, and a separate folder per environment.
- [ ] `minContentApi` (or similar) so old app versions skip, rather than reject, new content.
- [ ] Rollback, kill switch per entry, and a confirmation step for production.
- [ ] Ref-counted bundle and model lifetime tied to the player's location.
