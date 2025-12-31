# PhysXInstancedSubsystem — Changelog

This changelog is maintained manually. New releases should be added at the top.

## Table of contents
- [1.11](#111)
- [1.10](#110)
- [1.09](#109)
- [1.08](#108)
- [1.07](#107)
- [1.06](#106)
- [1.05](#105)
- [1.04](#104)
- [1.03](#103)
- [1.02](#102)
- [1.01](#101)

## 1.11

### Git commit message
**Summary:** Add per-instance lifetime (TTL), instance events and process pipeline to PhysX instanced subsystem

**Description:**
- Introduced a lightweight process pipeline (`FPhysXISProcessManager` + default processes) that runs add-to-scene, instance tasks, async physics compute, stop actions/CCD, transform sync and lifetime handling in well-defined phases instead of everything being hard-wired into `AsyncPhysicsStep`.
- Extended `FPhysXInstanceData` and the spawn path with lifetime properties (`bLifetimeEnabled`, `LifetimeDuration`, `LifetimeStartSeconds`, `LifetimeAction`) plus per-spawn overrides in `FPhysXSpawnInstanceRequest`, and added per-actor defaults (`bEnableLifetime`, `DefaultLifeTimeSeconds`, `DefaultLifetimeAction`) with a BP helper `ApplyActorLifetimeDefaults()` to push those defaults into already registered instances.
- Implemented a dedicated lifetime process backed by a small min-heap of expiration records and an adjustable per-tick budget (`MaxLifetimeExpirationsPerTick`): when TTL expires, the subsystem runs the configured `EPhysXInstanceStopAction` (disable simulation, destroy body, remove instance, convert to storage, etc.) through the same internal stop-action pipeline used by auto-stop.
- Added an opt-in instance event layer on `APhysXInstancedMeshActor`: a bitmask `InstanceEventMask`, multicast delegates for pre/post remove/convert/physics events, and the `UPhysXInstanceEvents` interface so C++/Blueprint code can react to instance lifecycle and physics toggles without touching the core subsystem.
- Centralised owner-level physics overrides in `ApplyOwnerPhysicsOverrides()` so mass, damping and related settings from `APhysXInstancedMeshActor` are applied consistently both when bodies are created and when simulation is re-enabled.
- Hardened storage↔dynamic conversion and removal logic: `ConvertStorageInstanceToDynamic()` now correctly uses the target actor/component, keeps slot mapping in sync and cleanly rolls back on failure; `RemoveInstanceByID()` always fires post-events (success or failure) and uses a safe world-space transform snapshot.
- Tightened internal helpers (slot mapping fixes, pending-add invalidation, lifetime heap serials, typed instance-task handlers) to avoid stale entries and double-processing of removed instances while keeping the external API surface intact.

### Highlights
- Adds a proper **process pipeline** around the PhysX instanced world subsystem, so add-to-scene, force/impulse tasks, async jobs, stop actions, transform sync and TTL are executed in a stable, debuggable order instead of being woven into one monolithic tick.
- Introduces a per-instance **lifetime (TTL)** system with actor defaults and per-spawn overrides, driving existing `EPhysXInstanceStopAction` logic so expired bodies can auto-disable, auto-destroy or auto-convert into storage without custom game code.
- Provides an **instance event layer** (bitmask + delegates + interface) that lets gameplay/Blueprint code subscribe to pre/post remove, convert and physics events for specific actors, while the core subsystem stays decoupled and engine-agnostic.
- Improves **robustness** of storage↔dynamic conversion, removal and task processing: slot mappings stay consistent with ISM indices, pending-add and lifetime heaps do not hold on to dead IDs, and instance tasks are executed through a typed handler table with a clear per-frame budget.

### What changed (overview)
1. **Process pipeline instead of a monolithic async step**  
   `UPhysXInstancedWorldSubsystem` now uses an internal process manager to drive a sequence of steps each tick:  
   - enqueue and insert new bodies into the PhysX scene;  
   - process queued instance tasks (forces, impulses, sleep/wake);  
   - run async physics compute jobs;  
   - evaluate stop rules and CCD toggles;  
   - sync transforms back to ISM components in batches;  
   - handle lifetime expirations.  
   This keeps async work structured and makes it easier to extend the subsystem with new processes later.

2. **Lifetime (TTL) as a first-class feature**  
   Instances can opt into lifetime via actor defaults or per-spawn overrides. A dedicated lifetime process maintains a heap of expiration timestamps and, within `MaxLifetimeExpirationsPerTick`, runs the chosen `EPhysXInstanceStopAction` through the same internal stop-action handlers used by auto-stop and safety rules. This allows scenes with high instance churn to clean themselves up without manual bookkeeping.

3. **Instance events and owner-driven physics settings**  
   `APhysXInstancedMeshActor` now exposes `InstanceEventMask` and multicast delegates (plus `UPhysXInstanceEvents`) so gameplay code can listen to lifecycle and physics events in a controlled way. At the same time, `ApplyOwnerPhysicsOverrides()` centralises how mass/damping and related overrides are applied to PhysX bodies, ensuring consistent behaviour whether bodies are created for the first time or reactivated after being disabled.

4. **Fixes and robustness improvements**  
   Storage↔dynamic conversion, instance removal and internal queues have been hardened: slot mappings are rebuilt or adjusted to mirror ISM’s own index changes, pending-add entries for removed IDs are invalidated, lifetime heap entries use serials to avoid repeated processing of stale records, and instance tasks are dispatched via a validated handler table. Together this reduces edge-case bugs and makes large-scale instanced simulations more predictable.

## Lifetime (TTL)

You can configure default lifetime per `APhysXInstancedMeshActor` in the Details panel:

![Lifetime_defaults_on_PhysXInstancedMeshActor](https://github.com/Dragomirson/PhysXInstancedSubsystem/blob/main/doc/Images/PhysXInstanced_1_11_LifetimeDefaults.png)

- **Enable Lifetime** → `bEnableLifetime`
- **Default Life Time Seconds** → `DefaultLifeTimeSeconds`
- **Default Lifetime Action** → `DefaultLifetimeAction` (`DisableSimulation`, `DestroyBody`, `RemoveInstance`, `ConvertToStorage`, etc.)

At runtime you can apply these defaults to already registered instances:

```cpp
// Inside your custom APhysXInstancedMeshActor subclass or any game code:
void AMyPhysXInstancedActor::ApplyLifetimeToAllInstances()
{
    if (UWorld* World = GetWorld())
    {
        if (UPhysXInstancedWorldSubsystem* Subsystem =
            World->GetSubsystem<UPhysXInstancedWorldSubsystem>())
        {
            Subsystem->ApplyActorLifetimeDefaults(this);
        }
    }
}
```

Per-spawn overrides are done via `FPhysXSpawnInstanceRequest`:

```cpp
FPhysXSpawnInstanceRequest Request;
Request.ActorMode      = EPhysXInstanceActorMode::UseExplicitActor;
Request.ExplicitActor  = this; // APhysXInstancedMeshActor*
Request.WorldTransform = SpawnTransform;

// Override lifetime for this specific instance:
Request.bOverrideLifetime = true;
Request.LifeTimeSeconds   = 5.0f; // die after 5 seconds
Request.LifetimeAction    = EPhysXInstanceStopAction::ConvertToStorage;

FPhysXSpawnInstanceResult Result =
    Subsystem->SpawnPhysicsInstance(Request);

// Result.InstanceID is now tracked by the TTL process.
```

A debug screenshot of TTL in action (dynamic debris converting to storage after a delay) can be referenced like this:

![TTL converting dynamic debris to storage actors](https://github.com/Dragomirson/PhysXInstancedSubsystem/blob/main/doc/Images/PhysXInstanced_1_11_TTL_ConvertToStorage.png)

---

## Instance events

`APhysXInstancedMeshActor` exposes an `InstanceEventMask` and multicast delegates for reacting to instance lifecycle and physics events.

In the Details panel you can enable only the events you need:

![Instance event flags on PhysXInstancedMeshActor](https://github.com/Dragomirson/PhysXInstancedSubsystem/blob/main/doc/Images/PhysXInstanced_1_11_InstanceEventsFlags.png)

Example of a C++ actor implementing events:

```cpp
#include "Types/PhysXInstanceEvents.h"
#include "Actors/PhysXInstancedMeshActor.h"
#include "MyInstancedActor.generated.h"

UCLASS()
class AMyInstancedActor
    : public APhysXInstancedMeshActor
    , public IPhysXInstanceEvents
{
    GENERATED_BODY()

public:
    AMyInstancedActor();

    // IPhysXInstanceEvents interface:
    virtual void OnInstancePostRemove_Implementation(
        FPhysXInstanceID ID,
        EPhysXInstanceRemoveReason Reason,
        const FTransform& WorldTransform,
        bool bSuccess) override;

    virtual void OnInstancePostConvert_Implementation(
        FPhysXInstanceID ID,
        bool bToStorage,
        const FTransform& WorldTransform,
        bool bSuccess) override;
};
```

```cpp
AMyInstancedActor::AMyInstancedActor()
{
    // Enable only the events we care about:
    InstanceEventMask =
          EPhysXInstanceEventFlags::PostRemove
        | EPhysXInstanceEventFlags::PostConvert;
}

void AMyInstancedActor::OnInstancePostRemove_Implementation(
    FPhysXInstanceID ID,
    EPhysXInstanceRemoveReason Reason,
    const FTransform& WorldTransform,
    bool bSuccess)
{
    if (!bSuccess)
    {
        UE_LOG(LogTemp, Warning,
            TEXT("Failed to remove PhysX instance %u"), ID.GetNumericID());
        return;
    }

    UE_LOG(LogTemp, Log,
        TEXT("Instance %u removed (%s) at %s"),
        ID.GetNumericID(),
        *UEnum::GetValueAsString(Reason),
        *WorldTransform.GetLocation().ToString());
}

void AMyInstancedActor::OnInstancePostConvert_Implementation(
    FPhysXInstanceID ID,
    bool bToStorage,
    const FTransform& WorldTransform,
    bool bSuccess)
{
    if (!bSuccess)
    {
        UE_LOG(LogTemp, Warning,
            TEXT("Failed to convert instance %u"), ID.GetNumericID());
        return;
    }

    UE_LOG(LogTemp, Log,
        TEXT("Instance %u converted %s at %s"),
        ID.GetNumericID(),
        bToStorage ? TEXT("to STORAGE") : TEXT("to DYNAMIC"),
        *WorldTransform.GetLocation().ToString());
}
```

For Blueprints you can either:

- Implement `PhysXInstanceEvents` on a BP subclass of `APhysXInstancedMeshActor`, or  
- Bind to the multicast delegates exposed on the actor.

A screenshot of the Blueprint implementation graph can be linked as:

![Blueprint implementation of PhysXInstanceEvents](https://github.com/Dragomirson/PhysXInstancedSubsystem/blob/main/doc/Images/PhysXInstanced_1_11_BP_InstanceEvents.png)

---

## Lifetime + events combined

A common pattern is to drive cleanup or VFX when TTL expires and the instance is removed or converted:

```cpp
void AMyInstancedActor::OnInstancePostRemove_Implementation(
    FPhysXInstanceID ID,
    EPhysXInstanceRemoveReason Reason,
    const FTransform& WorldTransform,
    bool bSuccess)
{
    if (!bSuccess)
    {
        return;
    }

    if (Reason == EPhysXInstanceRemoveReason::LifetimeExpired)
    {
        if (UWorld* World = GetWorld())
        {
            UGameplayStatics::SpawnEmitterAtLocation(
                World,
                LifetimeExpireFX,     // UParticleSystem*
                WorldTransform,       // const FTransform&
                true,                 // bAutoDestroy
                EPSCPoolMethod::None, // PoolingMethod
                true                  // bAutoActivate
            );
        }
    }
}
```

## 1.10

### Git commit message
**Summary:** Add PxActor userData mapping, storage↔dynamic conversion and deferred force/query tasks for PhysX instanced bodies

**Description:**
- Added per-instance PxActor `userData` binding via `FPhysXInstanceUserData` and `UserDataByID` so each PhysX rigid actor can be resolved back to a stable `FPhysXInstanceID`. The subsystem now sets/clears this user data whenever bodies are created, queued for scene insertion or destroyed.
- Introduced a slot-mapping layer (`FPhysXInstanceSlotKey` + `InstanceIDBySlot`) with helpers to add/remove/rebuild mappings and a robust `RemoveInstanceByID()` path that works correctly for both compacting `RemoveInstance` and UE5’s `RemoveAtSwap` behaviour.
- Reworked `ConvertInstanceToStaticStorage()` so it keeps the same `FPhysXInstanceID` and re-binds it to the storage ISM component/index instead of unregistering the instance; added the inverse operation `ConvertStorageInstanceToDynamic()` that moves a storage instance to a dynamic actor and creates a new PhysX body.
- Added a deferred per-instance task queue (`FPhysXInstanceTask`) with a per-frame budget, and refactored `AddImpulseToInstance`, `AddForceToInstance`, `PutInstanceToSleep` and `WakeInstanceUp` (plus their Advanced variants) to enqueue tasks that are executed only after the body exists and is inserted into a PhysX scene. Storage-owned instances can optionally be auto-converted to dynamic before the task is applied.
- Implemented `AddRadialImpulse()` that gathers all instances in radius (optionally including storage), computes per-instance impulses and enqueues them as tasks; integrated optional debug drawing controlled by a new `EPhysXInstancedQueryDebugMode` enum.
- Added high-level query helpers for instanced bodies: PhysX-only raycast (`RaycastPhysXInstanceID`), hybrid raycast that also sees storage (`RaycastInstanceID`), PhysX sweep (`SweepSphereInstanceID`) and mixed overlap (`OverlapSphereInstanceIDs`), all with optional debug visualization.
- Hardened instance queries and removal: `IsInstanceValid`, `GetInstanceInfo`, `FindNearestInstanceAdvanced` and the new removal/conversion paths now validate component lifetime and instance indices, rebuild slot mappings when needed and can auto-destroy empty storage actors.
- Improved pending-add handling by caching `World` in `FPendingAddActorEntry`, using a sliding-window queue with compaction, and ensuring userData setup and wake-up for simulating bodies when they finally enter the PhysX scene.

### Highlights
- Adds a **stable link** from PhysX rigid actors back to `FPhysXInstanceID` via `PxActor::userData`, so raw PhysX hits/overlaps/sweeps can be mapped directly to subsystem/Blueprint instance handles.
- Introduces a **robust slot-mapping layer** between `(ISM component, InstanceIndex)` and `FPhysXInstanceID`, with a unified `RemoveInstanceByID()` path that stays correct even when ISM uses compacting removal or swap-with-last behaviour.
- Makes **dynamic ↔ storage conversion** a pair of first-class operations: `ConvertInstanceToStaticStorage()` preserves the instance handle and rebinds it to a storage ISM, while `ConvertStorageInstanceToDynamic()` performs the inverse move and creates a new PhysX body.
- Refactors forces/impulses and sleep/wake into **deferred per-instance tasks** that only execute once the body exists and is inserted into a `PxScene`, fixing edge cases where impulses on freshly spawned or pending-add bodies were silently lost.
- Adds **radial impulse** and a richer **query API** (raycast, sphere sweep, sphere overlap, nearest-instance search) with optional debug drawing modes to help target and visualize instanced bodies in gameplay logic.
- Tightens **validation and cleanup** around instance queries, conversions and storage actors, reducing the risk of stale pointers, out-of-range indices and orphaned storage-only actors.

### What changed (overview)
1. **PhysX userData + ID/slot mapping**  
   The subsystem now owns a small `FPhysXInstanceUserData` object per body, stored in `PxRigidActor::userData` and pointing at a stable `FPhysXInstanceID`. At the same time, it tracks a bidirectional mapping between `(InstancedMesh, InstanceIndex)` and `FPhysXInstanceID` via `FPhysXInstanceSlotKey` and `InstanceIDBySlot`. Any path that removes, converts or reindexes instances keeps both userData and slot mappings in sync, so PhysX → ID → ISM resolution is reliable.

2. **Storage conversion and deferred tasks**  
   `ConvertInstanceToStaticStorage()` no longer unregisters the instance: instead it rebinds the same ID to a storage ISM index with collision, while `ConvertStorageInstanceToDynamic()` moves that visual instance back onto a dynamic actor and creates a new body. Forces, impulses and sleep/wake operations are now expressed as `FPhysXInstanceTask` entries processed each tick under a per-frame budget, optionally auto-converting storage instances to dynamic and waiting for scene insertion before touching PhysX.

3. **Queries and debug visualization**  
   New helpers like `RaycastPhysXInstanceID`, `RaycastInstanceID`, `SweepSphereInstanceID` and `OverlapSphereInstanceIDs` make it easy to find and interact with instanced bodies directly from gameplay or Blueprints. They can operate on pure PhysX, on mixed PhysX+storage, and support configurable debug modes that draw rays, sweeps and hit markers together with resolved instance IDs, which greatly simplifies tuning and debugging complex scenes.


---

## 1.09

### Git commit message
**Summary:** PhysXInstanced: fix async active-actor filtering, wake up newly added simulating bodies and avoid redundant mesh sync

**Description:**
- `APhysXInstancedMeshActor`:
  - `OnConstruction` now only calls `InstancedMesh->SetStaticMesh(InstanceStaticMesh)` when `InstanceStaticMesh` is non-null **and** different from the current static mesh, avoiding redundant mesh assignment on every reconstruction and preserving meshes that may have been set directly on the component.
- `UPhysXInstancedWorldSubsystem` – `AsyncPhysicsStep`:
  - Changed the early-out condition from “no simulating bodies” to “no instances at all”: `AsyncPhysicsStep` now runs as long as there is at least one registered instance, even if all bodies are currently sleeping. Stats (`BodiesTotal`, `BodiesSimulating`, `BodiesSleeping`, `InstancesTotal`) are explicitly reset to `0` only when there are no instances at all.
  - Tightened active-actor filtering: `bUseActiveActorFilter` is now enabled only when `ActiveActorsSet` is non-empty and a valid `PxScenePtr` is available, and the filter is applied only if `RigidDynamic->getScene() == PxScenePtr`. If the body belongs to a different scene (e.g. sync vs async), `ActiveActorsSet` is ignored and the body is treated as active.
- `UPhysXInstancedWorldSubsystem` – `ProcessPendingAddActors`:
  - After calling `Body.AddActorToScene()`, the subsystem now force-starts simulation for bodies that were registered as simulating:
    - Looks up the underlying `PxRigidDynamic`,
    - Clears `PxActorFlag::eDISABLE_SIMULATION`,
    - Clears `PxRigidBodyFlag::eKINEMATIC`,
    - Calls `wakeUp()`.
  - This fixes Manual/Grid spawned bodies that could previously enter the scene in a sleeping or disabled state and never start simulating despite `bSimulating = true` on the instance.

### Highlights
- Fixes a critical edge case where **manually / grid-spawned bodies** could be added to the PhysX scene in a disabled/sleeping state and never start simulating, even though the subsystem considered them `bSimulating = true`.
- Makes the **ActiveActors filtering** safe when using multiple PhysX scenes (sync vs async): bodies in a different scene are no longer accidentally culled by a mismatched `ActiveActorsSet`.
- Ensures `AsyncPhysicsStep` continues to run as long as there are instances, so statistics and timers remain correct even when **all bodies are sleeping**.
- Reduces construction-time overhead and avoids unintended overrides by only reassigning the static mesh to `InstancedMesh` when it has actually changed.

### What changed (overview)
1. **Actor side**  
   `APhysXInstancedMeshActor::OnConstruction` became less aggressive: it respects any mesh that might have been set directly on the component, and only calls `SetStaticMesh()` when `InstanceStaticMesh` is valid and differs from the current value. This prevents unnecessary mesh reassignments during reconstruction and keeps the actor friendlier to external/editor setup.

2. **Subsystem side (async step & scene attach)**  
   The world subsystem now:
   - Treats `AsyncPhysicsStep` as active whenever there is at least one instance, not just when some bodies are simulating, which keeps stats and timing logic in sync for fully sleeping worlds.
   - Uses a stricter `ActiveActorsSet` filter that only applies when the body is in the same `PxScene` as the filtered set, so sync/async scenes don’t interfere with each other.
   - After adding a body to the scene in `ProcessPendingAddActors`, explicitly enables simulation and wakes up any instance that is marked as simulating, so newly registered Manual/Grid bodies reliably start moving once they hit the PhysX scene.

## 1.08

### Git commit message
**Summary:** Refine storage collision, pending-add queue and lifetime stats in PhysX instanced subsystem

**Description:**
- Plugin:
  - Bumped plugin `VersionName` from **1.07** to **1.08**.
- `APhysXInstancedMeshActor`:
  - Added a unified `ApplyCollisionSettings()` helper that configures `InstancedMesh` physics, collision and navigation based on `bStorageOnly`, `bDisableISMPhysics`, `InstancesCollisionProfile`, `StorageCollisionProfile`, `StorageCollisionEnabled`, `bInstancesAffectNavigation` and `bStorageInstancesAffectNavigation`.
  - `OnConstruction` now:
    - Uses `SetCollisionProfileName()` on `InstancedMesh` instead of writing to `BodyInstance` directly, so ISM collision and navigation are both driven by the selected profile.
    - For storage-only actors, prefers `StorageCollisionProfile` (when set), otherwise falls back to `InstancesCollisionProfile`, and applies `StorageCollisionEnabled` + `bStorageInstancesAffectNavigation`.
  - `BeginPlay` mirrors the same logic at runtime:
    - Always calls `SetSimulatePhysics(false)` on `InstancedMesh` for storage actors.
    - Applies `StorageCollisionProfile` / `InstancesCollisionProfile` via `SetCollisionProfileName()` and chooses `StorageCollisionEnabled` / `bStorageInstancesAffectNavigation` or `bInstancesAffectNavigation` depending on the `bStorageOnly` / `bDisableISMPhysics` combination.
- `UPhysXInstancedWorldSubsystem` – storage & conversion:
  - `SpawnPhysicsInstance` now completely ignores actors with `bIsStorageActor` or `bStorageOnly` when searching for a dynamic owner, so storage-only actors are never reused for dynamic spawns.
  - `ConvertInstanceToStaticStorage()` was hardened:
    - Requires `InstanceOverrideMaterials` arrays on source and storage actors to have the same length (otherwise aborts conversion).
    - Marks the storage actor as both `bStorageOnly` and `bIsStorageActor` when created for storage mode.
    - Uses `SetCollisionProfileName()` on the storage ISM (`StorageCollisionProfile` or `InstancesCollisionProfile`) instead of writing to `BodyInstance`.
    - When hiding the source visual instance, does **not** remove it from the ISM; instead invalidates the corresponding entry in `RegisteredInstanceIDs` (by index or value) while keeping the ISM instance index stable.
  - `EPhysXInstanceStopAction::ConvertToStorage` inside `AsyncPhysicsStep` now:
    - Calls `ConvertInstanceToStaticStorage(ID, /*bCreateStorageActorIfNeeded=*/true)` on the game thread.
    - On success, treats `JobData.Data` / `ISMC` / `RigidDynamic` as invalid and exits the lambda immediately.
    - Falls back to destroying the body and clearing `bSimulating` if conversion fails.
- `UPhysXInstancedWorldSubsystem` – queues, indices & stats:
  - Added a cached `CachedWorld` (`TWeakObjectPtr<UWorld>`) and `PendingAddActorsHead` index, initialized in `Initialize()` and cleared in `Deinitialize()`, to avoid repeated `GetWorld()` calls and expensive `RemoveAt(0)` operations on the pending-add queue.
  - Extended `FPendingAddActorEntry` with a cached `World` pointer and reworked `EnqueueAddActorToScene()` / `ProcessPendingAddActors()`:
    - Each entry caches `InstancedMesh->GetWorld()` once at enqueue time.
    - `ProcessPendingAddActors()` advances a sliding window over the queue using `PendingAddActorsHead + MaxAddActorsPerFrame`, and periodically compacts or resets the array when the head reaches the end or the array grows too large.
    - Skips entries whose cached `World` no longer matches the subsystem’s `CachedWorld`, so actors from dead worlds are ignored safely.
  - Reworked `FixInstanceIndicesAfterRemoval()`:
    - Now receives both `RemovedIndex` and the pre-removal `OldLastIndex`.
    - Early-outs if the removed instance was already the last one.
    - Otherwise only rewrites entries whose `InstanceIndex == OldLastIndex` for the same ISM component, mirroring the ISM “swap-with-last” behaviour without touching the rest of the mapping.
  - Added `NumBodiesLifetimeCreated` (`uint64`) as a lifetime counter for all PhysX bodies created by the subsystem:
    - Reset in `Initialize()`, incremented in `RegisterInstance()`, `RegisterInstancesBatch()` and `SetInstancePhysicsEnabled()` whenever a new body is created.
    - Exposed as `STAT_PhysXInstanced_BodiesLifetimeCreated` and updated both in the early-out path (when there are no simulating bodies) and at the end of `AsyncPhysicsStep()`.
  - `RegisterInstancesBatch()` now initializes `NewData.bWasSleeping = false` for all newly registered instances so sleep-tracking starts from a clean state.

### Highlights
- Clearly separates **dynamic** vs **storage-only** actors at both the actor and subsystem level:
  - Storage actors get their own collision profiles, nav flags and physics settings.
  - Dynamic spawns never accidentally attach to storage actors.
- Makes **ConvertToStorage** a first-class, robust path:
  - Validates override materials, configures storage collision, and preserves ISM indices while invalidating instance IDs.
- Improves **pending-add** performance and robustness:
  - Sliding-window queue with cached `World` pointers avoids unnecessary allocations and safely skips actors from destroyed worlds.
- Adds a **lifetime bodies counter** (`NumBodiesLifetimeCreated`) for better insight into how many PhysX bodies passed through the subsystem over time.

### What changed (overview)
1. **Actor side**  
   `APhysXInstancedMeshActor` now has a single source of truth (`ApplyCollisionSettings()`) for configuring physics/collision/navigation on the ISM component, with special handling for storage-only actors. Both construction and runtime setup funnel through this helper, which fixes edge cases where storage actors behaved like half-disabled dynamic ones.

2. **Subsystem side**  
   The world subsystem treats storage-only actors as a separate population:
   - They are skipped when choosing an owner for new dynamic bodies.
   - Conversion to storage (`ConvertInstanceToStaticStorage`) is stricter (materials, flags, collision profile) and preserves ISM instance indices, only invalidating logical instance IDs.
   - The pending-add queue is now efficient at scale and resilient to world teardown, and `NumBodiesLifetimeCreated` tracks how many bodies have ever been created, not just how many exist right now.

### Files changed
- `PhysXInstancedSubsystem.uplugin`
- `Source/PhysXInstancedSubsystem/Public/Actors/PhysXInstancedMeshActor.h`
- `Source/PhysXInstancedSubsystem/Private/Actors/PhysXInstancedMeshActor.cpp`
- `Source/PhysXInstancedSubsystem/Public/Subsystems/PhysXInstancedWorldSubsystem.h`
- `Source/PhysXInstancedSubsystem/Private/Subsystems/PhysXInstancedWorldSubsystem.cpp`

---

## 1.07

### Git commit message
**Summary:** Fix render-update triggering for PhysX batch instance transforms (UE4.27)

**Description:**
- Bumped plugin `VersionName` to **1.07**.
- Ensured PhysX-driven per-instance transform updates correctly invalidate ISM render data by forcing a non-zero `InstanceUpdateCmdBuffer.NumEdits` before `MarkRenderStateDirty()`.
- Switched from incrementing `NumEdits` to setting it to **1 per batch** to avoid unbounded growth while still triggering the engine’s “instance data changed” path.

### Highlights
- Fixed UE4.27 render invalidation for **batched** PhysX-driven instance transform updates.
- Ensures the engine reliably rebuilds ISM instance render data after a batch apply, without relying on non-exported engine symbols.

### What changed
- **Render update triggering (UE4.27):**
  - After applying a batch of per-instance transforms, the engine may *not* rebuild instanced render data if it doesn’t detect edits in `InstanceUpdateCmdBuffer`.
  - Since `FInstanceUpdateCmdBuffer::Edit()` is **not exported** in UE4.27 (calling it from a plugin can fail with `LNK2019`), the fix uses the public field:
    - Sets `InstanceUpdateCmdBuffer.NumEdits = 1` **once per batch**, then calls `MarkRenderStateDirty()`.
  - Important: this is intentionally **not** an ever-growing counter. The goal is “non-zero”, not “counting edits”.

### How it works
`UInstancedStaticMeshComponent` uses `InstanceUpdateCmdBuffer` to decide whether instance render data must be rebuilt. For batched PhysX updates where you write directly into `PerInstanceSMData`, the engine may miss that signal. Forcing `NumEdits` to a non-zero value makes the engine follow its standard “instance data changed” path on the next render-state rebuild.

### Files changed
- `PhysXInstancedSubsystem.uplugin`
- `Source/PhysXInstancedSubsystem/Private/Components/PhysXInstancedStaticMeshComponent.cpp`

---

## 1.06

### Git commit message
**Summary:** Add editor-only billboard icon for APhysXInstancedMeshActor

**Description:**
- Added an editor-only icon loader that reads `Resources/T_PhysXInstancedMeshActorIcon.png` from the plugin folder, decodes it via `ImageWrapper`, builds a transient `UTexture2D`, and caches it to avoid repeated PNG decode.
- Added an editor-only `UBillboardComponent` to `APhysXInstancedMeshActor` and assigned the loaded sprite so the actor is easier to spot in the level.
- Kept runtime behavior unchanged: everything is wrapped in `#if WITH_EDITORONLY_DATA`.

### Highlights
- Added an **editor-only** billboard + icon for `APhysXInstancedMeshActor` to make the actor easier to identify in a level.
- No runtime impact: everything is guarded by `#if WITH_EDITORONLY_DATA`.

### What changed

#### Editor-only icon loading
- Added `LoadPhysXBillboardIcon()` (under `#if WITH_EDITORONLY_DATA`) that:
  - Locates the plugin directory via `IPluginManager::Get().FindPlugin("PhysXInstancedSubsystem")`.
  - Loads `Resources/T_PhysXInstancedMeshActorIcon.png` into memory.
  - Decodes PNG via `ImageWrapper` into **BGRA 8-bit**.
  - Creates a transient texture via `UTexture2D::CreateTransient(Width, Height, PF_B8G8R8A8)`.
  - Configures it for “icon-like” usage:
    - `NeverStream = true`
    - `SRGB = true`
  - Copies decoded pixels into mip 0, calls `UpdateResource()`.
  - Caches the resulting texture in a `static TStrongObjectPtr<UTexture2D>` so it is created/decoded only once.

#### Editor-only billboard component
- In the actor constructor (editor-only):
  - Creates `UBillboardComponent` as `PhysXBillboard`.
  - Attaches to `SceneRoot`.
  - Sets `bHiddenInGame = true` and `SetIsVisualizationComponent(true)`.
  - Assigns the sprite texture returned by `LoadPhysXBillboardIcon()` (if available).

#### Header change
- Added an editor-only property:
  - `UPROPERTY() UBillboardComponent* PhysXBillboard = nullptr;`

### Files changed
- `Source/PhysXInstancedSubsystem/Private/Actors/PhysXInstancedMeshActor.cpp`
- `Source/PhysXInstancedSubsystem/Public/Actors/PhysXInstancedMeshActor.h`

### Notes
- Requires the icon file to exist:
  - `Resources/T_PhysXInstancedMeshActorIcon.png`
- Pure editor visualization: does not affect packaged builds or runtime behavior.

---

## 1.05

### Git commit message
**Summary:** Expose PhysX-aware instanced mesh component API for transform and custom data sync

**Description:**
- `APhysXInstancedMeshActor`:
  - In the constructor, explicitly assigns `InstancedMesh->OwningPhysXActor = this` so the component always has a stable back-reference to its owning PhysX instanced actor, even before `BeginPlay`.
- `UPhysXInstancedStaticMeshComponent`:
  - Promoted to a PhysX-specific component: updated `UCLASS` to `ClassGroup=(PhysX)`, `BlueprintType`, `Blueprintable` and `BlueprintSpawnableComponent`.
  - Implemented an explicit constructor that disables built-in per-instance physics and collision by default (`BodyInstance.bSimulatePhysics = false`, `SetCollisionEnabled(NoCollision)`) and reserves four custom data floats per instance to carry flags like “is sleeping” and debug color channels.
  - Overrode `ShouldCreatePhysicsState()` to always return `false` and left `OnCreatePhysicsState()` / `OnDestroyPhysicsState()` intentionally empty to avoid `UInstancedStaticMeshComponent::CreateAllInstanceBodies()` and keep all rigid bodies owned by the PhysX instanced world subsystem instead of the ISM.
  - Added:
    - `RebuildFromPhysXTransforms(const TArray<FTransform>& WorldTransforms)` — bulk rebuild from world-space PhysX transforms.
    - `UpdateInstanceFromPhysX(int32 InstanceIndex, const FTransform& WorldTransform, bool bTeleport)` — update a single instance from PhysX pose.
    - `SetInstanceCustomDataFromPhysX(int32 InstanceIndex, const TArray<float>& CustomData)` — push per-instance floats into the ISM custom data buffer via `SetCustomData()`.
  - Hooked into `OnRegister()` / `OnUnregister()` to automatically cache and clear `OwningPhysXActor` by casting `GetOwner()` to `APhysXInstancedMeshActor`.

### Highlights
- Turned `UPhysXInstancedStaticMeshComponent` into a dedicated PhysX-aware render component:
  - Explicitly prevents ISM from creating its own physics bodies.
  - Adds helpers for bulk transform rebuilds and per-instance transform/custom-data updates driven by the PhysX subsystem.

### Runtime behavior (what this enables)
This version formalizes the separation of responsibilities:
- The **world subsystem** owns and simulates all PhysX rigid bodies.
- The **instanced static mesh component** becomes a controlled rendering transport for:
  - transforms (bulk rebuild or per-instance updates)
  - lightweight per-instance custom data (sleep/debug flags, etc.)

---

## 1.04

### Git commit message
**Summary:** PhysXInstanced: world subsystem, async async-step batching and debug tooling

**Description:**
- Converted the plugin to a proper world-level subsystem (`UPhysXInstancedWorldSubsystem`) and added CoreRedirects + module/uplugin/Build.cs updates so existing content keeps working after the class rename/refactor.
- Reworked the public API around `APhysXInstancedMeshActor`: the actor now owns a thin `UPhysXInstancedStaticMeshComponent` for rendering, exposes structured spawn requests/results (`FPhysXSpawnInstanceRequest` / `FPhysXSpawnInstanceResult`) and a simple batch helper `SpawnPhysicsInstancesFromActorBatch()` to create many instances in one call.
- Introduced a central registration layer in `UPhysXInstancedWorldSubsystem`: `RegisterInstance()` for single entries and `RegisterInstancesBatch()` for bulk registration. Internally both paths share the same `FPhysXInstanceData` storage and can create PhysX bodies in a batched way.
- Added a per-frame budget for adding new rigid bodies to the PhysX scene (`MaxAddActorsPerFrame`, with Blueprint getters/setters). New bodies are queued and then added to `PxScene` gradually, which removes hard hitches when thousands of instances are spawned in one frame.
- Implemented a proper async update pipeline: `AsyncPhysicsStep()` now builds a compact job list on the game thread, processes those jobs in `ParallelFor` (toggled via `physxinstanced.AsyncStep.Parallel` / `physxinstanced.AsyncStep.MaxJobsPerFrame`) and applies results in a final pass. Worker lambdas operate only on `FPhysXInstanceData` + cached configs, without touching `UObjects`.
- Formalized auto-stop and CCD control in data types (`FPhysXInstanceStopConfig` / `FPhysXInstanceCCDConfig`) and exposed high-level helpers on `APhysXInstancedMeshActor` (auto-stop helpers + CCD config). All stop/KillZ/safety decisions are now done inside the async jobs.
- Updated `FPhysXInstanceData` to track `bWasSleeping`, `SleepTime` and `FallTime`. `AsyncPhysicsStep` skips transform sync for long-sleeping bodies and only updates timers, so “storage” mode can hold a very large number of sleeping instances almost for free on the CPU.
- Split low-level PhysX access into `PhysXSupportCore` (`GetPhysXSceneFromWorld`) and `PhysXRigidDynamicHelper` (`FPhysXRigidDynamicWrapper`, `CreateRigidDynamicActor`). `FPhysXInstancedBody::CreateFromInstancedStaticMesh()` now builds shapes via these helpers and only uses the global PhysX entry points instead of duplicating engine-specific code.
- Instrumented the subsystem with a dedicated `stat PhysXInstanced` group: cycle stats for AsyncPhysicsStep phases, body creation, batched registration and job worker, plus counters for total/simulating/sleeping bodies, jobs per frame and instance count.
- Reworked debug drawing into `FPhysXInstancedDebugDraw` with CVars (`physx.Instanced.DebugDraw*`, max distance, max instances, frame step). Debug shapes are culled by camera distance and hard-clamped by instance count so debug visualization is usable even with tens of thousands of bodies.

### Highlights
- Consolidated the “instances + PhysX” stack around a proper world-level subsystem.
- Introduced async-step batching + debug tooling and structured stop/CCD decision-making in the async jobs.
- Added profiling hooks and safer debug draw at scale.

### How it works (overview)
The world subsystem owns all bodies and drives a 3-stage update:
1. Build job list + cache per-actor settings on the game thread.
2. Evaluate physics state and stop/CCD/safety conditions on worker threads without touching UObjects.
3. Apply transforms/actions and update stats on the game thread, with minimized render-state invalidation calls.

---

## 1.03

### Git commit message
**Summary:** Optimize PhysX instanced spawning and async step via batching, multithreaded jobs and deferred scene attachment

**Description:**
- `APhysXInstancedMeshActor`:
  - Added a Blueprint helper `SpawnPhysicsInstancesFromActorBatch()` that spawns multiple PhysX-driven instances based on an array of world transforms and returns per-instance `FPhysXSpawnInstanceResult`, preserving input order.
  - Switched `BuildAndRegisterInstances()` to a batch path: instead of registering each instance one by one, it now collects instance indices and calls `RegisterInstancesBatch()` on the world subsystem, filling `RegisteredInstanceIDs` in the same order.
  - Extended runtime config: custom KillZ (`bUseCustomKillZ / CustomKillZ / LostInstanceAction`) and a Blueprint auto-stop API (`SetAutoStopEnabled`, `ConfigureAutoStopBasic`, `SetAutoStopAction`, `ConfigureAutoStopSafety`, `GetAutoStopConfig`), so behaviour can be tuned at runtime without touching C++.
- `UPhysXInstancedWorldSubsystem`:
  - Marked the subsystem as `Config=Game` and introduced `RegisterInstancesBatch()`, an optimized entry point for mass registration of ISM instances that can create bodies in parallel.
  - Implemented a deferred “add to PhysX scene” pipeline:
    - `FPhysXInstanceBody` now has `AddActorToScene(UWorld*)`, which adds `PxRigidDynamic` to the proper `PxScene` and guards against double-add.
    - Added a `PendingAddActors` queue (`FPendingAddActorEntry`) plus `EnqueueAddActorToScene()` and `ProcessPendingAddActors()` to push new bodies into the scene gradually instead of all in a single frame.
    - Exposed a per-frame budget `MaxAddActorsPerFrame` with Blueprint accessors `GetMaxAddActorsPerFrame()` / `SetMaxAddActorsPerFrame()`, so projects can trade spawn speed against frame hitches.
  - Reworked `AsyncPhysicsStep` into a job-based, multithread-friendly pipeline:
    - Introduced an internal job struct `FPhysXInstanceAsyncStepJob` and a static `TArray GAsyncStepJobs` reused every frame to avoid allocations.
    - Phase 0 (game thread): scans `Instances`, skips non-simulating or invalid bodies, verifies `InstanceIndex` ranges, and builds a per-actor frame cache (`FActorFrameConfig`) for auto-stop, CCD and KillZ settings to avoid repeated `GetOwner()`/`Cast` calls.
    - Phase 1 (worker threads): reads Px state (transform, velocities, sleeping flag), updates `SleepTime` / `FallTime`, decides on auto-stop / KillZ / max-distance and whether CCD should be enabled/disabled, and writes the results into the job struct.
    - Phase 2 (game thread): applies decisions back to ISM components and instance data, updates stats (total/simulating/sleeping), and collects `DirtyComponents` to call `MarkRenderStateDirty()` once per component instead of once per instance.
  - Improved robustness:
    - Early-out if `NumBodiesSimulating <= 0`, while still keeping stats in sync.
    - Skips bodies that are not yet in any PhysX scene (`RigidDynamic->getScene() == nullptr`), resetting timers so they don’t accidentally trigger stop logic before being activated.
    - Added stricter `InstanceIndex` validation with detailed logs and cleanup (destroy body, clear `bSimulating`, reset timers) when an ISM index goes out of range.
- Types & body data:
  - Extended `FPhysXInstanceCCDConfig` with `MaxCCDVelocity` to allow `AutoByVelocity` to work within a configurable speed band instead of a single lower threshold.
  - Extended `FPhysXInstanceData` with `bWasSleeping` to detect transitions “awake → sleeping” so long-sleeping bodies can skip redundant transform updates. `SleepTime` and `FallTime` remain the basis for auto-stop and safety rules.
  - Added a `UWorld` forward declaration for `FPhysXInstanceBody::AddActorToScene()` and declared internal multithreaded evaluation helpers (job snapshot structs) to support the new AsyncPhysicsStep pipeline.
- Debugging & profiling:
  - Tightened up `physx.Instanced` debug draw: clarified its development-only nature and added CVars for maximum draw distance, maximum instances per frame and frame-step, so debug visualization remains cheap even for tens of thousands of bodies.
  - Introduced a `PhysXInstanced` stat group and per-operation stats (AsyncPhysicsStep, CreateBody, RegisterInstance, DebugDraw, plus counters for total/simulating/sleeping bodies) that can be inspected via `stat PhysXInstanced`.
  - Updated `UPhysXInstancedAsyncComponent` to work with `UPhysXInstancedWorldSubsystem` and added consistent module header comments.

### Highlights
- Optimized mass spawning and async stepping using batching, multithreaded jobs, and deferred scene attachment.
- Reduced hitches when spawning thousands of instances by spreading PhysX scene attachment across frames.

---

## 1.02

### Git commit message
**Summary:** Add auto-stop, CCD and spawn APIs to the PhysX instanced world subsystem

**Description:**
- Plugin / module:
  - Added CoreRedirect from the old `UPhysXInstancedSubsystem` class name to `UPhysXInstancedWorldSubsystem` in `DefaultPhysXInstancedSubsystem.ini`.
  - Updated `PhysXInstancedSubsystem.uplugin`: set `SupportURL` to the Discord server, changed `LoadingPhase` to `PreLoadingScreen`, limited platform support to Win64 (denying iOS), and added `PhysicsCore` to `AdditionalDependencies`.
  - Renamed the module class from `FPhysXInstancedSubsystemModule` to `FPhysXInstancedSubsystem` and updated includes accordingly.
  - Cleaned up `PhysXInstancedSubsystem.Build.cs` (simplified `PCHUsage` usage and minor formatting).
- Types & IDs:
  - Extended `PhysXInstancedTypes` with new enums for auto-stop and CCD control: `EPhysXInstanceStopCondition`, `EPhysXInstanceStopAction`, `EPhysXInstanceCCDMode` and `EPhysXInstanceActorMode`.
  - Introduced `FPhysXInstanceStopConfig` and `FPhysXInstanceCCDConfig` to describe per-actor auto-stop and CCD behavior, including velocity thresholds, min “stopped” time, max fall time and max distance from the actor.
  - Added `FPhysXSpawnInstanceRequest` and `FPhysXSpawnInstanceResult` as high-level Blueprint-friendly types for spawning a single PhysX-driven instance via the subsystem.
  - Reworked `FPhysXInstanceID` into a proper handle with an internal `uint32 UniqueID`, validity checks, equality and `GetTypeHash`.
  - Added `FPhysXActorID` as an actor-level handle (similar to `FObjectID`) plus `FPhysXActorData` to store weak references to `APhysXInstancedMeshActor` inside the subsystem.
  - Extended `FPhysXInstanceData` with bookkeeping for `bSimulating`, `SleepTime` and `FallTime` to support auto-stop and “lost body” handling.
- PhysX instance body / CCD:
  - Updated `FPhysXInstanceBody::CreateFromInstancedStaticMesh` to query `CCDConfig` from the owning `APhysXInstancedMeshActor` and decide when to enable CCD.
  - Implemented `EPhysXInstanceCCDMode` behavior:
    - Off / All / Simulating / StaticLikeStaticMesh, plus AutoByVelocity based on actor’s `MinCCDVelocity`.
  - Replaced direct `TemplateBodyInstance->bUseCCD` usage with new CCD flags, falling back to the old behavior only when no actor `CCDConfig` is provided.
  - Wired up `PxRigidBodyFlag::eENABLE_CCD` based on the resolved CCD mode.
- World subsystem (`UPhysXInstancedWorldSubsystem`):
  - Renamed and updated all references from PhysXInstancedSubsystem to PhysXInstancedWorldSubsystem and switched includes accordingly.
  - Implemented `SpawnPhysicsInstance(const FPhysXSpawnInstanceRequest&)` that:
    - Chooses/creates an owning `APhysXInstancedMeshActor` based on `ActorMode` (AlwaysCreateNew, FindOrCreateByMeshAndMats, UseExplicitActor).
    - Builds the desired material set (taking into account `bUseOverrideMaterials` and `OverrideMaterials`) for actor matching.
    - Spawns / reuses an actor, creates an ISM instance, registers it in the subsystem and returns `FPhysXSpawnInstanceResult` with Actor, InstanceIndex, InstanceID and final transform.
  - Added `ConvertInstanceToStaticStorage` to convert a dynamic PhysX-backed instance into a static storage-only `APhysXInstancedMeshActor`:
    - Destroys the PhysX body, removes the instance from the subsystem and adds a static ISM instance with collision on a matching storage actor (`bIsStorageActor`).
  - Reworked `AsyncPhysicsStep` to:
    - Track total/simulating/sleeping bodies using `FPhysXInstanceData` and `PxRigidDynamic` state.
    - Apply per-actor `AutoStopConfig` to evaluate stop conditions:
      - Supports PhysX sleep flag, velocity thresholds, combined SleepOrVelocity / SleepAndVelocity modes.
      - Accumulates `SleepTime` and executes `EPhysXInstanceStopAction` after `MinStoppedTime`.
    - Handle “lost” instances via custom KillZ (`bUseCustomKillZ / CustomKillZ` and `LostInstanceAction`).
    - Enforce safety rules from `FPhysXInstanceStopConfig`: `bUseMaxFallTime / MaxFallTime` and `bUseMaxDistanceFromActor / MaxDistanceFromActor`.
    - Respect actor `CCDConfig.AutoByVelocity` by toggling `PxRigidBodyFlag::eENABLE_CCD` on high-speed bodies.
  - Exposed and/or refined Blueprint API for instances:
    - `SpawnPhysicsInstance`, `ConvertInstanceToStaticStorage`.
    - `SetInstancePhysicsEnabled / IsInstancePhysicsEnabled`.
    - Per-instance gravity toggle, forces/impulses, `PutInstanceToSleep / WakeInstanceUp`.
    - Random instance helpers: `GetRandomInstanceID` and `GetRandomInstanceForComponent`.
    - Utility functions for mapping between components, indices and `FPhysXInstanceID`.
- `APhysXInstancedMeshActor`:
  - Switched includes to “Actors/”, “Components/” and “Types/” paths and updated module header (copyright + Discord).
  - Added `UPhysXInstancedStaticMeshComponent` as a dedicated ISM component with most configuration moved to the actor.
  - Introduced per-actor runtime handles:
    - `PhysXActorID` – the actor-level handle stored in the subsystem.
    - `RegisteredInstanceIDs` – array of `FPhysXInstanceID` for all ISM instances registered via `BuildAndRegisterInstances`.
  - Exposed additional configuration:
    - `ShapeCollisionOffset`, grid spawn settings (GridRows, GridColumns, GridLayers, spacing).
    - Instance mass and damping overrides (InstanceMassInKg, InstanceLinearDamping, InstanceAngularDamping).
    - InstanceShapeType and optional OverriddenCollisionMesh.
    - Override materials and `bOverrideInstanceMaterials` for ISM.
    - `bInstancesUseGravity`, `bDisableISMPhysics`, `bStorageOnly`, `bIsStorageActor` and `bInstancesCastShadow`.
    - `AutoStopConfig` (`FPhysXInstanceStopConfig`), `CCDConfig` (`FPhysXInstanceCCDConfig`).
    - Optional custom KillZ with `LostInstanceAction`.
  - Implemented `ApplyInstanceMaterials` and grid transform generation, called from construction / editor changes and `BuildAndRegisterInstances`.
  - Implemented registration with the world subsystem:
    - On BeginPlay, optionally auto-builds and registers all instances and registers the actor itself (`PhysXActorID`).
    - On EndPlay, unregisters the actor and all instances from the subsystem.
  - Added runtime Blueprint API:
    - Auto-stop configuration:
      - `SetAutoStopEnabled`, `ConfigureAutoStopBasic`, `SetAutoStopAction`, `ConfigureAutoStopSafety`, `GetAutoStopConfig`.
    - Index-based instance control:
      - `SetInstancePhysicsEnabled(int32 InstanceIndex, bool bEnable)` and `SetAllInstancesPhysicsEnabled`.
      - `SetInstanceGravityEnabledByIndex / IsInstanceGravityEnabledByIndex`.
      - `SetInstanceLinearVelocityByIndex / GetInstanceLinearVelocityByIndex`.
      - `SetInstanceAngularVelocityByIndex / GetInstanceAngularVelocityByIndex`.
      - `DisableInstanceAndDestroyBody` (force destroy body for a specific instance index).
    - ID helpers:
      - `GetInstanceCount`, `GetInstanceIDByIndex`, `GetInstanceNumericIDByIndex`.
      - `GetRandomInstanceID` (with optional “only simulating” flag).
      - `GetInstanceIDFromSubsystemByIndex` for resolving IDs directly from the subsystem.
      - `GetPhysXActorID / GetPhysXActorNumericID` for actor-level handle queries.
    - Spawn helper:
      - `SpawnPhysicsInstanceFromActor`, which builds `FPhysXSpawnInstanceRequest` using the actor’s mesh/materials and forwards it to the world subsystem.
- Debug draw & stats:
  - Reworked `FPhysXInstancedDebugDraw`:
    - Switched to including `Debug/PhysXInstancedDebugDraw.h` and forward-declared `UWorld`.
    - Implemented `Draw(World, Instances)` with:
      - CVars for enable/disable, frame step, maximum instances per frame and max distance.
      - Camera-based distance culling and shape-type specific debug geometry:
        `PxBoxGeometry`, `PxSphereGeometry`, `PxCapsuleGeometry`, plus simple proxy boxes for convex/triangle meshes.
  - Added `PhysXInstancedStats.{h,cpp}`:
    - Declared a new “PhysXInstanced” stat group.
    - Defined cycle stats for AsyncPhysicsStep, body creation, instance registration and debug draw.
    - Added counters for total bodies, simulating bodies and sleeping bodies, updated from AsyncPhysicsStep.
- Helpers / core:
  - Centralized `GetPhysXSceneFromWorld(UWorld*)` implementation in `PhysXSupportCore.{h,cpp}` using PhysicsCore’s `FPhysScene` and `GetPxScene()`.
  - Simplified `PhysXInstancedHelpers` to forward to `GetPhysXSceneFromWorld` in `PhysXSupportCore` instead of maintaining a duplicate implementation.
  - Updated includes and file structure to consistently use the `Actors/`, `Components/`, `Debug/`, `Subsystems/` and `Types/` folder layout, plus unified header comments and Discord link across the module.

### Highlights
- Introduced a proper **world subsystem** (`UPhysXInstancedWorldSubsystem`) and migrated the plugin to it with CoreRedirects for compatibility.
- Added formal, per-actor **Auto-Stop** and **CCD** configuration with runtime/Blueprint controls.
- Implemented high-level **spawn APIs** (single instance spawn request/result) and conversion to static storage.
- Added robust debug drawing and a dedicated `stat PhysXInstanced` profile group.

### Runtime overview (what’s new)
- Spawning a PhysX-driven instance goes through `SpawnPhysicsInstance(FPhysXSpawnInstanceRequest)` and returns a `FPhysXSpawnInstanceResult` (Actor, InstanceIndex, InstanceID, final transform).
- `AsyncPhysicsStep` evaluates auto-stop, KillZ and safety rules using per-instance timers (`SleepTime`, `FallTime`) and per-actor configs (`AutoStopConfig`, `CCDConfig`).
- `ConvertInstanceToStaticStorage` supports converting simulated bodies into storage-only ISM instances on a dedicated storage actor.

---

## 1.01

### Added
- Debug visualization for PhysX capsule shapes (toggleable via console variable).

### Fixed
- Capsule debug drawing alignment and PhysX halfHeight → Unreal capsule height mapping to match real collision.

### Changed
- Capsule shape creation now prefers a simple capsule (Sphyl) from the mesh `BodySetup` when available; otherwise fits a capsule to mesh bounds along the major axis.
- Added `ShapeCollisionOffset` on `APhysXInstancedMeshActor` to fine-tune collision capsule placement independently of the visual mesh.
- Added `InstanceStaticMesh` property in the **Phys X Instance** category and synchronized it to the component in `OnConstruction`.
- Cleaned up actor details panel categories to keep **Rendering** and **Phys X Instance** as primary sections.
