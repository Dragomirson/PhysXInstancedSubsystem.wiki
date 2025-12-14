# PhysX Instanced Subsystem Plugin

Welcome to the **PhysX Instanced Subsystem** documentation.

This Unreal Engine plugin provides a **world subsystem + instanced actor workflow** for managing **large amounts of PhysX-backed instanced bodies**.  
Instead of spawning thousands of separate `AActor` / `UPrimitiveComponent` objects, you keep **one (or a few) instanced mesh actors** for rendering, while the subsystem creates and updates **per-instance PhysX rigid bodies** and writes their poses back into the ISM instance transforms.

***

## Description

The plugin is built around three core pieces:

- **`UPhysXInstancedWorldSubsystem`** (World Subsystem)  
  Owns the runtime registry of instances and actors, steps/syncs physics, and exposes high-level spawn + per-instance control.

- **`APhysXInstancedMeshActor`** (Instanced Actor)  
  Holds a render `InstancedMesh` component, generates instance transforms (manual or grid), can auto-register on BeginPlay, and provides Blueprint-friendly runtime control by **instance index**.

- **`UPhysXInstancedStaticMeshComponent`** (ISM Component)  
  A specialized `UInstancedStaticMeshComponent` used by the actor. It contains helper functions to apply/batch transforms coming from PhysX and optional navigation updates.

> **Important:** This plugin targets **UE4 PhysX** builds. Most functionality is compiled behind `PHYSICS_INTERFACE_PHYSX`.  
> On non-PhysX builds, physics calls are expected to become no-ops / return “false”.

***

## Key Features

- **Stable per-instance handles (`FPhysXInstanceID`)**  
  Control physics without holding raw pointers and without relying on fragile instance indices.

- **High-level spawn API (`SpawnPhysicsInstance`)**  
  Spawn a new instanced visual + optional PhysX body, with automatic actor selection (create new / find matching / explicit actor).

- **Batch registration for massive counts**  
  Register many ISM instances in one call, with optional parallel body creation.

- **Per-instance physics control**  
  Enable/disable simulation, apply impulses/forces, set velocities, gravity toggles, sleep/wake.

- **Auto-stop system**  
  Automatically detect “stopped” bodies (sleep/velocity thresholds) and perform actions:
  disable sim, destroy body, destroy+remove instance, or convert to static storage.

- **Static storage workflow**  
  Convert dynamic instances to **storage-only actors** (no bodies), keeping collision/visuals.

- **Editor-friendly instancing**  
  Manual transform lists, Grid generator, and a one-click “BuildAndRegisterInstances” workflow.

- **Debugging tools**  
  PhysX debug draw via console variables + stats counters.

***

## Requirements / Compatibility

- Unreal Engine **PhysX** builds (UE4.x).
- The plugin is designed to work with **Instanced Static Mesh** workflows (ISM-like transforms).
- For very large instance counts, the plugin includes **per-frame budget** controls and optional parallelism.

***

## Core Concepts

### Instance Index vs Instance ID

- **Instance Index (`int32`)**: the index inside `InstancedMesh` (0..N-1).  
  This can change if you remove instances and the ISM compacts/reorders.

- **Instance ID (`FPhysXInstanceID`)**: a stable uint32-based handle stored by the subsystem.  
  Use this for gameplay references and long-lived logic.

### Storage Actors

A “storage actor” is an `APhysXInstancedMeshActor` with:

- `bStorageOnly = true` (no bodies)
- `bIsStorageActor = true` (flagged as subsystem-managed storage)

Dynamic instances can be converted to storage via:
- `UPhysXInstancedWorldSubsystem::ConvertInstanceToStaticStorage(...)`

***

## Installation

1. Copy the plugin folder into your project:
   - `YourProject/Plugins/PhysXInstancedSubsystem/`

2. Enable it:
   - **Edit → Plugins**
   - Find **PhysX Instanced Subsystem Plugin**
   - Enable and restart the editor

3. Make sure your project is using **PhysX** (UE4).

***

## Quick Start (Editor Workflow)

