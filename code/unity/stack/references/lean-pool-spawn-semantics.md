# Lean Pool — Spawn Semantics

> **Base path:** `Assets/Plugins/CW/LeanPool/Required/Scripts/`
> See also: [lean-pool-api.md](lean-pool-api.md), [lean-pool-diagnostics.md](lean-pool-diagnostics.md)

---

## Transform Applied by Each Overload

"Prefab" means the prefab root's local values. "Pool" means the pool GameObject's own local values. Bold cells are the traps.

| Overload | Parent | Local position | Local rotation | Local scale | New vs reused clone |
|----------|--------|----------------|----------------|-------------|---------------------|
| `LeanPool.Spawn(prefab)` | none | prefab | prefab | prefab | same |
| `LeanPool.Spawn(prefab, parent)` | `parent` | prefab | prefab | prefab | same |
| `LeanPool.Spawn(prefab, parent, true)` | `parent`, world kept | world: prefab position | **world: identity (reused) / prefab (new)** | **world: one (reused) / prefab (new)** | **differ** |
| `LeanPool.Spawn(prefab, position, rotation, parent)` | `parent` | `parent.InverseTransformPoint(position)` | `Inverse(parent.rotation) * rotation` | prefab | same |
| `pool.Spawn()`, `pool.TrySpawn(ref clone)` | none | prefab | prefab | prefab | same |
| `pool.Spawn(position)` | none | `position` | **pool** | prefab | same |
| `pool.Spawn(parent)`, `pool.TrySpawn(ref clone, parent)` | `parent` | **pool** | **pool** | **pool** | same |
| `pool.Spawn(parent, true)` with a parent | `parent`, world kept | as the facade `true` row | as the facade `true` row | as the facade `true` row | **differ** |
| `pool.Spawn(position, rotation, parent)`, `pool.TrySpawn(ref clone, position, rotation, parent)` | `parent` | as the facade | as the facade | prefab | same |
| `pool.TrySpawn(ref clone, localPosition, localRotation, localScale, parent, false)` | `parent` | as passed | as passed | as passed | same |
| `pool.TrySpawn(..., parent, true)` | `parent`, world kept | **passed (reused) / ignored, prefab world values (new)** | same as position | same as position | **differ** |

How the transform is written:

- A **reused** clone: `SetParent(null, false)` → local position, rotation and scale written → `SetParent(parent, worldPositionStays)` → `SceneManager.MoveGameObjectToScene(active scene)` when `parent` is null → activation → notification.
- A **new** clone (`worldPositionStays` false): `Instantiate(prefab, localPosition, localRotation, parent)` (its `Awake`/`OnEnable` see the local values applied as world values) → local values written again → activation → notification.
- Scale is always local, so a scaled parent scales the clone.
- `RectTransform`: only local position, rotation and scale are written. Anchors, pivot and `sizeDelta` carry over from the previous use, and the resulting `anchoredPosition` depends on those carried-over values. A layout group on the parent repositions the clone anyway.
- Preloaded clones are created at the origin with identity rotation and unit scale; the spawn call writes the real transform later.

## Callback Order

### Strategy `ActivateAndDeactivate`

| Path | Order |
|------|-------|
| New clone, prefab root active | `Instantiate` → `Awake` → `OnEnable` → transform written → `OnSpawn` → `Start` before its first `Update` |
| New clone, prefab root inactive | `Instantiate` (inactive) → transform written → `SetActive(true)` → `Awake` → `OnEnable` → `OnSpawn` → `Start` |
| Reused clone | reparent and transform → `SetActive(true)` → `OnEnable` → `OnSpawn` |
| Preload, prefab root active | `Instantiate` at origin → `Awake` → `OnEnable` → `SetActive(false)` → `OnDisable`; no `OnSpawn`; `Start` waits for the first spawn |
| Preload, prefab root inactive | `Instantiate` (inactive); `Awake` waits for the first spawn |
| Despawn | `OnDespawn` → `SetActive(false)` → `OnDisable` → reparent under the pool |
| Recycle at capacity | oldest clone: `OnDespawn` → `OnDisable` → reparent and transform → `OnEnable` → `OnSpawn`, all within the spawn call |
| `DespawnAll` | the despawn path for every spawned clone; order not guaranteed |

### Strategy `DeactivateViaHierarchy`

| Path | Order |
|------|-------|
| New clone | `Instantiate` → `Awake`/`OnEnable` only if the prefab root is active → transform written → `OnSpawn`; the pool never calls `SetActive` |
| Reused clone | reparent out of the inactive `Despawned Clones` child → `OnEnable` only if the clone's `activeSelf` is true → `OnSpawn` |
| Preload | `Instantiate` → `Awake` → `OnEnable` (prefab root active) → reparent under the inactive child → `OnDisable` |
| Despawn | `OnDespawn` → reparent under the inactive child → `OnDisable` if the clone was active |

A clone keeps the `activeSelf` it had when it was despawned, so code that hid the clone during its use gets it back hidden.

## Notification Modes

| Mode | Who receives `OnSpawn` / `OnDespawn` | Clone inactive at despawn time | Cost per spawn/despawn |
|------|--------------------------------------|--------------------------------|------------------------|
| `None` | Nobody; rely on `OnEnable`/`OnDisable` | `OnDisable` does not fire again — no reset | Lowest |
| `SendMessage` | Methods named `OnSpawn`/`OnDespawn` on root components | Not delivered (Unity skips inactive objects) | String dispatch |
| `BroadcastMessage` | The same on the root and children | Not delivered to inactive objects | String dispatch over the hierarchy |
| `IPoolable` | `IPoolable` components on the root, in reverse `GetComponents` order | **Delivered** (active state ignored) | `GetComponents` |
| `BroadcastIPoolable` | `IPoolable` components on the root and **active** children, in reverse order | Inactive root or children skipped | `GetComponentsInChildren` |

Both `IPoolable` modes fill one static list shared by all pools, then iterate it. A spawn or despawn of any pooled object with an `IPoolable` mode from inside a callback refills that list mid-loop.

## Despawn Routing

| Situation | `LeanPool.Despawn(clone, delay)` | `pool.Despawn(clone, t)` |
|-----------|----------------------------------|--------------------------|
| Clone in `Links` | Remove the link → `pool.Despawn(clone, delay)` | — |
| Not in `Links`, spawned by an enabled pool | Linear search → `pool.Despawn(clone, delay)` | Despawn (or schedule) |
| Already despawned, created with `Instantiate`, or the pool is destroyed or disabled | Warning → `Destroy` immediately (delay ignored; `DestroyImmediate` in edit mode) | Warning only, no destroy |
| `null` or destroyed reference | Warning | Warning |

## Delayed Despawn

- Delays are stored on the pool and ticked in its `Update` with scaled `Time.deltaTime`: they freeze at `timeScale = 0` and while the pool is disabled or inactive.
- A repeated delayed despawn of the same clone keeps the shorter remaining time.
- An immediate `Despawn`, `Detach` or `DespawnAll` removes the pending delay.
- `DespawnOldest` and recycling do **not** remove it, so the old timer later despawns the clone during its next use.
- A facade delayed despawn removes the `Links` entry at once, so any facade call on that clone during the delay goes through the linear search.
