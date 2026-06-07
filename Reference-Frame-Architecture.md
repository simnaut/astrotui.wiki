# Reference-Frame Architecture

> **Scope.** This page maps every element in astrotui that carries a notion of a
> reference frame, the interfaces between them, and how the type system is used
> across those boundaries. It reflects the **current decided architecture**:
> `docs/DESIGN.md` after **PR #71**, which **adopts astrodyn
> [#659](https://github.com/simnaut/astrodyn/issues/659)** (the first-class runtime
> reference-frame layer — `FrameUid` + the `astrodyn_frame_doc` schema crate,
> PR-1…PR-5 merged). This **supersedes** the earlier home-grown plan (PR #68's
> `FrameKind` enum + `Other(String)` tail + a home-grown wire), which was never
> built. See **Implementation status** at the bottom for what is decided vs coded.

## 1. The thesis everything hangs on

A camera **is** a reference frame. Rendering an object reduces to one astrodyn
call — *evaluate the object's state relative to the camera's frame*:

```rust
let s = compute_relative_state(&tree, camera.frame, object.frame); // by resolved node
let pos_cam = s.trans.position.raw_si();   // metres, in camera coordinates
let att_cam = s.rot.t_parent_this();       // object body axes, in camera frame
```

Every element below exists to get an object and a camera onto **nodes of one
`FrameTree`**, identified by **`FrameUid`**, and to resolve transforms between them.

## 2. Cast of elements that carry a frame notion

| Layer | Element | Frame notion it holds | Typed? |
|---|---|---|---|
| **astrodyn** `_quantities::frame` | sealed `Frame` trait + markers `RootInertial`, `PlanetInertial(P)`, `PlanetFixed(P)`, `Topocentric(P)`, `Ecef`, `BodyFrame(V)`, `Lvlh(C)`, `Ned(C)` | the **closed compile-time vocabulary** of frame *types*, each with a `const DESCRIPTOR` | compile-time |
| **astrodyn** `_quantities::frame_descriptor` | **`FrameUid { namespace, class, role, tag }`**; `FrameClass`, `FrameRole` (+`Custom`), `Namespace`, `Tag` | the **runtime identity** of a frame (carries its classification) | runtime value |
| **astrodyn** `_quantities` | `FrameUid::of::<F>()` / `is::<F>()` / `external(...)` | the **typed ⇄ runtime bridge** | both |
| **astrodyn** `_frames` | `FrameTree` (arena), `FrameNode { uid, epoch, state }`, `resolve(&uid)`, `validate()` | the **runtime tree** keyed by `FrameUid`, with loud miss | runtime |
| **astrodyn** `_frame_doc` | `FrameDocument` / `FrameSeries`, `FrameRecord`, `EpochRow`, `CanonicalRotation`, `Origin`, `Conventions` | the **serializable wire form** (snapshot + replay) | serde, physics-free |
| **astrotui-core** `scene` | `FrameRecord { uid, parent, epoch, state }` | a **frame node** in the scene | `FrameUid` |
| **astrotui-core** `scene` | `SceneObject.frame: FrameUid` | which node an object **lives on** | `FrameUid` |
| **astrotui-core** `render` | `Camera.frame: FrameUid` | which node the **eye sits in** | `FrameUid` |
| **astrotui-core** `render` | build `FrameTree` + `compute_relative_state` | resolves a uid to a node, composes the transform | runtime |
| **astrotui-wire** | outer framing + object/scene records | the socket **keyframe handshake** and the **object** layer (frames-only upstream) | serde |
| **producer** *(apps/, firewalled)* | typed `FrameTransform(RootInertial, PlanetFixed(Moon))` etc. | authors frames **with compile-time guarantees**, then publishes `FrameUid`-stamped records | yes |

