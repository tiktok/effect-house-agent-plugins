---
name: effect-ui
description: Understand the current native Effect House project, derive verified semantic editing dimensions for what a creator would change, and freely author a project-specific ui.html for the real preview card. Use when the user wants an effect's own editor (asked once after its first build), asks for a custom effect UI or a new thing to tune, or changes an effect that already has a page.
---
# Effect-specific UI

If signed out, call `auth_login` and show its QR code. Only if that fails use the exact product CLI remedy: `~/.ehai/runtime/current/bin/ehai login --no-wait --json` (Windows: `~/.ehai/runtime/current/bin/ehai.cmd login --no-wait --json`), then repeat with `--wait` after the user scans.

This action adapts the frozen tteh-effect-play v3.2 reasoning to a native PTC
project. The project, read and edited through PTC, is authoritative. Do not
translate SDK-file write points into project bindings. Do not use PreviewCLI,
another renderer, or direct edits to native project files.

Stop at the layer requested: understanding; playing; dimensions; or UI.
Understanding precedes a final dimension. A field list or successful RPC does
not prove the effect was understood.

## Understand and verify

Read the current project identity, instantiated scene, the owners of behavior,
their real inputs, and the resources those owners consume. Follow the chain:
entry condition → input/time → behavior owner → state → rendering → feedback.
Explain what a user sees, does, and gets; do not invent a game result for a look.
Use current authored values rather than constructor defaults or sibling objects.

Before running an experiment, state its expected visible consequence and the
observation that would disprove it. Use CloudEH's real preview and actual inputs.
Missing tracking, media, audio, social, or AI input is a host limitation, not proof
of a broken effect. Observe the core loop, its result/repetition and restart.
On a mismatch, locate the first broken causal edge; do not add waits to hide it.

Before deriving dimensions, call `effect_controls` with `action: "ui_fields"`: it lists
every field the project already lets a creator change (each component's writable
fields with the engine's ranges and options, each script's declared fields, each
material's properties). Choose from it what this effect's creator would change and
name it the way they think of it; the list is not verified, so each chosen field
still needs its probe. Each component set carries its binding's parts (`object`,
`component`, `objectPath`, `selector`) and each material its `resource` and
`resourcePath`: a binding copies them and takes the field's name as `property`.

When deriving dimensions, read [resource coverage](references/resource-coverage.md).
Use its semantic grouping and consumer checks on the native project catalog,
scene and script owners. Source locations are native asset/script locations;
PTC object/component/resource identities are write authority. A converted SDK
export is not a native project and is not an authority adapter.

A dimension names a meaningful feel/content relationship and aggregates its real
causes. Never pad with unrelated opacity/enabled fields. Keep candidate/blocked
capabilities and honest reasons. Each executable dimension needs visible causal
proof in one lifecycle: authored → alternate → authored restore → replay. Retain
exact identity, values, receipts, frames and limitations; ACKs alone are not proof.
The host records that proof itself: for every dimension you mark verified, run
`effect_controls {action:"ui_field_probe", probe:{dimension, value}}` with the
dimension's entry and a visibly different value. For component fields it shows the
value twice: held, as a dragged control shows it (frames `alternate`), then saved
and undone as its own step, as a released control shows it (frames `saved`). A
dimension with resource fields has only the saved stage (frames `alternate`). It
keeps frames before, during and after, and reads the fields back. Some properties
reach the preview only when saved: when `saved` shows the change and `alternate` does not, the dimension is verified, and
its control changes the effect when the user lets go or picks, not while dragging;
say so where the control is. `transientProblem` says why a value could not be held.
`ui_publish` refuses a verified dimension without a restored probe of the same
bindings. The probe shows only that the host changed and restored those fields;
whether the frames show the meaning you claim is your judgment from them. A
dimension that acts only in some effect state (a game that must be started, a
round, an event) is probed in that state: `probe.prepare` restarts the effect,
taps the preview (`taps: [{x, y}]`, normalized) and settles before the first frame
and again after each saved write,
and `probe.series: {count, intervalMs}` keeps several frames per stage so pace and
motion are visible. Frames from a state where the dimension cannot act are not
evidence. The page must then tell users that condition and give the way to reach
it: a declared restart action or a direct instruction in this effect's terms.

## Choose what to tune

A page is worth opening when it reaches what a creator would want to change to make
this effect theirs. Work that out from your understanding of the effect, not from
the fields you happen to find: what makes it this effect, what a creator would vary
and how they would think of it.

A page can only bind what the effect exposes, so expose it first. Anything a creator
would change that is fixed in the effect (a constant in a script, something drawn in
code, data buried in the logic) becomes a script property or a resource whose default
is its current value, so the effect behaves exactly as before. Content the creator
edits on the page (a list of words, a menu) becomes a script property of its own
type, such as `string[]`, or a JSON asset whose `json` property the page binds
whole where `inspect` on the asset lists one; either way the script reads it
whenever it uses it, not once at start. Then derive and probe
dimensions over it. What cannot be verified stays a candidate or blocked dimension
with the reason, and you name it in your reply. A few numbers that happened to verify
are not a page.

