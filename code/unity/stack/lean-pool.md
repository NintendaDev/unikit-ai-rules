---
version: 1.0.1
---

# Lean Pool

> **Scope**: Lean Pool 2.x by Carlos Wilkes (namespace `Lean.Pool`, shipped under `Assets/Plugins/CW/LeanPool`) — reusing prefab clones and plain C# objects instead of Instantiate, Destroy and `new`: choosing between the static `LeanPool` facade and a direct `LeanGameObjectPool` reference, configuring pools (notification mode, strategy, preload, capacity, recycle, persist), resetting clone state through `IPoolable`, spawn and despawn semantics including delays and detaching, scene changes, `LeanClassPool<T>`, and the behaviours of the shipped source that the official documentation does not mention.
> **Load when**: replacing Instantiate or Destroy with pooled spawning, creating or configuring a LeanGameObjectPool in a scene or from code, writing OnSpawn/OnDespawn reset logic for a pooled prefab, spawning pooled UI elements, markers or effects under a parent, despawning with a delay or returning everything before a scene change, pooling plain C# objects with LeanClassPool, debugging pool console warnings, clones that vanish, duplicate, appear in the wrong place or keep state from a previous use.
> **References**: `.unikit/memory/code/stack/references/lean-pool-api.md` (API catalog), `.unikit/memory/code/stack/references/lean-pool-spawn-semantics.md` (transform and callback-order matrices), `.unikit/memory/code/stack/references/lean-pool-diagnostics.md` (warning or symptom → cause → fix)

---

## Core Model

- Everything lives in namespace `Lean.Pool`, assembly `LeanPool` (auto-referenced; depends on `LeanCommon` and `CW.Common`). The source under `Assets/Plugins/CW/LeanPool/` is vendor code — never patch it; work around its behaviour in the calling code.
- `LeanGameObjectPool` is a MonoBehaviour that manages **one prefab**. Despawned clones are stored as children of the pool GameObject.
- The prefab GameObject is the key. A pool registers its prefab in a static prefab → pool map in `OnEnable` and unregisters in `OnDisable`. A second enabled pool for the same prefab is ignored with a "multiple pools" warning.
- The static facade `LeanPool` finds the pool by prefab, **auto-creates** a pool named `LeanPool (<prefab name>)` with default settings in the active scene when no enabled pool exists, and records clone → pool in `LeanPool.Links` so despawn is a dictionary hit.
- `LeanClassPool<T>` is an unrelated static cache for plain C# objects.
- On spawn the pool writes only: parent, `localPosition`, `localRotation`, `localScale`, the active flag (strategy `ActivateAndDeactivate`), and the scene (moved to the active scene when there is no parent). On despawn it only notifies, deactivates and reparents under itself. **Every other value carries over to the next use** — component fields, child active states, `RectTransform` anchors, pivot and `sizeDelta`, colors, alpha, listeners.

### Default settings

| Setting | Default | Meaning |
|---------|---------|---------|
| `Notification` | `IPoolable` | Calls `OnSpawn`/`OnDespawn` on `IPoolable` components of the clone root. |
| `Strategy` | `ActivateAndDeactivate` | Despawned clones are deactivated and parented under the pool. |
| `Preload` | `0` | Clones created in `Awake` (play mode only). |
| `Capacity` | `0` | `0` = unlimited. Counts spawned **plus** despawned clones (`Total`). |
| `Recycle` | `false` | At capacity, reuse the oldest spawned clone. |
| `Persist` | `false` | `DontDestroyOnLoad` in `Awake`. |
| `Stamp` | `false` | Append the clone index to the clone name. |
| `Warnings` | `true` | Pool-level misuse warnings in the console. |

Auto-created pools always run with these defaults.

## Choosing the Call Style

- Pick **one** style per prefab and use it for both spawn and despawn:
  - **Facade** — `LeanPool.Spawn` / `LeanPool.Despawn`. The default choice: no pool reference needed.
  - **Pool reference** — a serialized or cached `LeanGameObjectPool`, calling its `TrySpawn`/`Despawn`. Use on hot paths: it skips the prefab lookup and the `Links` bookkeeping.
