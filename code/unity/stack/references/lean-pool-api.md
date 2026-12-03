# Lean Pool — API Catalog

> **Base path:** `Assets/Plugins/CW/LeanPool/` (namespace `Lean.Pool`)
> See also: [lean-pool-spawn-semantics.md](lean-pool-spawn-semantics.md), [lean-pool-diagnostics.md](lean-pool-diagnostics.md)

---

## Task → Call

| Task | Call |
|------|------|
| Spawn by prefab GameObject | `LeanPool.Spawn(prefab, position, rotation, parent)` |
| Spawn by a component on the prefab root | `LeanPool.Spawn<T>(prefabComponent, position, rotation, parent)` |
| Spawn from a known pool | `pool.TrySpawn(ref clone, position, rotation, parent)` |
| Despawn now / after a delay | `LeanPool.Despawn(clone)` / `LeanPool.Despawn(clone, seconds)`; on a pool: `pool.Despawn(clone, t)` |
| Return every spawned clone | `LeanPool.DespawnAll()` (all enabled pools) / `pool.DespawnAll()` |
| Take a clone out of pooling | `LeanPool.Detach(clone, true)` / `pool.Detach(clone)` |
| Warm up a pool | set `pool.Preload`, then `pool.PreloadAll()`; one extra: `pool.PreloadOneMore()` |
| Free despawned clones | `pool.Clean()` |
| Find the pool of a prefab | `LeanGameObjectPool.TryFindPoolByPrefab(prefab, ref pool)` |
| Inspect clones | `pool.GetClones(list, addSpawnedClones, addDespawnedClones)`, `pool.Spawned`, `pool.Despawned`, `pool.Total` |
| Pool a plain C# object | `LeanClassPool<T>.Spawn() ?? new T()` / `LeanClassPool<T>.Despawn(instance, onDespawn)` |

## LeanPool (static facade)

| Member | Notes |
|--------|-------|
| `static Dictionary<GameObject, LeanGameObjectPool> Links` | Clone → pool for clones spawned through the facade. Static; survives scene loads. |
| `static T Spawn<T>(T prefab) where T : Component` | Key = `prefab.gameObject`; returns `clone.GetComponent<T>()` or `null`. |
| `static T Spawn<T>(T prefab, Transform parent, bool worldPositionStays = false)` | Same keying. |
| `static T Spawn<T>(T prefab, Vector3 position, Quaternion rotation, Transform parent = null)` | Same keying. |
| `static GameObject Spawn(GameObject prefab)` | Prefab root local transform, no parent. |
| `static GameObject Spawn(GameObject prefab, Transform parent, bool worldPositionStays = false)` | Prefab root local transform under `parent`. |
| `static GameObject Spawn(GameObject prefab, Vector3 position, Quaternion rotation, Transform parent = null)` | World position/rotation, prefab local scale. |
| `static void Despawn(GameObject clone, float delay = 0.0f)` | `Links` hit → pool; else linear search; else warning + destroy (delay ignored). |
| `static void Despawn(Component clone, float delay = 0.0f)` | Forwards `clone.gameObject`. |
| `static void DespawnAll()` | `DespawnAll(false)` on every enabled pool, then `Links.Clear()`. |
| `static void Detach(GameObject clone, bool detachFromPool)` | No default value. `false` removes only the `Links` entry. |
| `static void Detach(Component clone, bool detachFromPool = true)` | Forwards `clone.gameObject`. |
| `const string HelpUrlPrefix`, `const string ComponentPathPrefix` | Editor menu and help URLs. |

Every facade `Spawn` logs an error and returns `null` for a `null` prefab, and returns `null` when the pool is full without `Recycle`.

## LeanGameObjectPool (component)

`[ExecuteInEditMode]`, not sealed; `Awake`, `OnEnable`, `OnDisable`, `OnDestroy`, `Update` are `protected virtual`. Menus: Hierarchy → **Lean → Pool**; Add Component → **Lean/Pool/Lean GameObject Pool**.

### Settings

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `Prefab` | `GameObject` | `null` | Setter unregisters the old prefab and registers the new one in the prefab map. |
| `Notification` | `NotificationType` | `IPoolable` | `None`, `SendMessage`, `BroadcastMessage`, `IPoolable`, `BroadcastIPoolable`. |
| `Strategy` | `StrategyType` | `ActivateAndDeactivate` | `ActivateAndDeactivate`, `DeactivateViaHierarchy`. |
| `Preload` | `int` | `0` | Applied in `Awake` in play mode, or by `PreloadAll()`. |
| `Capacity` | `int` | `0` | `<= 0` = unlimited; compared against `Total`. |
| `Recycle` | `bool` | `false` | Reuse the oldest spawned clone at capacity. |
| `Persist` | `bool` | `false` | `DontDestroyOnLoad` in `Awake`; root GameObjects only. |
| `Stamp` | `bool` | `false` | New clone name `"<prefab> <Total>"`; otherwise `"<prefab>"` (no `(Clone)` suffix). |
| `Warnings` | `bool` | `true` | Pool-level warnings only; facade warnings are unconditional. |
| `DeactivatedChild` | `Transform` | lazily created | Inactive child `Despawned Clones` used by `DeactivateViaHierarchy`. |
| `DespawnedClonesMatch` | `bool` | — | Editor only; `false` when baked despawned clones no longer match `Prefab`. |

