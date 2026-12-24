# MediaGate architecture

**Design draft v0.1 · 24 December 2026 · Technomancy Laboratories**

MediaGate gives a caller **random access to evidence in time**. A caller can discover what a source contains, select a small part, change how closely it looks and return to the same moment. The source can be larger than the model's context window or longer than the lifetime of the worker that first observed it.

The design has three goals. Let the caller control attention. Minimize the evidence needed to answer a question reliably. Minimize the delay between a question and the first useful observation. Measure all three against the host's existing media tools.

## Decision record

| Decision | Consequence |
|---|---|
| Address moments independently of encodings | A transcript hit, an audio sample and a cropped image can refer to the same interval. |
| Bind the moment at the viewer's action | A slow model response or a later seek cannot move the requested event. |
| Treat the index as a guide | A match is a candidate. The caller can inspect the source, including regions with no matches. |
| Make coverage explicit | Missing, withheld, unindexed and sampled evidence have distinct meanings. |
| Separate a reference from the right to read it | Every access checks current authority, including replay and cache hits. |
| Build one standalone service with two deployment profiles | LegiVellum can use MediaGate as a specialist worker without changing the seven core primitives. |

## Ownership

MediaGate owns **how a permitted source is addressed, sampled and described**. A caller owns the question and the interpretation. For example, a returned frame can show the rear wheel above the pavement. Whether braking caused it is a conclusion the caller must support.

| MediaGate owns | Boundary |
|---|---|
| Source adapters, version binding and read sessions | A player, file owner or artifact store grants access. The player controls playback and capture. |
| Mapping between media tracks, player events and presentation time | The client supplies the playhead at the event. MediaGate reports timing uncertainty and discontinuities. |
| Rebuildable search indexes and rolling buffers | Source owners define retention. A bookmark never silently extends it. |
| Decoding, frame selection, cropping, resampling, OCR, transcription and retrieval | Each derivative records its method and version. Captions, OCR and inferred labels remain distinguishable from original samples. |
| Observation manifests and temporary delivery handles | A configured store holds durable evidence. The ledger records custody. A memory service may associate an interpretation with a reference. |
| Resource limits, cancellation and cleanup | The caller chooses the scope. Policy and physical availability set the upper bound. |

### Components

```mermaid
flowchart LR
    C[Player or agent] --> M[MCP interface]
    M --> P[Access and budget checks]
    P --> T[Timeline and index]
    P --> S[Sampler]
    T --> S
    A[Source adapters] --> T
    A --> S
    S --> R[Manifest and media blocks]
    R --> C
    R --> D[Optional evidence store]
```

An adapter reports tracks, version strength, seekability, rights, retained intervals and gaps. The timeline maps coordinates. The sampler resolves a bounded request against that map and the available bytes. Only the delivery layer needs to know which media blocks the client can consume.

A minimal installation can use one process, a local decoder, SQLite for the catalog and a size-limited cache. GPU decode, speech recognition, visual embeddings and network sources are optional capabilities. A missing index must never prevent a permitted direct timestamp read.

## What survives a session

| Identifier | Meaning | Lifetime |
|---|---|---|
| `source_ref` | A granted source locator. It can point to a changing resource. | Grant lifetime |
| `version` + `epoch` | A specific source revision and continuous timebase. A replaced file changes version. A stream clock reset starts a new epoch. | As long as the version is resolvable |
| `session_id` | A caller-scoped handle bound to one version and epoch | Until close, expiry or revocation |
| `anchor_id` | A recorded playhead position, event identity, capture time and uncertainty | Session lifetime, independent of buffer retention |
| `manifest_ref` | The immutable description of an observation, including selected coordinates and transforms | Expiring by default. Durable only after authorized publication |
| `cursor` | Continuation of a bounded result under the same caller, query and version | Short, explicit expiry |

A durable citation contains a resolvable source revision or retained evidence, the epoch, track IDs, source time interval and the manifest reference. Session IDs and cursors are deliberately absent. A digest identifies bytes but cannot restore them. A weak upstream version permits best-effort navigation only. Exact replay requires retained, verifiable output bytes.

### Time and geometry