- Mixing styles breaks bookkeeping: facade spawn + pool despawn leaves a stale `Links` entry (the next facade spawn of that clone warns "spawn a clone that hasn't been despawned"); pool spawn + facade despawn falls back to a linear search over every pool.
- In code, use the overloads that return the clone or `TrySpawn`. The pool's `Spawn()` and `Spawn(Vector3)` return `void` — they exist for UnityEvent wiring.
- `LeanPool.Spawn<T>(T prefab)` keys the pool by `prefab.gameObject` and returns `GetComponent<T>()` of the clone. Pass a component that sits on the **prefab root** — a component on a child would pool and clone only that child.

```csharp
using Lean.Pool;
using UnityEngine;

public sealed class HintMarkerSpawner : MonoBehaviour
{
    [SerializeField] private HintMarker _markerPrefab;
    [SerializeField] private Transform _markersRoot;

    public HintMarker Show(Vector3 worldPosition)
    {
        return LeanPool.Spawn(_markerPrefab, worldPosition, Quaternion.identity, _markersRoot);
    }

    public void Hide(HintMarker marker)
    {
        LeanPool.Despawn(marker);
    }
}
```

```csharp
using Lean.Pool;
using UnityEngine;

public sealed class SparkEmitter : MonoBehaviour
{
    [SerializeField] private LeanGameObjectPool _sparkPool;

    public void Emit(Vector3 worldPosition)
    {
        GameObject spark = null;

        if (!_sparkPool.TrySpawn(ref spark, worldPosition, Quaternion.identity))
        {
            return; // Capacity reached and Recycle is off — no warning is logged.
        }

        _sparkPool.Despawn(spark, 0.5f); // Same pool reference for spawn and despawn.
    }
}
```

## Setting Up Pools

- Create the pool explicitly whenever its settings matter (preload, capacity, recycle, persist, notification): Hierarchy → **Lean → Pool**, then assign `Prefab`. Rely on auto-creation only for prefabs that need no limits or warm-up.
- The pool must be **enabled before the first spawn** of its prefab. A facade spawn from another object's `Awake`/`OnEnable` can run before the scene pool's `OnEnable`: the facade auto-creates a second pool with defaults, and the scene pool then warns "multiple pools". Spawn from `Start` or later, or spawn through a pool reference.
- Creating a pool from code: `AddComponent` runs `Awake` and `OnEnable` immediately, while `Prefab` is still null, `Preload` is 0 and `Persist` is false. Assign `Prefab` after `AddComponent`, then call `PreloadAll()` and `DontDestroyOnLoad` yourself — setting `Preload` or `Persist` afterwards does nothing on its own. Do not assign `Prefab` on a disabled pool and enable it later: the setter and `OnEnable` both register the prefab, which logs a false "multiple pools" warning.

```csharp
using Lean.Pool;
using UnityEngine;

public static class PoolFactory
{
    public static LeanGameObjectPool Create(GameObject prefab, int preload, int capacity, bool isPersistent)
    {
        LeanGameObjectPool pool = new GameObject($"Pool ({prefab.name})").AddComponent<LeanGameObjectPool>();

        pool.Notification = LeanGameObjectPool.NotificationType.IPoolable;
        pool.Capacity = capacity;
        pool.Preload = preload;
        pool.Prefab = prefab;  // Registers the prefab → pool link.
        pool.PreloadAll();     // Awake already ran with Preload = 0.

        if (isPersistent)
        {
            Object.DontDestroyOnLoad(pool.gameObject); // Awake already ran with Persist = false.
        }

        return pool;
    }
}
```

- **Notification** — keep `IPoolable`. It is the only mode that still notifies a clone that is inactive at despawn time: it collects root components regardless of active state, while the message modes follow Unity's rule that inactive objects receive no messages, and `None` relies on `OnDisable`, which never fires for an already-inactive clone. Avoid `SendMessage`/`BroadcastMessage`: string dispatch per call, and a mistyped method name fails silently. Use `BroadcastIPoolable` only when child components need their own reset; it runs `GetComponentsInChildren` on every spawn and despawn and skips inactive children.
- **Strategy** — `ActivateAndDeactivate` activates every clone on spawn. `DeactivateViaHierarchy` hides despawned clones under an inactive child and never touches the clone's own active flag, so a clone comes back with whatever `activeSelf` it had when it was despawned. Choose it only when the root's own active flag carries meaning, and then set that flag explicitly on every use.
- **Capacity** — counts `Total`, preloaded clones included. When the pool is full and `Recycle` is off, spawn returns `null` / `false` **without any warning**; every caller of a capacity-limited pool handles that.
- **Recycle** — at capacity the oldest spawned clone is despawned and handed to the new caller (it receives `OnDespawn` then `OnSpawn`). Code that still holds the old reference now holds someone else's object. Enable it only for fire-and-forget clones that nothing references. It also switches spawned storage from a hash set to a list, so each despawn becomes O(n).
- **Persist** — the pool must be a root GameObject, otherwise Unity rejects `DontDestroyOnLoad`.
- **Preload** — set `Preload` so the pool warms up in `Awake` at runtime, and size it for burst spawns so `Instantiate` cost moves to loading. Do not bake clones into the scene with the **Preload All** context menu in edit mode: baked clones go stale when the prefab changes (the inspector warns that preloaded clones no longer match). If clones were baked, use **Clean** and preload again after each prefab edit.

