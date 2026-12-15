# Independent results and evidence

This document defines outcomes and evidence, not layout, interaction, visual
style or widget types. Record A and B separately as passed, failed, not tested,
blocked or not applicable, with the exact evidence scope and failure layer.
Missing evidence is not a pass; a transport ACK is not visible proof. The host's
own probe records (`.ehai/effect-ui/evidence.json`, frames under `probes/`) show
which bindings it changed and restored before publication; they are inputs for
review, not a verdict that the frames show the claimed meaning.

The UI author reads these standards and delivers `ui.html`,
`visual-provenance.json` and the inspected offline self-check images/report from
the generation reference, or an explicit "self-check not run" reason when it
cannot run. Browser absence or self-check failure does not block page publication;
missing screenshots are not a pass and must never be invented.
That check uses a native still and simulated operations;
the host independently verifies A/B. The host/executor collects spawn and read traces, writes
operation/failure drivers and captures recordings; independent reviewers evaluate
the results. These are not additional UI-author deliverables.

## A · Editing is real and effective

### Content and native write authority

Against the current native scene/catalog and real consumers, check whether dims
cover editable arrays, sequences, slots, resource groups and their relationships,
not only a few numeric fields. Follow [resource coverage](resource-coverage.md):
each content structure has a dimension or an evidenced exclusion; the member
index checks omissions without requiring a reason per underlying file. Static
coverage does not establish runtime-generated structures or correct semantics.
Do not invent capabilities when the project has no safely editable structure.

Independently check each unit's member scope, consumer identity, consumption
relationship and inclusion/exclusion reason. Consumer references must identify
the actual native source location, bounded quote/range and file hash; a matching
quote or complete index alone does not prove that the cited consumer supports the
reason. Preserve uncertainties and distinguish no safe writer, unverified
behavior and host/input limitations. Apply the GUIDE.md parameter scope without
excluding separately editable visible resources merely because they share a consumer.

Only CloudEH and native PTC identities/bindings are write authority. Do not use
SDK paths as project bindings, a second authoring model, direct native-file edits
or another renderer. Source experiments are not delivery-page operation evidence.
Check runtime prerequisites, inputs and restart behavior before using a causal
chain. Expired or missing tracking/media/audio input is a host-input blocker;
repeated or invalid later frames are not effective-play evidence.

### Page operations and transactions

For every verified dimension, preserve a page-operated, same-lifecycle
authored → alternate → authored restore → replay chain. Check the predicted
user-visible semantic consequence, actual fields and conversions, unchanged
unrelated content, restoration and the effect's real replay behavior. Do not
invent an effect action solely to complete a test.

The independent executor operates visible entrances. Host/execution scripts save
all dimensions' before/after values, requests, receipts, native session and frame
identities, recording positions and errors, then list missing stages, lifecycle
breaks and other changed dimensions. Do not let the author or executor select
only favorable windows. Automatic completeness still needs semantic review.

Every verified dimension and action must actually submit through its page
entrance. Local UI-only changes, direct backend calls and no-ops do not count.
Check merged `eh.actions` host transactions as well as effect-declared actions;
reset and its equivalent reset action need not appear twice. Resource transients
and unsupported imports remain explicit limitations rather than pretend demos.

Held set must not change the committed model, save or undo stack. One commit,
including multiple fields/components, is one user edit/undo step; stale in-flight
preview cannot overwrite it. Read native history before and after commit, undo
and reset. One receipt does not prove cross-component atomicity: retain preflight,
partial execution, protected undo and post-operation readback evidence for the
installed engine. A partial or unknown outcome must be reported as such.

On rejection, the host owns restoring the temporary preview to the last committed
state; the page must not invent a repair write. Report failure promptly and keep
it visible while background state refresh completes. Check actual restored values
and the corresponding rendered target, not only unchanged committedValues. The
rejection probe records original, visibly altered transient and visibly restored
states in an uncut operation recording. If there was no visible transient change,
the target was offscreen, or only rollback events/values exist, visible rollback
is not tested. Separate a synthetic transport refusal from a native execution
failure and do not let one stand in for the other.