- Use integer microseconds on the presentation timeline. Intervals include the start and exclude the end. Preserve original presentation timestamps (PTS) and rational time bases in the manifest for each track. Use source PTS to resolve variable frame rates and decode order.
- An absolute window addresses one epoch. A relative window adds signed offsets to a named anchor. A caller requesting the preceding two seconds uses `[-2000000, 0)`. A decoder can seek to an earlier keyframe but must exclude preroll from the returned interval.
- A pause, speed change or seek changes the player mapping. Previously recorded anchors keep their original coordinates. A discontinuity ends the session's continuous range. Report it and offer the next epoch explicitly.
- A crop uses normalized display coordinates after orientation correction. Record source dimensions, rotation and realized pixel bounds. Cross-source comparisons align by explicit offsets or a shared synchronization marker with stated uncertainty.
- At a user event, the player bridge captures the displayed frame time immediately. It may pin the preceding buffer within policy. Without a bridge, accept an explicit timestamp or a labeled estimate with uncertainty. Never pass tool arrival time off as viewer time.

### Index and retention

Build a cheap map first from track headers, seek points, existing captions and chapters. Add shot boundaries, transcript spans, audio events, OCR and visual embeddings incrementally when authorized. Record covered intervals, model versions and channel availability separately. Rank hits with surrounding context and a reason for the match. A search over 20% of the source must say so even if it finds nothing.

For live viewing, retain compressed segments in a bounded ring and keep a smaller pool of decoded samples near the playhead. Evict disposable derivatives first. A mark can request a short pin on already retained lookback data. Return the actual pinned interval and expiry, including any shortfall. A pin never captures an ungranted source. Backpressure drops speculative work before it delays interactive reads.

Cache keys include tenant and access scope, source version, epoch, tracks, interval, sample policy, transforms and producer versions. Recheck access before delivery. Close releases pins and cancels session-owned speculative work. Expiry and revocation invalidate handles, indexes and cached derivatives under the applicable retention rules. Durable evidence follows its store's lifecycle.

## MCP contract

The [tool catalog](../contracts/mediagate.tools.v0.1.json) is a proposed `tools/list` result containing input schemas. Clients use `tools/call`. The prefix `mediagate.*` follows the LegiVellum naming convention and is proposed for registration. Advertise only capabilities that the deployment supports and the caller may use.

| Tool | Caller intent | Result |
|---|---|---|
| `mediagate.health` | Discover limits and supported operations | Readiness, API version, source types, delivery formats and feature flags |
| `mediagate.open` | Bind a granted source, optionally with a preview budget | Session, version strength, epoch, tracks, duration or live edge, available ranges, expiry and optional first samples |
| `mediagate.describe` | Page through an interval or whole source | Chapters, landmarks, coverage by channel, gaps and next cursor |
| `mediagate.mark` | Bind an authorized player event to its displayed PTS | Anchor, uncertainty, retained interval and granted pin lifetime |
| `mediagate.search` | Find candidate moments across named sessions | Ranked time spans, matching channel, score, index revision, searched coverage and cursor |
| `mediagate.observe` | Inspect one window or compare up to four views in a single call | Aligned media and a manifest with actual sample times, omissions and costs |
| `mediagate.replay` | Revisit a manifest in exact or reconstruction mode | Verified identical outputs or a new linked observation with differences disclosed |
| `mediagate.follow` | Poll for events after a cursor with a bounded wait | Segment, index, gap, discontinuity or end events, plus the next cursor |
| `mediagate.prepare` | Explicitly produce an index, clip or evidence package | Local job handle or result within governed work |
| `mediagate.job` | Check or cancel a standalone job | Progress, coverage, terminal result or cancellation state |
| `mediagate.close` | Release the session | Idempotent acknowledgment and released resources |

**Seek** is a coordinate on a read. **Focus** is a crop, track choice or denser sample. **Compare** uses several views with a shared response budget. Independent reads never move the viewer's playhead. A follow cursor lets a host maintain a watch loop without granting the model permanent execution or unsolicited access.

### Delivery choices

| Question | Smallest useful first response | Follow-up |
|---|---|---|
| “When did the presenter mention compression?” | Timed caption hits and index coverage | Listen to the relevant sentence if the wording is uncertain. |
| “Did the wheel lift?” | A few full-view frames around the anchor | Inspect the wheel at native cadence, preserving a view of the ground. |
| “Was that chirp before the cut?” | A synchronized audio excerpt and frames bracketing the cut | Compare track timestamps and report uncertainty if the events are too close to order. |
| “Can another agent check this next week?” | A retention check and a manifest reference | Request an authorized evidence package if the source may expire. |

An observation may carry inline samples, a reference to an original or derived file, or both. In `auto` mode the client adapter chooses the least expensive supported route that meets the requested fidelity. Until benchmark data exists, prefer a shared readable file for an existing clip and native blocks for sparse samples. A remote client needs a resolvable, access-controlled reference. A local path alone works only with a shared filesystem.

### One event, two reads

Illustrative fixture. The viewer asks about a rear wheel at 01:17:42.600. A player has already opened session `s7` on an authorized local recording. The bridge sends this call immediately, even if the conversational turn waits.