## Resetting Clone State with IPoolable

- Callback order (full matrix with both strategies → `lean-pool-spawn-semantics.md`):
  - New clone: `Awake` → `OnEnable` (inside `Instantiate`, when the prefab root is active) → `OnSpawn`.
  - Reused clone: transform written → `OnEnable` → `OnSpawn`. `Awake` and `Start` do not run again.
  - Despawn: `OnDespawn` → `OnDisable` → reparent under the pool.
  - Preload: `Awake` → `OnEnable` → `OnDisable`, with no `OnSpawn`.
- Split the work by callback: `Awake` caches references and initial values once; `OnSpawn` restores every per-use value; `OnDespawn` releases what the use acquired — unsubscribes, stops timers and animations started on the clone, drops references to other objects.
- Never put per-use initialization in `Start` or `OnEnable`: `Start` runs once per instance, and `OnEnable` also fires during preload and whenever gameplay toggles the object.
- Several `IPoolable` components on one GameObject are called in reverse `GetComponents` order. Keep them independent of each other.
- **Never spawn or despawn pooled objects synchronously inside `OnSpawn`/`OnDespawn`.** All pools collect `IPoolable` components into one shared static list; a nested spawn or despawn refills it mid-iteration, which skips callbacks, calls the wrong ones, or throws `ArgumentOutOfRangeException`. The owning code despawns children before it despawns their container.
- `Rigidbody` and `Rigidbody2D` keep their velocity across reuse. Add `LeanPooledRigidbody` / `LeanPooledRigidbody2D` to the body's GameObject; they reset velocity in `OnDespawn`, so they need `IPoolable` (or `SendMessage`) notification, or a broadcast mode when the body is on a child.

```csharp
using Lean.Pool;
using UnityEngine;
using UnityEngine.UI;

public sealed class RewardBadge : MonoBehaviour, IPoolable
{
    [SerializeField] private CanvasGroup _canvasGroup;
    [SerializeField] private Image _icon;
    [SerializeField] private GameObject _glow;

    private RectTransform _rectTransform;
    private Vector2 _initialSize;

    public void OnSpawn()
    {
        _canvasGroup.alpha = 1f;
        _rectTransform.sizeDelta = _initialSize;
        _glow.SetActive(false);
    }

    public void OnDespawn()
    {
        _icon.sprite = null;
    }

    private void Awake()
    {
        _rectTransform = (RectTransform)transform;
        _initialSize = _rectTransform.sizeDelta;
    }
}
```

## Spawning

- Facade overloads and the transform they produce:
  - `Spawn(prefab)` — the prefab root's local position, rotation and scale; no parent.
  - `Spawn(prefab, parent)` — the prefab root's local values under `parent`, like `Instantiate(prefab, parent)`.
  - `Spawn(prefab, position, rotation, parent)` — world position and rotation, the prefab root's local scale.
- Never pass `worldPositionStays: true`. Reused clones get identity rotation and unit scale while new clones keep the prefab's, so the first and later spawns differ.
- On a pool reference, `Spawn(parent)` and `TrySpawn(ref clone, parent)` copy the **pool GameObject's own** local transform, not the prefab's, and `Spawn(Vector3)` takes the pool's rotation. Prefer the position + rotation overloads on pool references.
- With `Capacity > 0`, check the facade result for `null` or use `TrySpawn`.
- A clone spawned without a parent is moved to the active scene — relevant for persistent pools and additive scenes.

## Despawning

