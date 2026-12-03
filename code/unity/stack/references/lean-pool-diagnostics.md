# Lean Pool — Diagnostics

> **Base path:** `Assets/Plugins/CW/LeanPool/`
> See also: [lean-pool-spawn-semantics.md](lean-pool-spawn-semantics.md), [lean-pool-api.md](lean-pool-api.md)

---

## Console Messages

Match by the start of the message text.

| Message | Raised by | Cause | Fix |
|---------|-----------|-------|-----|
| `Attempting to spawn a null prefab.` (error) | Facade | A `null` prefab reference was passed. | Check the serialized prefab reference. |
| `You're attempting to spawn from a pool with a null prefab` | Pool | `Prefab` is not assigned. | Assign `Prefab` before spawning. |
| `You're attempting to spawn a clone that hasn't been despawned. ...` | Facade | `Links` still holds the clone: it was spawned through the facade but despawned through a pool reference. | Use one call style per prefab. |
| `You have multiple pools managing the same prefab (<name>).` | Pool `OnEnable` / `Prefab` setter | Two pools for one prefab: the facade auto-created one before the scene pool was enabled; `Prefab` was assigned on a disabled pool that was enabled later; a duplicated pool object. | Spawn after the pool is enabled; assign `Prefab` after `AddComponent` on an active object; keep one pool per prefab. |
| `You're attempting to despawn a gameObject that wasn't spawned from a pool (or the pool was destroyed).` | Facade | A second despawn, an object created with `Instantiate`, or a clone whose pool was destroyed or disabled. **The object is destroyed.** | Despawn once from the owner; replace the `Instantiate`; drop references to clones on scene change. |
| `You're attempting to despawn a GameObject that wasn't spawned from this pool, make sure your Spawn and Despawn calls match.` | Pool | A second despawn through the pool, a clone of another pool, or a stale delay firing after `DespawnOldest`. | One owner, the right pool; no delays with `Recycle`. |
| `You're attempting to despawn a null gameObject` | Facade / pool | The reference is null or already destroyed. | Find who destroyed the clone. |
| `This pool contained a null despawned clone, did you accidentally destroy it?` | Pool | A despawned clone was destroyed — a direct `Destroy`, or the destroy fallback of a second facade despawn. | Despawn once; never destroy pooled objects. |
| `This pool contained a null spawned clone, did you accidentally destroy it?` | Pool (`Recycle`, `DespawnOldest`) | A spawned clone was destroyed directly, with its parent, or with its scene. | `Detach` before `Destroy`; despawn before destroying parents; `DespawnAll` before unloading the scene. |
| `Attempting to update the delayed destruction of a prefab clone that no longer exists, ...` | Pool | The clone was destroyed while its delayed despawn was pending. | Same as above. |
| `You're attempting to detach a GameObject that wasn't spawned from this pool.` / `... from any pool (or its pool was destroyed).` | Pool / facade | The clone is foreign, already detached, or its pool is gone. | Detach only clones you own, once. |
| `You're attempting to detach a null GameObject` | Pool / facade | Null or destroyed reference. | — |
| `You've preloaded more than the pool capacity, ...` | Pool | `Preload > Capacity`, or extra `PreloadOneMore` calls. | Keep `Preload <= Capacity`. |
| `Attempting to preload a null prefab` | Pool | `Preload > 0` while `Prefab` was unassigned at `Awake` or at the `PreloadAll` call. | Assign `Prefab` first, then `PreloadAll()`. |
| `Your preloaded clones no longer match the Prefab.` (inspector) | Editor | Clones baked in edit mode are stale after a prefab change. | **Clean** → **Preload All**, or switch to runtime preload. |
| `This clone was NOT spawned using LeanPool.Spawn?!` | `LeanPoolDebugger` | The object came from `Instantiate` or was placed in the scene. | Spawn it through the pool. |
| `This clone was despawned using LeanPool.Despawn, but it's still active?!` | `LeanPoolDebugger` | Code reactivated a despawned clone through a stale reference. | Drop references on despawn. |
| `The pool this prefab was spawned using has been destroyed.` | `LeanPoolDebugger` | The pool died (scene change) while the clone is alive. | Persist the pool or return clones before the scene change. |
| `This clone has been destroyed, and it was NOT despawned using LeanPool.Despawn?!` | `LeanPoolDebugger` | `Destroy` on a spawned clone, or its parent was destroyed. | Despawn instead of destroying. |
| `DontDestroyOnLoad only works for root GameObjects ...` (Unity) | Unity | `Persist` on a pool that is a child object. | Make the pool a root object. |