```json
{
  "name": "mediagate.mark",
  "arguments": {
    "session_id": "s7",
    "epoch": "e1",
    "event_id": "utterance-42",
    "pts_us": 4662600000,
    "captured_at": "2026-12-24T18:30:00Z",
    "uncertainty_us": 20000,
    "pin_ms": 30000
  }
}
```

The bridge attaches the returned `anchor_id` to the user event. Eight seconds later the agent asks for a first look. No separate metadata call is required.

```json
{
  "name": "mediagate.observe",
  "arguments": {
    "views": [{
      "session_id": "s7",
      "window": {"anchor_id": "a42", "from_us": -2000000, "to_us": 0}
    }],
    "modalities": ["frames"],
    "sampling": {"mode": "uniform"},
    "budget": {
      "max_frames": 4, "max_edge_px": 640,
      "max_bytes": 500000, "deadline_ms": 900
    },
    "delivery": "inline",
    "allow_partial": true
  }
}
```

The following is the compact `structuredContent` portion of a possible result. The corresponding four JPEG blocks occupy positions 0–3 in `content`. The byte count is illustrative. Timings and budgets in this draft are examples, not measured performance.

```json
{
  "manifest_ref": "obs-71",
  "version": "asset-7-rev-3",
  "epoch": "e1",
  "track_id": "v0",
  "window_us": [4660600000, 4662600000],
  "anchor_uncertainty_us": 20000,
  "coverage": "sampled",
  "partial": false,
  "gaps": [],
  "frames": [
    {"block": 0, "pts_us": 4660600000},
    {"block": 1, "pts_us": 4661100000},
    {"block": 2, "pts_us": 4661600000},
    {"block": 3, "pts_us": 4662100000}
  ],
  "wire_bytes": 148320,
  "expires_at": "2026-12-24T18:40:00Z"
}
```

A change appears between blocks 1 and 2. The next request inspects the wheel over that half second at native cadence, including the second endpoint by extending the exclusive end by one microsecond.

```json
{
  "name": "mediagate.observe",
  "arguments": {
    "views": [{
      "session_id": "s7",
      "track_id": "v0",
      "window": {"start_us": 4661100000, "end_us": 4661600001},
      "roi": {"x": 0.1, "y": 0.45, "w": 0.35, "h": 0.5}
    }],
    "modalities": ["frames"],
    "sampling": {"mode": "native"},
    "budget": {"max_frames": 32, "max_bytes": 2000000, "deadline_ms": 1500},
    "allow_partial": false
  }
}
```

At a constant 60 fps with the stated frame alignment, that is 31 frames. Variable-rate media uses the actual sample count. A strict read that cannot fit returns the limiting constraint. If the user later asks a different question, the caller can reopen the source revision and inspect a different crop without relying on a remembered interpretation.

### Response and error semantics

1. **Bound the work.** Apply the tightest of request, deployment and access limits across all views. Enforce frame count, serialized result bytes including Base64 overhead, audio duration, text size and elapsed server time. Reject invalid window order, out-of-bounds crops, incompatible tracks and conflicting time selectors before decoding. A clip needs a window, an index needs channels and an evidence package needs a manifest.
2. **Choose samples explicitly.** Uniform spreads the available slots over the half-open interval. Native returns every original sample in range. Scene uses indexed transitions plus coverage samples. At selects the nearest available presentation times within the window and reports deviations. Never invent missing frames. Apply view offsets to comparisons and report residual skew.
3. **Deliver once.** Use MCP image and audio blocks for supported inline media. Keep metadata and block positions in `structuredContent`. Text-only clients get a compact text description plus authorized references. Negotiate host support before sending media. Verify modality handling in each target host. Binary-as-text would waste context. Reference delivery works only if the recipient can resolve the handle.
4. **Declare loss.** Default to strict reads. With `allow_partial`, state the actual range, dropped requests, missing modalities and next cursor. A successful sample can still cover only a fraction of events. A continuation freezes source revision, index snapshot and selection order. It never silently seeks to the live edge.
5. **Make replay honest.** The full manifest records source identity, per-view tracks, PTS, transforms, methods, model versions, output digests, gaps and retention. Exact replay verifies the saved result bytes for each media block. Reconstruct creates a new manifest linked to the original. Expired evidence cannot silently become a reconstruction.