- **Despawn each clone exactly once, from its owner.** A second facade `Despawn` finds no pool, logs a warning and **destroys** the object, which then lingers as a null entry in the pool. Track ownership (a list, a flag) instead of despawning defensively.
- Never `Destroy` a spawned clone. Despawn it, or `Detach` it and then destroy it. Destroyed clones leave dead entries that still count toward `Capacity` and produce null-clone warnings.
- A facade `Despawn` of an object that no enabled pool owns logs a warning and destroys it immediately — the delay argument is ignored.
- Delayed despawn (`Despawn(clone, seconds)`):
  - It ticks in the pool's `Update` with scaled `Time.deltaTime`, so it freezes at `timeScale = 0` and while the pool is disabled.
  - Repeating a delayed despawn keeps the shorter remaining delay; an immediate `Despawn` cancels the pending one.
  - Never combine it with `Recycle`: a recycled clone keeps the old timer and is despawned in the middle of its new use.
  - When the delay must be unscaled, cancellable or awaited, run the timer in the owning code and call `Despawn` without a delay.
- `Detach` hands a clone over to manual management — the pool forgets it. A clone detached while despawned stays parented, inactive, under the pool: reparent or destroy it.
- On a pool reference, pass `cleanLinks: true` to `Detach` and `DespawnAll` when the clones were spawned through the facade (the parameterless `DespawnAll()` already does).

```csharp
using System.Collections.Generic;
using Lean.Pool;
using UnityEngine;

public sealed class SelectionHighlights
{
    private readonly List<GameObject> _spawned = new List<GameObject>();
    private readonly GameObject _highlightPrefab;

    public SelectionHighlights(GameObject highlightPrefab)
    {
        _highlightPrefab = highlightPrefab;
    }

    public void Show(Vector3 worldPosition, Transform parent)
    {
        GameObject highlight = LeanPool.Spawn(_highlightPrefab, worldPosition, Quaternion.identity, parent);

        if (highlight != null)
        {
            _spawned.Add(highlight);
        }
    }

    public void HideAll()
    {
        for (int i = _spawned.Count - 1; i >= 0; i--)
        {
            LeanPool.Despawn(_spawned[i]);
        }

        _spawned.Clear(); // The owner forgets despawned clones, so nothing is despawned twice.
    }
}
```

## Scene Changes and Static State

- Non-persistent pools are destroyed with their scene together with their despawned clones; spawned clones are only unlinked and die with their own parents.
- Before unloading a scene, return the clones that persistent pools placed under that scene's objects — `LeanPool.DespawnAll()` or the pool's `DespawnAll()`. Otherwise they are destroyed in place, and the persistent pool keeps dead entries that eat its `Capacity`.
- `Clean()` destroys all despawned clones of a pool to free memory. Call it after a one-off burst or before unloading the content that used the prefab.
- `LeanPool.Links`, the prefab → pool map and every `LeanClassPool<T>` cache are static. They survive scene loads and, with domain reload disabled in the Enter Play Mode settings, whole play sessions. Never keep game state in them, and expect leftovers between edit-time tests.

```csharp
using Lean.Pool;
using UnityEngine.SceneManagement;

public static class SceneSwitch
{
    public static void Load(string sceneName)
    {
        LeanPool.DespawnAll(); // Return clones before their scene parents are destroyed.
        SceneManager.LoadScene(sceneName);
    }
}
```

## LeanClassPool<T>

- It is a static, global, unbounded LIFO cache per `T`: `Spawn` returns `null` when empty (pair it with `?? new T()`), `Despawn` pushes without a duplicate check, and there is no capacity, no clear and no thread safety.
- Reset the instance yourself, in the `onDespawn` callback or right after `Spawn`. Never despawn the same instance twice — two later spawns would return the same object.
- `Spawn(match)` scans the cache linearly.
- Pass `static` lambdas or cached delegates to `onSpawn`/`onDespawn` so the call allocates no closure.
- For plain objects that need a size limit, a clear, or create/reset callbacks, Unity's `ObjectPool<T>` (see `core/performance.md`) fits better.