### 1) Place an Instanced Actor
- Add **`APhysXInstancedMeshActor`** to the level.
- Configure:
  - **Static Mesh** (`InstanceStaticMesh`)
  - (Optional) **Override Materials** (`bOverrideInstanceMaterials` + `InstanceOverrideMaterials`)
  - **Spawn Mode** (`Manual` or `Grid2D`)
  - **Physics** toggles (`bSimulateInstances`, gravity, damping, mass, etc.)
  - **Collision shape type** (`InstanceShapeType`)
  - (Optional) **ShapeCollisionOffset**

### 2) Generate Instances (pre-built OR runtime spawn)

You have two valid workflows:

#### A) Pre-build instances (Manual / Grid2D)
Use this if you want the actor to **own an initial set of instances** right away (e.g., placed level content).

- **Manual mode**
  - Fill `InstanceRelativeTransforms` (actor-space transforms).

- **Grid2D mode**
  - Set `GridRows`, `GridColumns`, `GridLayers`
  - Set spacing (`GridSpacingX/Y/Z`)
  - Optional centering (`bCenterGridXY`, `bCenterGridZ`)

#### B) Spawn instances at runtime (recommended for dynamic gameplay)
You can add **new PhysX-driven instances** at any time using Blueprint/C++ spawn helpers:

- **Blueprint node:** `Spawn Physics Instance from Actor`
  - Calls `SpawnPhysicsInstanceFromActor(...)`
  - Spawns a single PhysX-driven instance visually owned by this actor
  - Returns `FPhysXSpawnInstanceResult` (success + `InstanceID` + `InstanceIndex`, etc.)

- **Batch spawn:** `SpawnPhysicsInstancesFromActorBatch(...)`
  - Spawns multiple instances for an array of world transforms

This path uses the subsystem spawn logic internally and does **not** require building or registering a pre-existing transform list.

### 3) Build + Register (OPTIONAL)

`BuildAndRegisterInstances()` is an optional convenience step that:

- Generates transforms (Manual or Grid2D)
- Clears previously registered instances/bodies
- Adds ISM instances
- Registers the created instances in the world subsystem as a **single batch**

Use it when:
- You want to **pre-build** a transform list/grid into actual ISM instances
- You want to register them all at once (editor-time or runtime)

Skip it when:
- You only spawn instances dynamically via `SpawnPhysicsInstanceFromActor(...)` / subsystem spawn API

> Note: If `bAutoRegisterOnBeginPlay` is enabled, the actor will call `BuildAndRegisterInstances()` automatically on BeginPlay.

***

## Using in Blueprints

### Accessing the World Subsystem

In Blueprint:

- **Get World Subsystem** → `PhysXInstancedWorldSubsystem`  
  (type: `UPhysXInstancedWorldSubsystem`)

This subsystem is your main entry point for:
- spawning instances
- registering existing ISM instances
- controlling physics per instance by ID

***

### Blueprint: High-Level Spawning

Use:

- **`SpawnPhysicsInstance(Request)`** → `FPhysXSpawnInstanceResult`

#### `FPhysXSpawnInstanceRequest` (important fields)

- `ActorMode` (`AlwaysCreateNew`, `FindOrCreateByMeshAndMats`, `UseExplicitActor`)
- `StaticMesh`
- `bUseOverrideMaterials` + `OverrideMaterials`
- `ExplicitActor` (if `UseExplicitActor`)
- `InstanceWorldTransform`
- `bStartSimulating`
- `InitialLinearVelocity`
- `InitialAngularVelocityRad`

#### Result (`FPhysXSpawnInstanceResult`)
- `bSuccess`
- `Actor`
- `InstanceIndex`
- `InstanceID`
- `FinalWorldTransform`

**Typical Blueprint flow:**
1. Create request struct
2. Set mesh + transform
3. Call `SpawnPhysicsInstance`
4. Store `InstanceID` for later (impulses, toggles, etc.)

***

### Blueprint: Register Existing ISM Instances

If you already have an ISM component and instances exist, you can register them:

- `RegisterInstance(InstancedMesh, InstanceIndex, bSimulate)` → `FPhysXInstanceID`