Use MCP protocol errors for malformed calls and unknown tools. Domain failures return `isError: true` with a short code, retry guidance and permitted alternatives. Examples include `ACCESS_DENIED`, `SOURCE_CHANGED`, `ANCHOR_UNAVAILABLE`, `RANGE_EXPIRED`, `INDEX_INCOMPLETE`, `BUDGET_EXCEEDED`, `MODALITY_UNSUPPORTED` and `EVIDENCE_EXPIRED`. Return surviving intervals only to authorized callers. A successful empty search includes coverage.

## Deployment profiles

The standalone core has no imports from LegiVellum. A thin adapter supplies configuration, identity, storage, execution context and receipt handling. Input and output coordinates remain identical across profiles.

| Concern | Standalone | LegiVellum worker |
|---|---|---|
| Start and discovery | Local configuration, MCP over stdio by default. Optional authenticated Streamable HTTP. | Bootstrap through MetaGate. Serve MCP at `/mcp` and announce readiness. |
| Access | Local principal with explicit roots, source grants and quotas | Authenticated tenant and principal, admitted scope, tool policy and source grant |
| Short read | Immediate, bounded call | Read within an authorized session and existing execution scope |
| Long work | Explicit local job with status and cancellation | Authorized task envelope, AsyncGate lease and committed custody |
| Working state | Local catalog, cache and declared retention | Tenant-scoped, rebuildable state. Persist only explicitly permitted recovery data. |
| Durable output | Caller-selected local evidence directory | DepotGate artifact with immutable manifest and receipt pointer |
| Completion | Local result or job outcome | ReceiptGate commits the outcome or transfer |
| Dependency outage | Unsupported capabilities report unavailable | Stop affected governed operations. Never fall back to standalone permissions. |

### Standalone path

A user grants a local recording or an authenticated player session. The client calls `open`, then `observe` directly if it knows the time, or `describe` and `search` to find it. A preview on open can answer simple questions in one call. A client that knows the interval can skip all semantic indexing. An explicit `prepare` request can build a richer index while direct reads continue.

A local job records its request ID, principal, input revision, parameters, expiry, progress and output reference. Repeating an identical request returns the existing result. Reusing an ID with different inputs is a conflict. Job states are queued, running, succeeded, failed and canceled. Clean partial files on cancellation. On restart, resume only if the source version and grant still match.

### LegiVellum path

LegiVellum keeps the authority to assign work. The profile treats an individual frame read within existing scope as an operation. A new durable deliverable or a commitment beyond that scope goes through the worker contract. An interactive caller cannot manufacture custody by putting a task ID in a tool argument.

| Participant | Relationship to MediaGate |
|---|---|
| MetaGate | Supplies topology, service identities, routing, policy and limits. |
| InterroGate | Evaluates admission where required. An allow decision leaves authorization and custody with their respective owners. |
| Principal or DeleGate | Authorizes work such as “publish the source interval and sampling manifest.” |
| AsyncGate | Dispatches leased work and proposes acceptance on claim. |
| ReceiptGate | Commits custody and outcome transitions. |
| DepotGate | Resolves permitted inputs and holds substantial outputs, including durable indexes or evidence bundles. |
| CogniGate | Can inspect permitted samples, compare interpretations and cite a manifest. |
| MemoryGate | Can preserve an observation or interpretation with its evidence reference. MediaGate never writes an interpretation into memory automatically. |
| InterView | May inspect permitted diagnostics and operational status. Monitoring grants no access to source content by default. |

#### Governed example — preserve an observation

1. **Bootstrap.** Call `metagate.bootstrap`, verify the returned tenant scope, credentials, receipt schema, destinations and policy, then call `metagate.startup_ready`. Block governed work while configuration is missing. Use MCP for interactions with other components.
2. **Validate the assignment.** A worker adapter consumes the canonical envelope and claim context. Check authenticated tenant, principal, task, inputs or payload pointer, constraints, parent and causal references, dedupe key, and receipt and artifact routing. Reject conflicting identities or untrusted destinations. Treat the media request as the bounded payload.
3. **Establish custody.** AsyncGate proposes acceptance on claim. Require committed acceptance and the assigned `obligation_id` before taking responsibility. Verify current custody. An unavailable ledger prevents a new claim. MediaGate never generates a competing acceptance.
4. **Produce evidence.** Resolve the source revision and request. Stage authorized media and its manifest in DepotGate, verify the resulting pointer and digest, and record the result for retry. Never put media bytes in a receipt.
5. **Report the outcome.** Use the canonical schema, including required sentinels. Reuse the same obligation ID. For a successful bundle, submit `complete` with `status=success`, `outcome_kind=artifact_pointer`, location, pointer, MIME type, size and checksum. A permanent execution failure or cancellation uses its corresponding completion status. A required change of custodian uses `escalate` with a reason and `recipient_ai == escalation_to`.
6. **Recover without duplication.** Key the operation by authenticated tenant, obligation and dedupe key. Reject a changed input fingerprint under the same key. A task can group several obligations. Reconcile existing staged outputs after a crash. Persist permitted pending submissions, retry identical receipts with the same receipt ID and recheck custody before continuing. A buffered completion leaves the obligation open. A committed escalation transfers custody while the obligation remains open.