### State

| Member | Notes |
|--------|-------|
| `int Spawned` | Spawned clones, including entries for clones destroyed by other code. |
| `int Despawned` | Despawned and preloaded clones. |
| `int Total` | `Spawned + Despawned`. |
| `static LinkedList<LeanGameObjectPool> Instances` | All enabled pools. |

### Methods

| Signature | Notes |
|-----------|-------|
| `void Spawn()` | Returns nothing (UnityEvent wiring). Prefab local transform, no parent. |
| `void Spawn(Vector3 position)` | Returns nothing. Rotation = the pool's `localRotation`. |
| `GameObject Spawn(Transform parent, bool worldPositionStays = false)` | Copies the **pool's** local transform unless `parent != null && worldPositionStays`. |
| `GameObject Spawn(Vector3 position, Quaternion rotation, Transform parent = null)` | World → local conversion; prefab local scale. |
| `bool TrySpawn(ref GameObject clone)` | Prefab local transform, no parent. |
| `bool TrySpawn(ref GameObject clone, Transform parent, bool worldPositionStays = false)` | Same transform rule as `Spawn(Transform, bool)`. |
| `bool TrySpawn(ref GameObject clone, Vector3 position, Quaternion rotation, Transform parent = null)` | Same as `Spawn(Vector3, Quaternion, Transform)`. |
| `bool TrySpawn(ref GameObject clone, Vector3 localPosition, Quaternion localRotation, Vector3 localScale, Transform parent, bool worldPositionStays)` | Core path: reuse a despawned clone → create one if under capacity → recycle the oldest → `false`. |
| `void Despawn(GameObject clone, float t = 0.0f)` | `t > 0` schedules; otherwise despawns now and cancels a pending delay. Foreign clone → warning only. |
| `void DespawnOldest()` | Context menu **Despawn Oldest**. |
| `void DespawnAll()` | `DespawnAll(true)`; context menu **Despawn All**. |
| `void DespawnAll(bool cleanLinks)` | Also clears all pending delays. |
| `void Detach(GameObject clone, bool cleanLinks = true)` | Removes the clone from spawned or despawned storage and from pending delays. |
| `void PreloadOneMore()` | Context menu **Preload One More**. Creates at origin, identity rotation, unit scale; warns above capacity. |
| `void PreloadAll()` | Context menu **Preload All**. Fills up to `Preload`, counting `Total`. |
| `void Clean()` | Context menu **Clean**. `DestroyImmediate` on every despawned clone. |
| `void GetClones(List<GameObject> gameObjects, bool addSpawnedClones = true, bool addDespawnedClones = true)` | Clears the list first. |
| `static bool TryFindPoolByPrefab(GameObject prefab, ref LeanGameObjectPool foundPool)` | O(1); enabled pools only. |
| `static bool TryFindPoolByClone(GameObject clone, ref LeanGameObjectPool pool)` | Linear over spawned clones of all enabled pools; never finds despawned clones. |

## LeanClassPool&lt;T&gt; where T : class (static)

| Signature | Notes |
|-----------|-------|
| `static T Spawn()` | Last despawned instance, or `null`. |
| `static T Spawn(System.Action<T> onSpawn)` | `onSpawn` must not be null; called only when an instance is found. |
| `static bool TrySpawn(System.Action<T> onSpawn, ref T instance)` | Same, with a success flag. |
| `static T Spawn(System.Predicate<T> match)` | Linear `FindIndex`. |
| `static bool TrySpawn(System.Predicate<T> match, ref T instance)` | Same, with a success flag. |
| `static T Spawn(System.Predicate<T> match, System.Action<T> onSpawn)` | Both delegates non-null. |
| `static bool TrySpawn(System.Predicate<T> match, System.Action<T> onSpawn, ref T instance)` | Same, with a success flag. |
| `static void Despawn(T instance)` | Ignores `null`; no duplicate check. |
| `static void Despawn(T instance, System.Action<T> onDespawn)` | `onDespawn` runs before the instance is cached. |

## Interface and Components

| Type | Notes |
|------|-------|
| `IPoolable` | `void OnSpawn()`, `void OnDespawn()`. Called under `IPoolable` / `BroadcastIPoolable` notification. |
| `LeanPooledRigidbody` | `[RequireComponent(typeof(Rigidbody))]`, implements `IPoolable`; `OnDespawn` zeroes `linearVelocity` and `angularVelocity`. |
| `LeanPooledRigidbody2D` | `[RequireComponent(typeof(Rigidbody2D))]`, implements `IPoolable`; `OnDespawn` zeroes `linearVelocity` and `angularVelocity`. |
| `LeanPoolDebugger` | `Lean.Pool.Examples` (in `Examples/Scripts`). Warns in `Start` if the clone is not pooled, in `Update` if a despawned clone is still active or its pool was destroyed, in `OnDestroy` if a spawned clone is destroyed. |
| Message names | `SendMessage` / `BroadcastMessage` modes send `"OnSpawn"` and `"OnDespawn"` with `SendMessageOptions.DontRequireReceiver`. |