> **`RefFrameKind` is gone** (astrodyn #659 PR-5). The old 3-variant runtime label
> is replaced by the structured `FrameUid`. astrotui never had a `FrameKind` enum —
> that plan was dropped before implementation in favor of consuming `FrameUid`.

## 3. Where frames live — the layered map

```mermaid
flowchart TB
  subgraph PROD["Producer — apps/, firewalled (Bevy/ANISE allowed)"]
    PT["Typed authoring<br/>FrameTransform(RootInertial, PlanetFixed(Moon))<br/>stamps FrameUid::of::(F)"]
  end
  subgraph WIRE["astrodyn_frame_doc + astrotui-wire framing"]
    WS["keyframe: DocHeader + interned FrameUid table<br/>then per-epoch EpochRow / FrameRecord<br/>(parent by uid-table index)"]
  end
  subgraph CORE["astrotui-core — no Bevy, no ANISE, serde-free"]
    FR["FrameRecord { uid: FrameUid, parent, epoch, state }"]
    OBJ["SceneObject.frame: FrameUid<br/>Camera.frame: FrameUid"]
    BT["render: build FrameTree, resolve(&uid)"]
  end
  subgraph ADYN["astrodyn — pure crates"]
    AT["FrameTree (arena, keyed by FrameUid)<br/>compute_relative_state(from, to)"]
  end

  PT -->|"serialize record types"| WS
  WS -->|"ingest: deref uid table, keep FrameUid"| FR
  OBJ -. name a frame by its FrameUid .-> FR
  FR -->|"build_tree + register uids"| BT
  BT --> AT
  AT -->|"RefFrameState in camera coords"| BT
```

Frame **identity** (`FrameUid`) is stable across the wire and the store; the
arena's `usize` index is an ephemeral per-tree detail. The producer authors with
compile-time types and lowers them to `FrameUid` via `FrameUid::of::<F>()`; runtime
producer-only frames use `FrameUid::external` in a non-`LOCAL` namespace.

## 4. The live-feed handshake (interfaces across boundaries)

```mermaid
sequenceDiagram
  participant P as Producer (typed)
  participant W as astrodyn_frame_doc (records)
  participant S as SceneStore (FrameRecord)
  participant R as Render pass
  participant A as astrodyn FrameTree

  P->>W: keyframe = DocHeader (schema_version + Conventions) + uid table
  Note over P,W: validate schema_version + Conventions before any number
  P->>W: then per-epoch EpochRow (binary serde, bit-exact)
  W->>S: ingest records, resolve uid-table indices to FrameUid
  Note over S: per-record parent self-check vs folded topology
  R->>S: read latest snapshot
  R->>A: build_tree, register uids, resolve(&uid)
  R->>A: compute_relative_state(camera.frame, object.frame)
  A-->>R: RefFrameState in camera coordinates
  Note over R: unresolved uid OR stale parent is LOUD, then project + LOD + rasterize
```

Contract highlights (astrodyn-specified): pin the `astrodyn_frame_doc` version on
both ends and gate `schema_version` at the handshake; a topology change re-sends a
keyframe (v1 segment rule; v2 streaming `Reparent`/`AddFrame`/`RemoveFrame` events
are available on request, not needed for the static-topology P2 slice).

## 5. How the typing works

### 5.1 astrodyn's two layers, now bridged by `FrameUid`

```mermaid
flowchart LR
  subgraph TYPED["Typed facade — compile-time, SEALED Frame set"]
    M["Frame markers + const DESCRIPTOR<br/>RootInertial, PlanetFixed(P), Topocentric(P), ..."]
    TS["RefFrameStateTyped(P, C)<br/>FrameTransform(From, To)"]
  end
  subgraph ID["Runtime identity (the bridge) — astrodyn #659"]
    UID["FrameUid { namespace, class, role, tag }<br/>FrameUid::of::(F) / is::(F) / external(...)"]
  end
  subgraph UNTYPED["Untyped arena + wire — runtime"]
    FN["FrameTree node { uid, epoch, state }"]
    DOC["astrodyn_frame_doc records (serde)"]
  end

  M -->|"const DESCRIPTOR lowers to"| UID
  UID -->|"keys"| FN
  UID -->|"interned in"| DOC
  TS -->|"to_untyped()"| FN
  M -. is::(F) recovers or checks identity .-> UID
```

The sealed `Frame` set is still the compile-time authority, but **`FrameUid` is now
a first-class runtime carrier of identity** — every marker has a `const DESCRIPTOR`,
so `FrameUid::of::<F>()` lowers a type to its uid and `uid.is::<F>()` recovers it.
That is the lossless typed ⇄ runtime correspondence the old design lacked.

### 5.2 What `FrameUid` buys (the old gaps, closed)

```mermaid
flowchart LR
  K["FrameUid { namespace, class, role, tag }"] --> CAT["class x role -> category typing<br/>(PlanetFixed vs Topocentric vs BodyFrame)"]
  K --> IDN["tag -> IDENTITY too<br/>(Moon-fixed vs Mars-fixed) — ceiling gone"]
  K --> ESC["FrameRole::Custom + external(non-LOCAL ns)<br/>-> producer-only frames, no impl Frame"]
  K --> BR["of::(F) / is::(F) via DESCRIPTOR<br/>-> lossless typed bridge"]
```

astrotui-core holds `FrameUid` **without** the serde feature (the type lives in
`astrodyn_quantities`, which core already links; serde derives are gated and needed
only in the wire crate) — so core adopts the identity and stays serde-free, firewall
intact.

## 6. The frame-related types

```mermaid
classDiagram
  class FrameUid {
    +Namespace namespace
    +FrameClass class
    +FrameRole role
    +Tag tag
  }
  class FrameRecord {
    +FrameUid uid
    +Option~FrameUid~ parent
    +Option~Epoch~ epoch
    +BodyState state
  }
  class SceneObject {
    +ObjectId id
    +FrameUid frame
    +ObjectKind kind
  }
  class Camera {
    +FrameUid frame
    +LogZoom zoom
  }
  class DocFrameRecord {
    +u32 uid_index
    +Option~u32~ parent
    +Option~f64~ epoch
    +TransRecord trans
    +CanonicalRotation rotation
    +Origin origin
  }

  SceneObject --> FrameRecord : frame (by FrameUid)
  Camera --> FrameRecord : frame (by FrameUid)
  FrameRecord --> FrameUid : uid (identity + class)
  FrameRecord --> FrameRecord : parent
  DocFrameRecord ..> FrameRecord : ingest (deref uid table)
```

`FrameUid` is **both** the handle (identity → resolution + dangling-detection) **and**
the classification (`class`/`role`/`tag`) — so there is no separate `kind` field.
`astrodyn_frame_doc`'s wire `FrameRecord` references identity by `u32` index into an
interned uid table; core's `FrameRecord` holds the resolved `FrameUid`.

## 7. The render resolve pass (frame-centric)

```mermaid
flowchart LR
  SNAP["snapshot: FrameRecords + SceneObjects"] --> BKT["bucket objects by FrameUid"]
  BKT --> RES{"uid resolves AND parent matches<br/>folded topology?"}
  RES -->|no| LOUD["LOUD: warn + orphan marker<br/>(RFS-301/302 transplant guard)"]
  RES -->|yes| ONCE["resolve ONCE per occupied frame<br/>compute_relative_state(camera.frame, F)"]
  ONCE --> APP["apply transform to all objects/vertices in F"]
  APP --> PRJ["project + log-depth + LOD + rasterize"]
```

The **resolve-once-per-frame** rule is the performance contract (a 1000-point path
costs one tree-walk). Correctness is structural: a transform is applied only to
objects whose `FrameUid` resolves to the frame it was resolved for, and a stale
per-record `parent` is surfaced loudly, never reinterpreted.

## 8. Resolved by astrodyn #659 (was "open questions")

The tensions this page originally raised are now **closed** by the upstream layer:

| Earlier open question | Resolution |
|---|---|
| Orientation had no type net (raw `DQuat`) | `CanonicalRotation` (quat\|matrix, bit-exact) + per-record `epoch`/`Origin`; correctness is a `frame_doc` integration test gating P2 |
| Category-not-identity ceiling | `Tag` carries the parameter — `FrameUid` distinguishes Moon-fixed from Mars-fixed |
| No serialization / define-from-data | `astrodyn_frame_doc` snapshot + replay, bit-exact, validated, physics-free |
| Runtime-only frames unrepresentable | `FrameUid::external` + `FrameRole::Custom` in a non-`LOCAL` namespace |
| No runtime from/to identity | `FrameUid` on every node + per-record `parent` by uid |
| Silent unresolved frames | `FrameTree::resolve()` / `validate()` loud miss + the per-record parent self-check |
| Closed-enum vs uniform-dynamic | Settled: consume `FrameUid` (closed vocabulary + `Custom`/`external` tail), upstream |

**Residual, genuinely astrotui-side (not astrodyn's job):**
- the **object/scene layer** (objects with `kind`/`shape`/`trail`/`path`, referencing frames by `FrameUid`) — `astrodyn_frame_doc` is frames-only;
- the **socket framing** (the keyframe handshake + binary per-epoch transport) — transport, not schema;
- **surfacing** loud misses in the render UI.

## 9. Implementation status

This page describes the **decided** architecture (DESIGN.md after PR #71). The
**code on `main` is still P0** and predates the adoption: it uses a bare string
frame id and an all-`Inertial` translational `FrameTree`. The `FrameUid` adoption,
`astrodyn_frame_doc` consumption, per-record parent loud-check, `Producer` seam, and
the rotating-frame integration test are **queued** (astrotui issues, the Pre-P2
hardening phase), not yet implemented.

## 10. Sources

- **DESIGN.md** §2, §3, §4.1–4.4, §10, §12 (after astrotui PR #71).
- **astrodyn #659** (PR-1…PR-5): `astrodyn_quantities::frame` / `frame_descriptor` (`FrameUid`, `Frame::DESCRIPTOR`), `astrodyn_frames` (`FrameTree` keyed by `FrameUid`, `resolve`/`validate`), `astrodyn_frame_doc` (`FrameDocument`/`FrameSeries`, `CanonicalRotation`, `Origin`, `Conventions`), and the maintainer's live-feed handshake guidance on the issue thread.
