# Reference-Frame Architecture

> **Scope.** This page maps *every* element in astrotui that carries a notion of a
> reference frame, the interfaces between them, and how the type system is (and
> isn't) used across those boundaries. It reflects **PR #68** (the 2026-06-04
> frame-architecture revision of `docs/DESIGN.md`) and the **P0 code currently on
> `main`**. Where the two differ, the page says so explicitly — that gap is the
> point of this page, written to support deciding whether this is the *right*
> architecture.

## 1. The thesis everything hangs on

A camera **is** a reference frame. Rendering an object reduces to one astrodyn
call — *evaluate the object's state relative to the camera's frame*:

```rust
let s = compute_relative_state(&tree, camera.frame, object.frame); // by FrameId
let pos_cam = s.trans.position.raw_si();   // metres, in camera coordinates
let att_cam = s.rot.t_parent_this();       // object body axes, in camera frame
```

So *every* element below exists to get an object and a camera onto **nodes of one
`FrameTree`**, and to resolve transforms between those nodes.

## 2. Cast of elements that carry a frame notion

| Layer | Element | Frame notion it holds | Typed? |
|---|---|---|---|
| **astrodyn** `_quantities::frame` | `trait Frame` (**sealed**) + markers `RootInertial`, `PlanetInertial(P)`, `PlanetFixed(P)`, `Topocentric(P)`, `Ecef`, `BodyFrame(V)`, `Lvlh(C)`, `Ned(C)` … | the **closed, compile-time vocabulary** of frame *types* | ✅ compile-time |
| **astrodyn** `_quantities` | `FrameTransform(From, To)`, `RefFrameStateTyped(P, C)` | a transform/state **tagged with its two frames** | ✅ phantom types |
| **astrodyn** `_frames` | `FrameTree` (arena), `FrameNode { name, kind: RefFrameKind, state }`, `FrameId = usize` | the **runtime tree** of frame nodes + relative states | ❌ untyped arena |
| **astrodyn** `_frames` | `compute_relative_state(from, to)` / `..._typed::(From, To)` | resolves a transform **between two nodes** | both |
| **astrotui-core** `scene` | `FrameId` (string newtype) | a **stable, portable node handle** declared by a producer | ❌ string |
| **astrotui-core** `scene` | `FrameRecord { id, parent, kind, state }` | a **frame node** in the scene (PR #68 adds `kind: FrameKind`) | partial |
| **astrotui-core** `scene` | `FrameKind` (closed enum + `Other(String)`) — **PR #68** | the **classification** of a frame node | ✅ category |
| **astrotui-core** `scene` | `SceneObject.frame: FrameId` | which node an object **lives on** | ❌ string |
| **astrotui-core** `scene` | `BodyState { position, velocity, attitude: DQuat }` | a state **in its native frame** (frame is implicit via the object's `FrameId`) | ❌ |
| **astrotui-core** `render` | `Camera.frame: FrameId` | which node the **eye sits in** | ❌ string |
| **astrotui-core** `render` | `build_tree` | rebuilds an astrodyn `FrameTree`, mapping **string `FrameId` → arena `usize`** | bridge |
| **astrotui-wire** *(deferred)* | record `{ id, parent, kind, rel_state }` | the **self-describing** frame topology on the wire | string |
| **producer** *(apps/, firewalled)* | typed `FrameTransform(RootInertial, PlanetFixed(Moon))` etc. | authors frames **with compile-time guarantees** | ✅ |

> **Two different `FrameId`s.** `astrotui-core::FrameId` is a **string** that
> survives the wire and the store (the durable identity). `astrodyn_frames::FrameId`
> is a **`usize` arena index**, rebuilt every render. `build_tree` maps one to the
> other. Don't conflate them.

## 3. Where frames live — the layered map

```mermaid
flowchart TB
  subgraph PROD["Producer — apps/, firewalled (Bevy/ANISE allowed)"]
    PT["Typed authoring<br/>FrameTransform(RootInertial, PlanetFixed(Moon))<br/>RefFrameStateTyped(P, C)"]
  end
  subgraph WIRE["astrotui-wire — DEFERRED (paper spec, PR #68)"]
    WS["Self-describing record<br/>frame: id (string) + kind (string) + rel_state"]
  end
  subgraph CORE["astrotui-core — no Bevy, no ANISE"]
    FR["FrameRecord (a frame NODE)<br/>id: FrameId (handle)<br/>kind: FrameKind (classification)<br/>parent, state"]
    OBJ["SceneObject.frame: FrameId<br/>Camera.frame: FrameId"]
    BT["render pass: build_tree"]
  end
  subgraph ADYN["astrodyn — pure crates"]
    AT["FrameTree (arena)<br/>FrameId = usize<br/>compute_relative_state(from, to)"]
  end

  PT -->|"serialize — TYPE ERASURE"| WS
  WS -->|"commit: classify kind string into FrameKind, keep id"| FR
  OBJ -. reference a node by its FrameId handle .-> FR
  FR -->|"build_tree: string FrameId into arena usize"| BT
  BT --> AT
  AT -->|"RefFrameState (pos, vel, rot) in camera coords"| BT
```

The key idea: **frame *types* never cross into core**. They are erased to a
**string id + a kind string** at the producer/wire boundary, re-hydrated in core
as a `FrameId` handle plus a `FrameKind` classification, and the actual geometry
is resolved at render time against a freshly-built untyped arena.

## 4. The interfaces — frame information crossing boundaries

```mermaid
sequenceDiagram
  participant P as Producer (typed)
  participant W as Wire (strings) — deferred
  participant S as SceneStore (FrameRecord nodes)
  participant R as Render pass
  participant A as astrodyn FrameTree (arena)

  P->>W: serialize state + tag frame id (string) and kind (string)
  Note over P,W: TYPE-ERASURE boundary — types become data
  W->>S: SceneWriter.commit() — classify kind into FrameKind, keep id
  R->>S: read latest snapshot (lock-free)
  R->>A: build_tree — map string FrameId into arena usize
  R->>A: compute_relative_state(camera.frame, object.frame)
  A-->>R: RefFrameState in camera coordinates
  Note over R: unresolved id is LOUD (PR 68), then project, LOD, rasterize
```

Each seam and what it does to frame information:

- **Producer → wire**: the *only* place frame **types** exist; serialization
  **erases** them to `(id, kind)` strings. A producer that mixes frames is caught
  *here*, by astrodyn's types, before bytes leave.
- **Wire → store (`commit`)**: the **classify** step — `kind` string → `FrameKind`
  (recognized → typed category; else `Other(declared_kind)`). The `id` is kept as
  the node handle. This is the boundary the **proof test** exercises.
- **Object/Camera → FrameRecord**: a *reference by id* — `SceneObject.frame` and
  `Camera.frame` name a node; they do **not** carry the classification.
- **Store → astrodyn (`build_tree`)**: maps the durable string `FrameId` onto an
  ephemeral arena `usize`, then resolves transforms by node.

## 5. How the typing currently works

### 5.1 astrodyn's two layers (the substrate)

astrodyn itself already faces the typed-vs-runtime tension and answers it with a
**typed facade over an untyped arena**, bridged by an explicit *unchecked*
conversion:

```mermaid
flowchart LR
  subgraph TYPED["Typed facade — compile-time, SEALED Frame set"]
    M["Frame markers (zero-sized)<br/>RootInertial, PlanetFixed(P), Topocentric(P), ..."]
    TS["RefFrameStateTyped(P, C)<br/>FrameTransform(From, To)"]
    CT["compute_relative_state_typed::(From, To)"]
  end
  subgraph UNTYPED["Untyped arena — runtime"]
    FN["FrameNode { name, kind: RefFrameKind, state }"]
    RS["RefFrameState"]
    CR["compute_relative_state(from_id, to_id)"]
  end

  TS -->|"to_untyped() — exact values"| RS
  RS -->|"from_untyped_unchecked() — CALLER ASSERTS, no check"| TS
  M -. phantom marker, never stored .-> FN
  CT -->|"delegates to"| CR
```

Two facts worth internalizing:

- The `Frame` trait is **sealed** — a *closed* set known to astrodyn at compile
  time. It cannot name a frame a producer invents at runtime.
- Storage is **always untyped**. `from_untyped_unchecked()` is a **caller
  assertion** ("these markers match this node") with *no compile- or run-time
  check* (only a quaternion unit-norm guard). The type guarantee is enforced
  *where frame math is authored*, then deliberately dropped for storage/transport.

### 5.2 Core today vs the PR #68 target

This is the part most relevant to *reconsidering* the design — what is actually
implemented differs from what PR #68 decided.

```mermaid
flowchart TB
  subgraph NOW["Core TODAY (P0 on main)"]
    N1["FrameRecord { id: FrameId(String), parent, state }<br/>— no kind field yet"]
    N2["build_tree: EVERY frame to RefFrameKind::Inertial,<br/>identity rotation (translational only)"]
    N3["compute_relative_state by string id — untyped ONLY"]
    N4["attitude: raw DQuat, carries no from/to frame"]
    N5["unresolved frame id: silent 'else continue' (culled)"]
  end
  subgraph TGT["PR 68 TARGET"]
    T1["FrameRecord gains kind: FrameKind<br/>(closed enum + Other(String) tail)"]
    T2["classify producer kind-string into FrameKind at ingest"]
    T3["typed compute_relative_state_typed at FIXED sites<br/>+ the rotating-frame proof test"]
    T4["rotating frames + real orientation (P2)"]
    T5["unresolved id is LOUD: warn + visible orphan marker"]
  end

  NOW -->|"issue 10: FrameKind migration"| T1
  NOW -->|"issue 10: classify-on-ingest"| T2
  NOW -->|"issue 11: proof test"| T3
  NOW -->|"P2"| T4
  NOW -->|"issue 8: loud frames"| T5
```

> **Today, core uses *only* astrodyn's untyped layer, with string `FrameId`
> everywhere and every frame flattened to `Inertial`/identity.** `FrameKind`, the
> typed bridge at fixed sites, loud unresolved frames, and real orientation are all
> **designed (PR 68) but not yet implemented**. So the "typing" in core today is,
> in practice, *none* — the safety lives entirely in producers (which don't exist
> yet either). That is exactly why PR #68 adds the `FrameKind` category layer and a
> pre-P2 proof test.

### 5.3 What the `FrameKind` layer does and doesn't buy (PR 68)

```mermaid
flowchart LR
  K["FrameKind on FrameRecord"] --> CAT["✅ CATEGORY safety<br/>PlanetFixed vs Topocentric vs BodyFrame<br/>(catches the oriented-frame mix-ups)"]
  K --> DIAG["✅ diagnostics + typed-bridge selection"]
  K --> NOTID["❌ NOT identity<br/>which planet stays a runtime PlanetId"]
  K --> NOTNODE["❌ NOT a node handle<br/>resolution still needs the FrameId"]
```

`FrameKind::PlanetFixed(PlanetId)` distinguishes a body-fixed frame from a
topocentric one **by category**; the specific planet stays a runtime id, because
astrodyn's `PlanetFixed<P>` is compile-time-generic and core can't know the planet
for an arbitrary producer. The fully-typed markers (`PlanetFixed<Moon>`) appear
**only at fixed compile-time sites** — a hardcoded camera preset, the proof test.

## 6. The frame-related types (data model)

```mermaid
classDiagram
  class FrameRecord {
    +FrameId id
    +Option~FrameId~ parent
    +FrameKind kind
    +BodyState state
  }
  class SceneObject {
    +ObjectId id
    +FrameId frame
    +ObjectKind kind
    +BodyState state
  }
  class Camera {
    +FrameId frame
    +CameraTarget target
    +LogZoom zoom
  }
  class BodyState {
    +DVec3 position
    +DVec3 velocity
    +DQuat attitude
  }
  class FrameKind {
    <<enum>>
    RootInertial
    PlanetInertial : PlanetId
    PlanetFixed : PlanetId
    Topocentric : SiteId
    BodyFrame : VehicleId
    Other : String
  }

  SceneObject --> FrameRecord : frame (by FrameId handle)
  Camera --> FrameRecord : frame (by FrameId handle)
  FrameRecord --> FrameKind : kind (classification)
  FrameRecord --> BodyState : state (rel. to parent)
  SceneObject --> BodyState : state (native frame)
  FrameRecord --> FrameRecord : parent
```

Note the load-bearing separation PR #68 settled (after a review caught it):
`FrameId` is the **handle** (identity → resolution + dangling-detection);
`FrameKind` is the node's **classification** (typing + diagnostics). Objects and
the camera hold the *handle*; the *classification* lives on the node.

## 7. The render resolve pass (frame-centric view)

```mermaid
flowchart LR
  SNAP["snapshot: FrameRecords + SceneObjects"] --> BKT["bucket objects by FrameId"]
  BKT --> RES{"frame id resolves<br/>in the FrameTree?"}
  RES -->|no| LOUD["LOUD: warn + orphan marker (PR 68)<br/>(today: silent cull)"]
  RES -->|yes| ONCE["resolve ONCE per occupied frame<br/>compute_relative_state(camera.frame, F)"]
  ONCE --> APP["apply transform to every object/vertex in F"]
  APP --> PRJ["project + log-depth + LOD + rasterize"]
```

The **resolve-once-per-frame** rule is the performance contract: a 1000-point path
in one frame costs one tree-walk, not a thousand. It also means *correctness is
structural* — a transform is applied only to objects whose `FrameId` matches the
frame it was resolved for.

## 8. Open questions (for evaluating the architecture)

These are the genuine tensions, framed neutrally — the reason this page exists.

1. **Orientation has no type net, and it's the riskiest case.** Core stores
   `attitude` as a raw `DQuat` with no from/to frame. Composing a rotation in the
   wrong frame is the classic hard-to-debug bug astrodyn's `FrameTransform<From,To>`
   exists to prevent — and core gives it up. PR #68 mitigates with a *test* (the
   pre-P2 proof), not a *type*. Is a test enough, or should attitude carry its
   frames (or use a typed transform at composition)?
2. **Category-not-identity ceiling.** `FrameKind` catches "PlanetFixed vs
   Topocentric" but not "Moon vs Mars". Is category typing the right stopping
   point, or is a richer `PlanetId`-aware bridge worth it?
3. **Per-render arena rebuild.** Core stores a frame *dict*; astrodyn wants an
   *arena*; `build_tree` pays an O(frames) translation every render. A
   storage/compute-model mismatch — acceptable tax, or a sign the models should
   converge?
4. **The classify boundary has no integrity check.** A producer that tags
   Earth-frame numbers as `"moon_fixed"` cannot be caught in core. Is "garbage in,
   garbage pixels" acceptable for a viz tool, or does the wire need a schema/check?
5. **Two `FrameId`s.** String handle vs arena index is a real cognitive load. Worth
   a newtype/clearer naming?
6. **Closed enum vs uniform dynamic.** PR #68 inverted the default to "typed where
   closed, dynamic only for the `Other` tail." Is the added enum + classify
   machinery worth it over the simpler uniform-string model — or, conversely, does
   it not go *far enough*?

## 9. Sources

- **PR #68** — `design: revise frame architecture (FrameKind enum, deferred wire, proof gate, loud frames)`; `docs/DESIGN.md` §3, §4.1–4.4, §10, §12.
- Code: `crates/astrotui-core/src/scene.rs` (`FrameId`, `FrameRecord`, `SceneObject`, `BodyState`), `crates/astrotui-core/src/render.rs` (`Camera`, `build_tree`, `compute_relative_state`).
- Substrate: `astrodyn_quantities::frame` (sealed `Frame`, markers, `FrameTransform`, `RefFrameStateTyped`), `astrodyn_frames` (`FrameTree`, `RefFrameKind`, `compute_relative_state`, `from_untyped_unchecked`).