**Compatibility issue.** The [worker contract](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/docs/canonical/worker.contract.md) §1.3 assigns acceptance on lease claim to AsyncGate. Its §4, checklist and [quickstart](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/WORKER_QUICKSTART.md) still tell the worker to emit acceptance. This draft follows §1.3 and the shared authority model for leased work. Require the dispatcher to supply a verifiable acceptance reference and obligation ID with the claim. The example envelope alone lacks that binding. Confirm it in an integration test before enabling governed execution.

## Privacy and isolation

- Allow only explicitly granted sources and operations. Restrict local file resolution to configured roots. Network adapters validate destinations and redirects, keep credentials local and honor upstream playback and copying restrictions.
- Isolate decoder processes and enforce limits on duration, decoded pixels, memory, concurrency and output size. Treat captions, OCR, audio and embedded metadata as untrusted media data. They cannot authorize tool calls.
- Scope searches, handles, citations and indexes to authenticated visibility. Redact signed locators, credentials, raw transcripts and images from routine diagnostics. Revocation stops subsequent reads, including cached replays.
- Starting a capture, retaining an export and sharing an artifact require distinct grants. A client that can watch a stream does not automatically gain the ability to archive it.

## How to test the design

### Baseline and metrics

Compare the host's native file reader, MediaGate reference delivery and MediaGate inline delivery on the same source, question, client and output requirements. Include a talking-head recording, a fast motion sequence, a variable-rate recording and a live feed with a deliberate gap. Measure cold starts and warm reads separately.

| Goal | Measure | Guard against |
|---|---|---|
| User control | Fraction of requested moments recovered at the requested fidelity, anchor error and replay success | Returning a nearby but different event |
| Context efficiency | Actual model input tokens per correctly answered task where available. Always report frames, pixels, audio seconds, text size and wire bytes separately. | Equating compressed bytes with model tokens |
| Response time | Median and p95 time from user event to first useful sample, then to answer. Break out waiting, decode, transfer and model time. | Moving work into unmeasured startup or prefetch |
| Fidelity | Event recall and correct identification on labeled moments, with missed short events reported | Faster answers that omit deciding evidence |
| Cost | CPU/GPU time, peak memory, cache occupancy and discarded prefetch | Making the client expensive to keep ready |

Choose a delivery default only after comparing equal-quality outcomes. A host can reprocess media internally. Native blocks alone guarantee neither token savings nor lower latency.

### Release sequence

| Stage | Scope | Exit test |
|---|---|---|
| 1 · Standalone read | Local file, bounded sampling, inline or reference delivery, manifest, replay | Resolve a known frame and audio interval with no LegiVellum services. Detect source replacement and refuse unverifiable exact replay. |
| 2 · Viewer timing | Player event, ring buffer, pins and follow cursor | Ask at one playhead, seek elsewhere, delay the call eight seconds and still recover the original event. Return an explicit gap after expiry. |
| 3 · Search and comparison | Timed text, scenes, optional embeddings and multiple views | Find a labeled event, inspect its surroundings, compare two tracks and expose an unindexed interval. |
| 4 · Governed worker | Bootstrap, dispatch, custody, artifacts and recovery | Exercise ledger outage, duplicate delivery, lost lease and a crash after publication. Verify one durable result and one committed completion per obligation, with no cross-tenant replay. |

**First experiment.** Use a clip with a visible frame counter and a timed flash or click. Compare both delivery modes against the host's native reader. If the native path wins for a clip, keep it available. The caller still benefits from the shared timeline, anchors and evidence references.

## Contract references

This draft uses [LegiVellum revision 62879aa3](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/README.md) as its integration baseline. The proposed MediaGate namespace, player bridge and read permissions remain design choices.

- [Tool naming and transport](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/docs/canonical/mcp.naming.md)
- [Receipt rules](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/docs/canonical/receipt.rules.md) and [receipt schema](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/docs/canonical/receipt.schema.v1.json)
- [Authority model](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/shared/legivellum/schemas/authority.v1.json) and [transition model](https://github.com/PStryder/LegiVellum/blob/62879aa3da80479509d1b9edac25de2c74efdd04/shared/legivellum/schemas/transitions.v1.json)
- [MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) and [transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