***

### Blueprint: Per-Instance Control (by Instance ID)

Common nodes:

**Physics toggles**
- `SetInstancePhysicsEnabled(ID, bEnable, bDestroyBodyIfDisabling)`
- `IsInstancePhysicsEnabled(ID)`

**Forces / impulses**
- `AddImpulseToInstance(ID, WorldImpulse, bVelChange)`
- `AddForceToInstance(ID, WorldForce, bAccelChange)`
- `PutInstanceToSleep(ID)`
- `WakeInstanceUp(ID)`

**Properties**
- `SetInstanceGravityEnabled(ID, bEnable)`
- `IsInstanceGravityEnabled(ID)`
- `SetInstanceLinearVelocity(ID, NewVelocity, bAutoWake)`
- `GetInstanceLinearVelocity(ID, OutVelocity)`
- `SetInstanceAngularVelocityInRadians(ID, NewAngVelRad, bAutoWake)`
- `GetInstanceAngularVelocityInRadians(ID, OutAngVelRad)`

**Conversion**
- `ConvertInstanceToStaticStorage(ID, bCreateStorageActorIfNeeded)`

***

### Blueprint: Actor Convenience API (Index-Based)

`APhysXInstancedMeshActor` exposes runtime helpers that operate by **instance index**, for convenience:

- `SetInstancePhysicsEnabled(InstanceIndex, bEnable)`
- `SetAllInstancesPhysicsEnabled(bEnable)`
- `DisableInstanceAndDestroyBody(InstanceIndex)`

- `SetInstanceGravityEnabledByIndex(InstanceIndex, bEnable)`
- `IsInstanceGravityEnabledByIndex(InstanceIndex)`

- `SetInstanceLinearVelocityByIndex(InstanceIndex, NewVelocity, bAutoWake)`
- `GetInstanceLinearVelocityByIndex(InstanceIndex, OutVelocity)`
- `SetInstanceAngularVelocityByIndex(InstanceIndex, NewAngVelRad, bAutoWake)`
- `GetInstanceAngularVelocityByIndex(InstanceIndex, OutAngVelRad)`

ID helpers:
- `GetInstanceCount()`
- `GetInstanceIDByIndex(InstanceIndex)`
- `GetInstanceNumericIDByIndex(InstanceIndex)`
- `GetRandomInstanceID(bOnlySimulating)`

***

### Blueprint: Auto-Stop (Runtime Configuration)

The actor contains `AutoStopConfig` (`FPhysXInstanceStopConfig`) and exposes runtime setters:

- `SetAutoStopEnabled(bEnable)`
- `ConfigureAutoStopBasic(Condition, LinearSpeedThreshold, AngularSpeedThreshold, MinStoppedTime)`
- `SetAutoStopAction(Action)`
- `ConfigureAutoStopSafety(bUseMaxFallTime, MaxFallTime, bUseMaxDistanceFromActor, MaxDistanceFromActor)`
- `GetAutoStopConfig()`

Stop conditions:
- PhysX sleep flag / velocity thresholds / combinations

Stop actions:
- do nothing
- disable simulation
- destroy body
- destroy body + remove instance
- convert to storage

***

## Using in C++

### Includes

```cpp
#include "Subsystems/PhysXInstancedWorldSubsystem.h"
#include "Actors/PhysXInstancedMeshActor.h"
#include "Types/PhysXInstancedTypes.h"
```

Getting the subsystem

```cpp
UPhysXInstancedWorldSubsystem* PhysXWS = GetWorld()->GetSubsystem<UPhysXInstancedWorldSubsystem>();
if (!PhysXWS) return;
```

C++: High-level spawn example

```cpp
FPhysXSpawnInstanceRequest Req;
Req.ActorMode = EPhysXInstanceActorMode::FindOrCreateByMeshAndMats;
Req.StaticMesh = MyMesh;
Req.InstanceWorldTransform = SpawnTM;
Req.bStartSimulating = true;
Req.InitialLinearVelocity = FVector(0, 0, 200);
Req.InitialAngularVelocityRad = FVector::ZeroVector;

const FPhysXSpawnInstanceResult Res = PhysXWS->SpawnPhysicsInstance(Req);
if (Res.bSuccess && Res.InstanceID.IsValid())
{
    // Apply an impulse
    PhysXWS->AddImpulseToInstance(Res.InstanceID, FVector(0, 0, 50000), /*bVelChange=*/false);
}
```