```csharp
using System.Collections.Generic;
using Lean.Pool;
using UnityEngine;

public sealed class PathQuery
{
    public List<Vector2Int> Cells { get; } = new List<Vector2Int>();
}

public sealed class PathService
{
    public int CountReachable(Vector2Int start)
    {
        PathQuery query = LeanClassPool<PathQuery>.Spawn() ?? new PathQuery();
        query.Cells.Add(start);
        int count = query.Cells.Count;
        LeanClassPool<PathQuery>.Despawn(query, static pooled => pooled.Cells.Clear());
        return count;
    }
}
```

## Performance

- Facade calls cost a prefab dictionary lookup plus a `Links` add or remove; `Spawn<T>` adds a `GetComponent<T>()`. On hot paths, spawn and despawn through a cached pool reference and cache the components you need.
- A facade `Despawn` of a clone missing from `Links` scans the spawned clones of every enabled pool (`TryFindPoolByClone`). It happens with mixed call styles and for facade calls made during a delayed despawn.
- `Recycle` makes despawn O(n); broadcast notification modes run `GetComponentsInChildren` per spawn and despawn.
- `Stamp` and `LeanPoolDebugger` are development aids. The debugger runs pool lookups every frame (linear scans for clones spawned through a pool reference) — remove it from shipping prefabs.

## Debugging

- Keep `Warnings` on during development. Pool-level warnings point at a concrete misuse; facade warnings (despawning a non-pooled object, spawning a clone that was never despawned, multiple pools for one prefab) are always on.
- Add `LeanPoolDebugger` (`Examples/Scripts`, namespace `Lean.Pool.Examples`) to a prefab temporarily to catch an `Instantiate` or `Destroy` that bypasses the pool.

## Lean Pool Lookup Workflow

1. An exact signature, a setting name, a default value or what a method returns → open `lean-pool-api.md`.
2. A clone appears with the wrong position, rotation or scale, or callbacks fire in an unexpected order or not at all → open `lean-pool-spawn-semantics.md`.
3. A console warning, a clone that vanished, duplicated, stayed hidden or kept state from a previous use, or `Spawn` returning `null` → open `lean-pool-diagnostics.md`.

Do not infer Lean Pool behaviour from the official page alone — the reference files are verified against the shipped source.

## Anti-patterns

- Replacing `Instantiate` with `Spawn` but keeping `Destroy` (or the reverse).
- Despawning "just in case", or from two places.
- Mixing facade and pool-reference calls for one prefab.
- Per-use initialization in `Awake`, `Start` or `OnEnable` instead of `OnSpawn`.
- Spawning or despawning pooled objects from inside `OnSpawn`/`OnDespawn`.
- `Recycle` on clones that other code references; `Recycle` together with delayed despawn.
- Ignoring a `null` spawn result on a capacity-limited pool.
- `worldPositionStays: true` on any spawn overload.
- Baking preloaded clones into scenes and editing the prefab afterwards.
- Keeping `LeanPoolDebugger` on shipping prefabs.
- Editing Lean Pool sources instead of working around their behaviour.

## Source Map

| Source | Used for |
|--------|----------|
| https://carloswilkes.com/Documentation/LeanPool | Core model, Instantiate/Destroy replacement, notification modes and the `IPoolable` recommendation, strategies, the "do not mix call styles" rule, Rigidbody reset components, `LeanPoolDebugger`, version history |
| `Assets/Plugins/CW/LeanPool/Required/Scripts/LeanGameObjectPool.cs` | Default settings, capacity and recycle semantics, callback order, transform rules of pool overloads, delayed despawn, the shared static notification list, runtime creation and registration, preload, `Detach`/`DespawnAll`/`Clean`, scene behaviour, warning texts |
| `Assets/Plugins/CW/LeanPool/Required/Scripts/LeanPool.cs` | Facade auto-creation, `Links`, the destroy fallback on double or foreign despawn, the ignored delay, mixed-style warnings, `Spawn<T>` keying |
| `Assets/Plugins/CW/LeanPool/Required/Scripts/LeanClassPool.cs` | `LeanClassPool<T>` rules |
| `Assets/Plugins/CW/LeanPool/Required/Scripts/IPoolable.cs`, `Assets/Plugins/CW/LeanPool/Extras/Scripts/LeanPooledRigidbody.cs`, `Assets/Plugins/CW/LeanPool/Extras/Scripts/LeanPooledRigidbody2D.cs`, `Assets/Plugins/CW/LeanPool/Examples/Scripts/LeanPoolDebugger.cs` | `IPoolable` contract, Rigidbody reset, debugger behaviour and cost |