## Silent Symptoms

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Spawn` returns `null`, nothing is logged | `Capacity` reached with `Recycle` off. | Handle `null` or use `TrySpawn`; raise `Capacity`. |
| `Capacity` is exhausted though few clones are visible | Dead entries from destroyed clones (direct `Destroy`, a scene unloaded under a persistent pool). | Never destroy clones; `DespawnAll` before unloading. |
| An owned clone suddenly jumps, resets or changes content | `Recycle` handed the oldest clone to another caller. | Turn `Recycle` off for clones that code references. |
| A clone disappears some time after a spawn | A stale delayed despawn after recycling, or a second owner despawned it. | No delays with `Recycle`; one owner per clone. |
| Two holders share one object | The clone sits twice in the despawned storage: despawning other clones of the same pool from `OnDespawn` during `DespawnAll`, or a second `LeanClassPool<T>.Despawn` of one instance. | No pool calls inside callbacks; despawn once. |
| `OnSpawn`/`OnDespawn` skipped, called twice or on the wrong object; `ArgumentOutOfRangeException` from the pool's notification loop | A nested spawn or despawn inside an `IPoolable` callback refilled the shared static list. | Move nested pool calls to the owning code. |
| Values from the previous use show up (size, anchors, color, alpha, child visibility, listeners) | The pool writes only parent, local transform and the active flag. | Restore every per-use value in `OnSpawn`. |
| `OnDespawn` never runs | The clone was inactive at despawn with a message or broadcast mode, `Notification = None`, or the component is on an inactive child under `BroadcastIPoolable`. | Use `IPoolable` on the root. |
| Per-use setup runs at load time or only once | Setup lives in `OnEnable` (fires during preload) or `Start`/`Awake` (once per instance). | Move it to `OnSpawn`. |
| A clone comes back hidden | `DeactivateViaHierarchy` keeps the clone's `activeSelf`; an inactive prefab root under that strategy is never activated. | Set the active flag explicitly, or use `ActivateAndDeactivate`. |
| Rotation or scale differ between the first and later spawns | `worldPositionStays: true`. | Use the position + rotation overload. |
| A clone takes the pool's position, rotation or scale instead of the prefab's | `pool.Spawn(parent)` / `pool.TrySpawn(ref clone, parent)` copy the pool transform; `pool.Spawn(Vector3)` takes the pool rotation. | Use the position + rotation overload, or the facade. |
| A configured scene pool is ignored and a `LeanPool (<name>)` object appears | A facade spawn ran before the scene pool's `OnEnable`, and the auto-created pool won the prefab key. | Spawn from `Start` or later, or through a pool reference. |
| `Preload` or `Persist` set from code has no effect | `Awake` already ran inside `AddComponent`. | Call `PreloadAll()` and `DontDestroyOnLoad` yourself. |
| A delayed despawn never happens | `Time.timeScale = 0`, or the pool is disabled or inactive. | Run the timer in the owning code and despawn without a delay. |
| `Spawn<T>` clones only part of the prefab | A component on a child of the prefab was passed. | Pass a component on the prefab root. |
| Velocity carries over to the next use | `Rigidbody` keeps its velocity while inactive. | Add `LeanPooledRigidbody` / `LeanPooledRigidbody2D`. |
| `LeanPooledRigidbody` does not reset | `Notification` is `None`, or the body is on a child without a broadcast mode. | `IPoolable` on the root, `BroadcastIPoolable` for child bodies. |
| `TryFindPoolByClone` is hot in the Profiler | Facade despawns of clones missing from `Links`: mixed call styles, calls during a delayed despawn, or `LeanPoolDebugger` on clones spawned through a pool reference. | One call style; remove the debugger. |
| Pooled objects or `Links` entries from a previous Play session | Static state survives when domain reload is disabled. | Clear `LeanPool.Links` at bootstrap and keep no Unity objects in `LeanClassPool<T>` caches, or keep domain reload on. |