## Editor + Runtime Configuration Reference

### `APhysXInstancedMeshActor` (main properties)

#### Rendering
- `InstanceStaticMesh`
- `bOverrideInstanceMaterials`
- `InstanceOverrideMaterials`
- `bInstancesCastShadow`

#### Instance generation
- `SpawnMode` (`Manual` / `Grid2D`)
- `InstanceRelativeTransforms` (Manual)

**Grid settings**
- `GridRows`
- `GridColumns`
- `GridLayers`
- `GridSpacingX`, `GridSpacingY`, `GridSpacingZ`
- `bCenterGridXY`
- `bCenterGridZ`

#### Physics behavior
- `bSimulateInstances`
- `bInstancesUseGravity`
- `bOverrideInstanceMass`, `InstanceMassInKg`
- `InstanceLinearDamping`, `InstanceAngularDamping`
- `InstanceShapeType` (`Box`, `Sphere`, `Capsule`, `Convex`, `TriangleMeshStatic`)
- `OverrideCollisionMesh` (Convex/Triangle)
- `ShapeCollisionOffset`

#### Storage
- `bStorageOnly`
- `bIsStorageActor` (subsystem-managed)
- `StorageCollisionProfile`
- `StorageCollisionEnabled`

#### Collision
- `InstancesCollisionProfile`

#### Navigation
- `bDynamicInstancesAffectNavigation`
- `bStorageInstancesAffectNavigation`
- `bInstancesAffectNavigation`

#### Runtime behavior
- `AutoStopConfig`
- `CCDConfig`
- Bounds safety:
  - `bUseCustomKillZ`
  - `CustomKillZ`
  - `LostInstanceAction`

#### Editor action
- `BuildAndRegisterInstances()` *(CallInEditor)*

***

## Subsystem Performance Controls

### Per-frame budget: “Add actors to PhysX scene”

The subsystem can defer inserting newly created bodies into the PhysX scene, limited by:

- `GetMaxAddActorsPerFrame()`
- `SetMaxAddActorsPerFrame(int32 NewMax)`

`NewMax = 0` means **“no limit”**.

### Parallelization console variables

- `physxinstanced.Register.Parallel`  
  Controls `ParallelFor` usage during **batched registration**.

- `physxinstanced.AsyncStep.Parallel`  
  Controls `ParallelFor` usage during **async step / sync**.

- `physxinstanced.AsyncStep.MaxJobsPerFrame`  
  Clamps the number of processed jobs per frame (`0` = unlimited).

***

## Debugging

### Debug draw (PhysX builds)

Enable debug rendering of PhysX shapes:

- `physx.Instanced.DebugDraw 1`

Useful CVars:
- `physx.Instanced.DebugDrawMaxDistance`
- `physx.Instanced.DebugDrawMaxInstances`
- `physx.Instanced.DebugDrawFrameStep`

### Stats

The subsystem tracks counts like:
- total registered bodies
- simulating bodies
- sleeping bodies

(See `PhysXInstancedStats.*` for the stat group and counters.)

***

## Practical Tips

- Use `MaxAddActorsPerFrame` if you spawn large bursts to avoid frame spikes.
- If you remove ISM instances, remember **instance indices can change** — store and use `FPhysXInstanceID` for gameplay.
- If you want a “resting world” workflow: enable **AutoStop** and use **ConvertToStorage** to keep visuals + collision but remove dynamic bodies.  
  This approach is ideal when you want to fill the world with a **huge amount of physical objects** over time (practically “endlessly” for gameplay), while keeping performance stable: objects simulate only while they are active, then “settle” into lightweight static storage.

***

## Contact / Support

Discord: https://discord.gg/B8prpf3vzD