A control takes the form of what it changes: the creator works on the thing itself
(on the picture where it is shown, with `eh.where` placing it there), not on a
number or a preset standing in for it, and sees what a choice is before
picking it: in the effect itself (`eh.look` gives a picture of the real preview at a
value), not as a swatch or a label standing in for it. Name it in the effect's own
words; show the current value and what the ends of a range mean in the effect
rather than its units. A change that moves many
parts together is one choice: one `array` dimension whose `bounds.values` are the
sets, each binding taking its part through `conversion.valuePath`. When that choice
changes how the effect looks, the page takes on that look too.

A change is finished when the preview shows its result: after a commit, nothing the
effect does on its own may hide what was just changed. A value that could break the
effect is checked before it is committed, and the page says why it was refused.

Before you publish, review as the effect's creator. Watch the effect again and look
at what it shows and does, not at the page's controls, and write down everything you
would want to change to make it yours. Expose and add each one you can, then look
again, because the page you have now suggests what is still missing. A reason says
what stands in the way; not having got to it is not a reason.

## Publish data and a freely authored page

Read the generated [publication contract](contract.json) for exact data fields.
`dims` holds only meanings, types, authored values, bounds, verification states
and native object/component/property/resource bindings with explicit conversions.
The grouping and number of dimensions come from this project, not a preset.
Prioritize content and appearance whose changes users can directly see in the preview. A visual effect asset's constant particle parameters (lifetime, spawn rate, spawn volume) are its `port:<node>:<port>` resource properties, which `inspect` on the asset lists with what each one is; bind them like any resource field. Bind the field that decides what the user sees: a parameter a script overrides while the effect runs changes nothing on screen, and the probe shows it.
An image dimension may replace an existing image in place, retaining its GUID;
use the contract's image-content binding and authored byte digest. Obtain its
native evidence with `effect_controls {action:"ui_image_probe", probe:{resource, file}}`:
the host replaces that image with your package-external, visibly different picture
in the same format, keeps preview frames before, during and after, then undoes its
own step and reads the original digest back. Inspect the frames yourself; the
dimension is verified only when the probe picture visibly appears where this image
is consumed and is gone after the undo. An unrestored probe stops the work and is
reported. The contract or unit tests alone do not make a dimension verified.

For UI generation, read [generation](references/generating-effect-ui.md) and
[evaluation](references/evaluating-effect-ui.md). Given current understanding and
dims, do not read other effects' pages, screenshots, reports or styles. The host
Agent writes the page; no plugin sub-Agent API is required. Fresh isolated author
contexts and task/read traces are validation-experiment discipline.

Before delivery, run the author self-check described in the generation reference
with only this project's own dims, page and current native still. Return its
screenshots and report to the author for inspection and correction. This check
uses simulated operations; the host still collects independent A/B evidence.
If no usable browser is installed or the check cannot run, publish the page
normally and explicitly report "self-check not run" with the reason. Do not
invent screenshots or a pass; an unavailable self-check must not block delivery.

Publish using `effect_controls {action:"ui_publish", ui:{dims, html, selfCheck, review}}`
with the current project target. `review` is that list: `{want, dimension}` for
something a verified dimension of this page changes, or `{want, reason}` for what is
not on it. Publication refuses without it and keeps it as `.ehai/effect-ui/review.json`. `selfCheck` is `{report: <absolute path of the
report.json effect-ui-check wrote for this exact html>}` or `{notRun: <the concrete
reason>}`; publication refuses without it, with a report of another page, or with a report whose captures break the
card layout (no `eh.preview`, preview covered, cut off, not left of or above the editing, or with empty bars beside the picture).
With `notRun` the page must still place `eh.preview`. `ui_get` reads it, `ui_clear` removes only this publication.
The daemon validates against live PTC and stores `.ehai/effect-ui/dims.json` and
`ui.html`. A valid page replaces Controls-mode presentation; absent/invalid pages
fall back to the existing drawer. The established controls.json v2 is unchanged.

The UI is a single self-contained HTML document; no external network, other
pages, shared CSS or templates. The iframe is sandboxed and has only `window.eh`.
The page is the whole card above the host's toolbar, designed as one piece for
this effect. Its real preview (`eh.preview`) is on the left and its editing on the
right, on every effect, so users always find them in the same place; on a narrow
card the preview is on top and the editing below it. The preview's side is only as
wide as the picture at that height (its height times `eh.previewInfo` width over
height), with no empty bars beside the picture; all the remaining width belongs to
the editing. Everything else (structure,
interactions, visual language, how the two sides look together) is the page's own
choice for this exact effect. The page is the creator's tool, not a page about the
effect: no slogan, brand line, headline or introduction; its first screen is this
effect's editing itself. There is no type-to-widget rule or layout example in
this action. Only claim completion when A and B are separately proved. In the
actual wide, 720×900 and 420×800 delivery viewports, the real preview must remain
fully visible while editing and in error states. Read the generation and
evaluation references for the required interaction evidence; a static initial
screenshot is insufficient.