### Media identity and origin

Use package-external, unmistakably different media and identify it in actual
native rendering; uploaded video also needs real playback. Filename, registration,
increasing frame sequence or a similar existing asset is not consumption proof.
If external input is unsupported, retain that limitation rather than substituting
a bundled asset and claiming upload success.

After restore, verify the actual original reference or bytes and state whether
they belong to the effect author, the session's initial input or another declared
source. Page copy, metadata and conclusions must agree; local input is not a
built-in original. For in-place image replacement, additionally verify unchanged
resource UUID/references, visible replacement, one-step undo, authored-byte reset
and persisted save/reopen state. The author's `ui_image_probe` frames show visible
consumption and undo for that dimension; they do not replace the page-operated
chain, and contract support alone is not proof.

### Preview continuity and evidence boundaries

Re-supplied input after reload follows a real reload-completion signal; record
that signal and input timing. A command ACK, fixed frame count or longer wait is
not completion proof. Completion alone does not show the new resource appeared.
Replace a displayed frame only after decoding its replacement. Use operation
recordings or continuous display evidence to check black/white/empty frames,
placeholders and freezes; a successful screenshot is insufficient. Preserve
latency and, when locating it, distinguish copy, registration, engine reload,
input consumption and the first correct rendered frame. Do not remove dimensions,
substitute illustrations or cut waiting out to hide a host gap.

Capture starts automatically with acceptance: compressed preview recording,
frame identities/times, every set/commit/undo/reset/act with values and associated
frames, reload signals and input timing. Bounded native-frame buffers retain the
operation windows; report missing windows, encoder lag and interruptions. Keep
the recording/evidence identity tied to the exact project, skill, dims and HTML.

Check aspect ratio, actual native dimensions and pointer-to-image correspondence.
CSS scaling is not native rerendering. Use `eh:preview`/actual frame metadata for
first-frame and dimension evidence, not the initial zero values. Do not assert
unsupported resize negotiation; record a generation/reload or gameplay reset as
a lifecycle boundary and never splice a causal chain across it.

Split long acceptance into stages with ample startup, operation, restoration and
cleanup headroom against real process/disk limits. A dimension's causal chain
still stays in one lifecycle. Interrupted chains are incomplete, not automatically
effect failures. Keep tool, host, missing-input, dims and effect-behavior causes
separate.

## B · The UI comes from this content

### Real feedback at the delivery sizes

At the actual wide viewport, 720×900 and 420×800, exercise every editing entrance
and its states. Throughout editing and submission, the complete real `eh.preview`
must stay visible, legible and uncropped, on the left of the editing (above it on
a narrow card), in a side no wider than the picture. Verify after the user scrolls to or opens each entrance and during
the operation, not just at initial mount. A source thumbnail, drawing or real
preview only available in a separate mode cannot replace immediate real feedback.
Preserve viewport sizes, operation recordings and preview/occlusion evidence. A
static first screenshot cannot prove this item.

Verify that editing content, object, stage and range match what is shown. If a
stage cannot be sought or held, the page must be honest. Where feedback appears
later, known real timing or action consequences must let users judge when it will
appear; unknowns remain limitations. Copy must be readable and describe user
meaning rather than implementation or acceptance status.

Exercise valid error states too. Failure must be readable in the current viewport
without covering any of the real picture or the fixed native toolbar; keep the
rendered result visible while error text appears or state refresh is pending.
Check the generated page and the host separately. A malformed error fixture does
not prove behavior for a legal refusal. Attribute host errors to the host, retain
the page-state evidence and do not silently grant an end-to-end pass.

### Coverage of what the effect has

From the understanding, not from the dims, list what a creator would want to change
in this effect, then compare the author's `.ehai/effect-ui/review.json`. Each thing
has a verified dimension on the page, or a candidate or blocked dimension or a review
entry whose reason holds. A page that verifies only the easiest numbers of a
richer effect fails coverage, and so does something a creator would change that stays
fixed in the effect when it could be exposed. Check that each control works on the
thing itself and that the preview shows the result of each change. A choice presented
as a whole look changes the effect's parts together and the page's own look with it.

### Capability discoverability and generation independence

The delivered page exposes only verified usable capabilities; candidate/blocked
entries remain in dims, not disabled candidate controls. Distinguish these from
verified transactions temporarily unavailable in the current state. An executor
other than the author writes operation/failure drivers from the delivered page,
without reading HTML, comments, author notes or entrance hints. An unfindable
verified entrance fails capability discoverability rather than being marked not
tested. An author's later hint cannot turn that first result into a pass.

In validation experiments, a fresh author receives only the skill, this project's
understanding, dims and materials, with no old UI/screenshots/reports/styles in
its directory. Before review preserve the first HTML, input and task hashes,
actual spawn record, author identity and tool-read traces. Author self-report is
not provenance. Keep encrypted fields opaque; do not infer their text or export
private reasoning. Record visibility limits of the trace honestly.

### Independent identification

Mask the real preview and remove titles, effect names and other direct-answer
hints. A fresh reviewer without generation history receives only that screenshot
and five candidate names; save its choice and visible reasons. Do not supply the
understanding, old pages or answer. A correct guess exempts neither wireframe,
interchange nor visual-provenance checks, and never proves A.

### Wireframe and interchange

Record which actual content relationships entered interaction. Remove images,
color and copy; check whether structure and interaction still express this
effect rather than depending on decorative labels or pictures.

Compare both directions against new and previously evaluated pages: replace only
content objects and matching labels while retaining structure, operation relations
and interaction flow. If the page can directly edit the other effect, it fails;
otherwise name the concrete content relationships preventing interchange. Only
independent reviewers see the comparison set. A repeated generic family must not
be excused merely because its pages have different effect pictures or labels.

An object's own shape and parts can be content evidence. Similar centering,
columns, left/right placement or an abstract skeleton alone is not failure and
must not force arbitrary variation. Page files and CSS cannot be shared; a common
skill/bridge is not a common UI. With only one page, diversity is not applicable,
not passed. Check the delivered page's whole interaction, including relevant
below-fold evidence, without using an initial screenshot to invent absent controls.

### Visual language provenance

Require `visual-provenance.json`. Check actual colors, typography, texture and
atmosphere against current project sources: paths/hashes must identify the
materials/content and explain the relationship to visible choices. A declaration
or material path alone does not establish that relationship; record unsupported
choices honestly.

Compare pages side by side without effect pictures but retaining each page's own
visual language, including the earlier evaluation set. Unrelated effects visibly
using one default style without their own content evidence fail; list concrete
commonalities and evidence. This differs from removing color/copy for wireframes:
different interactions do not exempt visual provenance. Give no suggested colors,
fonts, textures, layouts or example page.

## First results, rework and version boundaries

Record each item's conclusion, scope and layer: understanding, dims, host/input,
page editing, content generation or evidence capture. Bind the project snapshot,
skill and dependencies, dims, HTML and reviewed images by identity/hash. Not
tested, blocked and not applicable remain separate from failure and pass. A source
experiment, short regression or older result does not establish a whole new pass.

Preserve failed first products. Ordinary rework gives the original author only
failure facts and updated current data, without presentation advice. A revised
skill experiment uses fresh authors and seals their new first products before
independent review; it is rework of the experiment, never a replacement of the
original first result. Fix the version/inputs and do not insert outside semantic
hints while measuring first results.

Freeze the shared bridge, host and actual dependencies as well as the skill. If
runtime code changes mid-batch, preserve the original host failure and rerun every
affected scope under the new version, named explicitly; keep results separate.
Integrity checks prove identities and completeness, not semantic success. Do not
add waits, fake content or another renderer to hide a host gap.
