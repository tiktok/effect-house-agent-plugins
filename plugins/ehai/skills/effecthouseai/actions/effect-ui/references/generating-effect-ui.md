# Generate for this exact effect

Read the action GUIDE.md, this document and [evaluating-effect-ui.md](evaluating-effect-ui.md)
before writing UI. With understanding and dims supplied, do not read the upstream
deriving guide or completed pages, screenshots, reports or styles from another
effect. Start a new single-file document. Data states what can change, not how it
looks; no appearance metadata belongs in dims.

The real preview sits on the left of the editing (above it on a narrow card).
All other page structure, interaction and visual language are decided by this
effect's content. No type-to-widget rule, layout example or prescribed
visual style follows from a dimension's type. The host Agent writes the page;
validation experiments use fresh author contexts as described below.

## Current host contract

Read [contract.json](../contract.json) for exact publication fields. The complete
ui.html must fit within 1 MiB (1,048,576 UTF-8 bytes), including embedded assets.
Measure the final file's byte size before publication. The host's fixed native
toolbar already provides camera/media input, playback/pause/reload, sound,
safe-area, capture, recording and recorded clips; the page does not duplicate
those capabilities or implement a second toolbar through the bridge.

The sandbox provides these interfaces before page code runs:

- `eh.dims`: read-only descriptions plus current `value`; only verified entries
  execute. Candidate/blocked entries remain in data, not disabled candidate
  controls on the delivered page. This differs from an already verified action
  that is temporarily unavailable in the current history or runtime state.
  Resource references in initial/current/authored values, `bounds.values` and
  later state updates use persistent UUIDs. Any references in set/commit inputs
  and results use those same UUIDs; native session aliases remain host-private.
  Submit the supplied UUID values even if the host changes aliases or reopens
  the project. Do not infer or manufacture native handles.
- `eh.set(id,value)`: latest transient preview; no save or undo step. Resolution
  means queued, not that a matching native frame has already painted. Old
  in-flight previews must not overwrite the final committed value.
- `eh.commit(id,value)`: one user-actor edit batch/undo step for the dimension's
  declared fields, including multiple components. The host owns cancellation and
  restoration of rejected transient edits, not the page. A rejection is reported
  promptly; background state refresh does not delay the failure. Do not display
  success on rejection. An uncertain durable outcome or partial write must be
  checked before retrying and cannot be described as a clean rollback.
- `eh.reset(id)`: one batch restoring that dimension's authored binding values.
- `eh.look(id, value, {edge})`: a JPEG Blob of the real preview with that
  dimension at `value` (longest side `edge` pixels, default 320, at most 640),
  for showing a choice as what it does before it is picked. The host holds the
  value, keeps one frame and puts the project's values back: no model write, no
  undo step, and the page's preview stays on its last frame meanwhile. Each look
  takes a moment of engine time and runs one after another; keep the pictures
  rather than asking again. It needs a dimension of component fields whose held
  value shows in the preview (its probe's `alternate` frames show the change); a
  value that shows only when saved looks unchanged. It is refused while a
  control is held or an edit is landing.
- `eh.where(id)`: where the dimension's 2D objects (those with a
  ScreenTransform that its component bindings touch) sit in the preview picture,
  laid out from the project's values: `[{object, quad, pivot, rotationDeg,
  perUnit: {x, y}}]`, in the picture's own [0,1] space (y down; quad corners
  top-left, top-right, bottom-right, bottom-left). `perUnit.x` and `perUnit.y`
  are each an `{x, y}` frame-space vector: the pivot's move for +1 of the
  object's `anchoredPosition.x`, and for +1 of `.y`. A rotated or scaled parent
  mixes the axes, so they are not numbers to divide by: they are the columns of
  a 2×2 matrix, and a drag's frame-space change becomes an anchoredPosition
  change through its inverse. Place handles over `eh.preview` with them, scaled
  to the picture's displayed rect, and ask again after a commit. An object a script or a tracker moves while the effect runs is
  where it is laid out, not where it is drawn; 3D objects are not placed.
- `eh.actions` and `eh.act(id)`: declared verified restart plus actual host undo,
  redo and per-dimension reset transactions. Pass the action's `id` string, not
  its description object. Host transactions are automatic and marked with
  `origin: "host"`, `category: "editor"` and `transaction`; they do not depend on
  each effect re-declaring them. Availability follows real history. A reset action
  and `eh.reset` are the same transaction, not two required page entrances.
- `eh.preview`: the host's live HTMLElement, copied from decoded CloudEH PRVW
  frames. Pointer input on it goes to real `preview_interact`. It sits on the
  left of the editing, in a side only as wide as the picture, with no empty bars
  beside it. `eh.previewInfo.width/height` report
  actual pixels; CSS changes display size, not native render resolution.
  The host dispatches `eh:preview` after painting the first frame and whenever
  native dimensions change, with detail `{width,height}` and updated
  `eh.previewInfo`. Subscribe when displaying or reacting to native dimensions;
  initial values are zero until a real frame arrives. Do not claim resolution
  negotiation fields or behavior absent from this native contract.
- `eh.locale`: host locale; user-facing copy follows it while authored names,
  lyrics and other effect content keep their meaning. Declare an honest fallback
  for an unsupported locale. Author language does not select the user's language.

Operations return Promises and dispatch `eh:error` with
`operation/requestId/message` on failure; a host-side alert also remains visible.
The host's private `eh:state` updates the public data; pages observe `eh:change`
for changed dims or action availability. Read current values after updates rather
than treating the first snapshot as permanent. When `eh.commit` or `eh.reset`
resolves, `eh.dims` already holds that dimension's committed value and `eh.actions`
the new undo/redo availability; `eh:change` announces it only when no other page
operation is pending. The native state read follows as a later `eh:change` and
wins if it differs.

Resource transients are not supported by this PTC version.

### Host parts

The sandbox also defines eight elements the host writes. Each carries the
mechanics pages kept getting wrong and leaves layout and look to the page; use
one where it fits and write your own controls where none does. They render in
an open shadow root: style the element itself (size, position, display) and
restyle the inside with the `::part()` names and custom properties listed.
Text they write themselves (a value without a label, Off/On, a grip's "Move",
Undo, Reset) follows `eh.locale`, and a dimension's name appears in it only
when the name is written in the locale's script; prefer your own labels. The
author check's control sweep does not operate controls inside them.

- `<eh-choice dim="ID" look>` picks one value. Options are its
  `<option value='JSON'>Label</option>` children (a value that is not JSON is
  text; a string dimension keeps the text), else the dimension's
  `bounds.values`. With `look`, each option shows `eh.look(dim, value)` above
  its label: one look at a time across all parts, only while no edit is held or
  landing and only for parts on screen; a picture is kept for the other
  dimensions' current values and asked again ~800 ms after one of them changes;
  a failed look leaves the label alone. A click made while a commit lands is
  kept (the latest wins); the selected option is the one equal to the
  dimension's value. Arrow keys, Home and End move and pick
  (`role=radiogroup`/`radio`). Parts: `option`, `selected`, `thumb`, `label`.
  Properties: `--eh-accent`, `--eh-radius`, `--eh-gap`, `--eh-pad`,
  `--eh-line`, `--eh-surface`, `--eh-thumb-width` (72px),
  `--eh-thumb-aspect` (the preview's).
- `<eh-handle dim="ID" x="KEY" y="KEY" x-per-px="N" y-per-px="N" step="N">`
  is a knob placed in the page's own drawing. The element is a zero-size anchor
  (`position:absolute` unless styled otherwise) with the knob centred on it: set
  its `left`/`top` to where the value is drawn, from `eh.dims`, `eh:change` and
  `eh-input`. `x` and `y` name the part of the value each pointer axis drives:
  empty for a number dimension, a key such as `x`, a dotted path, or an array
  index such as `0`; with neither attribute a number follows the horizontal
  axis and a vector's `x`/`y` follow both. `x-per-px` and `y-per-px` are value
  units per CSS pixel, sign included (default (max−min)/200 with both bounds,
  else 1). Values are snapped to `step` and clamped to `bounds.min`/`max`.
  While dragging, the knob follows the pointer, `eh.set` goes at most once a
  frame and bubbling `eh-input` events carry `{value}` for the page to redraw;
  release commits once; Escape or pointercancel sets the start value back and
  commits nothing. Arrow keys nudge by `step` (Shift: ten times) and commit.
  Part: `knob` (with `dragging` while held). Properties: `--eh-accent`,
  `--eh-knob-size`, `--eh-ring`. An optional `label` names it for assistive
  technology.
- `<eh-place dim="ID">` moves a dimension's 2D objects by dragging them on the
  live preview. It moves itself into `eh.preview` (style it there), lies over
  the picture's displayed rect and puts a grip on each pivot `eh.where`
  reports, asking again after each commit and after values change. A drag
  becomes an anchoredPosition change through the inverse of the perUnit matrix;
  the dimension's value is that anchoredPosition, or `x`/`y` attributes name
  the keys holding its `.x` and `.y` as for `<eh-handle>` (a binding's
  `valuePath` is followed; a `scale`/`offset` conversion is not). `step`,
  clamping, `eh-input`, release, Escape and pointercancel work as for
  `<eh-handle>`; arrow keys move a focused grip one picture pixel (Shift: ten).
  A grip whose perUnit cannot be inverted is disabled. Parts: `grip` (with
  `dragging`, `disabled`), `outline` (the object's quad, shown while dragging
  or focused). Properties: `--eh-accent`, `--eh-grip-size`, `--eh-ring`.
- `<eh-color dim="ID" slot="N" alpha no-picker>` edits a colour (`{r,g,b,a}`,
  0–1). Swatches are its `<option value='{"r":1,"g":0.4,"b":0}'>Label</option>`
  or `<option value="#ff6600">` children (an option without `a` keeps the
  colour's opacity), else `bounds.values`. A dimension that declares
  `bounds.values` takes only those, so it gets no free picker; otherwise a
  native colour picker follows (not with `no-picker`), and `alpha` adds an
  opacity slider. A swatch commits once, and a pick made while one lands is
  kept (the latest wins). Moving the picker or slider holds the value with
  `eh.set` at most once a frame (only for a dimension of component fields; any
  other shows the change when committed) and commits once when the picker
  closes or the part loses focus; bubbling `eh-input` events carry `{value}`.
  For a value that is a list of colours, `slot="N"` edits entry N, else chips
  choose the entry the picker and swatches edit (choosing is not an edit); a
  swatch that is itself a list replaces the whole value. `slot` is also HTML's
  slotting attribute: such an element must not be a direct child of another
  custom element such as `<eh-tabs>` (inside its `<section>` is fine). Parts:
  `swatches`, `swatch` (with `selected`), `paint`, `label`, `entries`,
  `entry` (with `selected`), `picker`, `input`, `alpha`, `range`. Properties:
  `--eh-accent`, `--eh-swatch-size` (24px), `--eh-radius`, `--eh-gap`,
  `--eh-line`, `--eh-surface`, `--eh-alpha-width`.
- `<eh-media dim="ID" element="N">Label</eh-media>` replaces a picture, video
  or sound with the creator's own file, on a dimension with `upload` (or an
  image dimension with one field). Its button, labelled by your text, opens a
  file picker for that media only (`.png .jpg .jpeg .webp`, `.mp4`, `.mp3`); a
  file of another kind, an empty one or one over `bounds.maxBytes` is refused
  there: the part says why and dispatches `eh:error`. The file reaches the host
  only as `eh.commit(id, file, {element})`; `element` names the entry of a list
  dimension and is required there. A file chosen while one lands is kept (the
  latest wins). "Restore original" is `eh.reset(id)`; for an entry of a
  list it restores that entry alone. The page cannot see the picture the effect holds, so
  after a file lands the part shows that file small while the dimension still
  holds it. Parts: `replace`, `restore`, `preview`, `picture`, `note` (with
  `error`). Properties: `--eh-thumb-width` (56px), `--eh-thumb-aspect` (1),
  `--eh-error`, `--eh-accent`, `--eh-radius`, `--eh-pad`, `--eh-line`.
- `<eh-chrome status>` is undo and redo, enabled by `eh.actions` availability
  (read again whenever an edit lands); a press made while one lands runs after
  it if that step still exists. Put your own button content in a child with
  `slot="undo"` or `slot="redo"`. With `status`, a line shows the last
  `eh:error` until the next edit lands, and a short Saved/Undone/Redone note.
  Parts: `undo`, `redo`, `status` (with `error` or `note`).
- `<eh-reset dim="ID">Label</eh-reset>` resets one dimension with `eh.reset`;
  a press while one lands runs again after it. Without your text it reads
  "Reset <name>" when the name is in the locale's script, else just the
  locale's "Reset". Part: `button`.
- `<eh-tabs>` over `<section data-tab="Label">` children shows one section at
  a time (tab roles, arrow keys, Home and End); `eh-tab` events carry
  `{index, label}`. Opening a tab is a view change, never `eh.set` or
  `eh.commit`; closed sections stay hidden whatever the page's CSS, and the
  open tab survives the page rebuilding the element (kept under its `id`, else
  its labels) while the page is open. The author check's sweep reaches only the
  open section's controls. Parts: `tablist`, `tab` (with `selected`).
  Properties: `--eh-accent`, `--eh-gap`, `--eh-pad`.

```html
<style>
  eh-choice { --eh-accent: #e8b04b; --eh-thumb-width: 88px }
  eh-choice::part(label) { font-size: 12px }
  .track { position: relative; width: 240px; height: 32px }
</style>
<eh-choice dim="palette" look>
  <option value='"dawn"'>Dawn</option><option value='"neon"'>Neon</option>
</eh-choice>
<div class="track"><eh-handle dim="speed" step="0.05"></eh-handle></div>
<eh-place dim="sticker-position"></eh-place>
<eh-chrome status></eh-chrome>
<eh-tabs id="panels">
  <section data-tab="Colour">
    <eh-color dim="flame-color" alpha><option value="#ff6a00">Ember</option></eh-color>
    <eh-reset dim="flame-color"></eh-reset>
  </section>
  <section data-tab="Photo"><eh-media dim="poster">Use my photo</eh-media></section>
</eh-tabs>
<script>
  // The track's 240 px span the dimension's range: per-pixel scale and drawing agree.
  const knob = document.querySelector('eh-handle'), speed = () => eh.dims.find(d => d.id === 'speed');
  const {min, max} = speed().bounds;
  knob.setAttribute('x-per-px', String((max - min) / 240));
  const put = v => { knob.style.left = `${(v - min) / (max - min) * 240}px`; knob.style.top = '50%'; };
  put(speed().value);
  knob.addEventListener('eh-input', e => put(e.detail.value));
  addEventListener('eh:change', () => put(speed().value));
</script>
```

A picture, video or sound the effect uses can be the creator's own file. Give it
a dimension with `upload: {media}` and the same `valueType` (`image`, `video` or
`audio`); its authored value is the resource the effect holds now, and its
bindings are every field that should take the creator's file instead — every
place the effect uses that picture, sound or clip, not only the first one found.
Each bound field holds a resource of that kind: a component's or a material's
texture, an audio component's clip, a video texture's video. `eh.commit(id, File)`
on such a dimension has the host import the file and point every bound field at
it, as one undo step; reset points them back at the authored resource. A group of
pictures the creator replaces one by one (a menu, a card set) is either one upload
dimension per picture, each with its own reset, or one `array` upload dimension
over a script's list of resources, where `eh.commit(id, File, {element})` replaces
that one entry and leaves the others. A running script does not see resources
written into its list until the effect restarts; such a page offers the restart. Upload is available only on
dimensions that declare it; a resource reference alone does not grant it.
Prove an upload dimension with `ui_field_probe` and a resource of the same kind
you imported for the probe; a sound has no frames, so its proof is the probe's
readback, and the page says the change is heard, not seen.

An image dimension with one direct field binding and no `upload` may also pass a
File to commit; the host uses the existing user-actor image import/attach
transaction. A verified `image-content` binding replaces an existing image's bytes
while retaining its GUID; it needs an engine with the `replace_image_content`
command and its own `ui_image_probe` evidence (GUIDE.md), and `eh.dims[i].image`
reports native format and digest only when the host supplies them.

UI never receives native file paths. Honor the declared bounds and input byte
limit; only use media capabilities actually declared and verified for this
dimension. State material origins honestly; local inputs are not effect-authored
assets.

The page cannot call arbitrary RPC/HTTP, access credentials, modify native project
files or simulate a replacement effect. All real writes, input forwarding, frames
and undo belong to the host's existing PTC paths. Embed this effect's needed page
assets; do not rely on network access, other pages or shared templates/stylesheets.

## Required results and evidence

Before delivering the page, attempt the offline author self-check:

```text
ehai effect-ui-check --dims <this-project-dims.json> --html <own-ui.html> --preview <this-project-current-native-PRVW.png> --output <new-self-check-directory>
```

Use the actual dimensions manifest and a current native PRVW still from this
same project. The command loads only the author's own page in installed
Chromium/Chrome, with the product sandbox/host geometry and a simulated
`window.eh`; it never downloads a browser. Optional `--browser` selects an
existing executable, `--locale` selects the host locale, and `--state` supplies a
current public `{values,images?}` snapshot when image metadata is needed.
`--preview-origin saved-native-baseline` identifies a saved baseline instead of
a current still; neither origin establishes simultaneous live rendering. Do not
invent resource UUIDs or digests. Return the 1360×900, 720×900 and 420×800 initial
and bridge-rejection images plus `report.json` to the author, inspect them and
correct observed failures before delivery. Do not inspect other generated pages
or comparison materials. The report identifies the input hashes, native still,
simulated operations and unexercised scope; it is not native A evidence or an
independent B review. The host still performs independent A/B acceptance.

The check measures the layout in every capture and fails, naming each problem,
when the page does not show `eh.preview`, something covers it, it is cut off, it
is not left of the editing (left of or above it on a narrow card), or its box is
not the picture's shape; fix the page and run the check again.
It then operates every visible control once with real input and prints `controls`:
`acted` sent a request the host accepted, `refused` lists each control with the
host's reason, `silent` sent nothing, and `reverted` was saved by the host but
then showed its old value again. At 720×900 and 420×800 it only presses each
control, and `covered` names one a press cannot reach there, even after scrolling,
with what it lands on instead. Fix every refused, reverted and covered control, and every
silent one that should change the effect; a silent control is right only when it
changes the page's own view, such as a tab. `1360x900-after-controls.png` shows
the page as the operations left it.
Pass that `report.json` as `ui.selfCheck.report` when publishing; the host
compares its HTML digest with the page it stores and re-reads the layout, so
re-run the check after any change to the page. If no usable local browser is installed, or the check cannot
run, continue with normal page publication with `ui.selfCheck.notRun` stating the
concrete reason. Report "self-check not run" and that reason;
preserve any actual partial output or error report as partial evidence. Never
fabricate screenshots, describe an incomplete run as passed, or withhold the page
because the self-check is unavailable. Independent A/B acceptance is unchanged.

The UI author delivers `ui.html`, `visual-provenance.json` and the inspected
self-check evidence, or the explicit not-run reason when unavailable. Native execution
drivers, recordings, spawn/read-trace collection and independent evaluation belong
to the host, executor and reviewer. Reading their result standards does not assign
those tasks to the UI author.

At the actual wide delivery size, 720×900 and 420×800, users must be able to read
the copy, find the editing entrances and see the complete real `eh.preview`
throughout editing. Check the state after scrolling to and operating every
verified dimension, not only the initial page. The effect's visible result must
remain legible and uncropped while the user is making and submitting a change.
A source image, drawing or preview available only after leaving the editor cannot
replace real feedback. Error states, including valid rejected submissions, must
keep the real picture and the fixed host toolbar visible; page copy, alerts and
other generated content must not cover them. These are outcomes, not placement
or interaction prescriptions.

Check that the edited object, content and stage correspond to the current frame.
If the effect cannot seek or hold a stage, state that limitation rather than
pretending the preview follows an editing selection. A control whose effect shows
only while the effect is in some state (playing, after an event, on the next
round) states that condition where the control is and offers the way there; a user
adjusting it on a title or end screen otherwise sees nothing change. When changes appear later,
known timing or real action consequences must let users judge when to see them;
record what is unknown. Implementation details and acceptance labels do not
substitute for user-facing explanations.

Supply `visual-provenance.json` as evidence, recording this page's actual visual
choices, current project material/content paths and hashes, and how each source
informed the visible choice. Untraceable choices remain explicit. This evidence
does not prescribe colors, typography, texture, atmosphere or grouping.

In validation experiments use a fresh author with only the skill, this project's
understanding, dims and materials. Its directory must contain no prior pages,
screenshots or UI reports. Preserve the exact task file and hash before spawn,
raw spawn record, actual tool-read trace, author identity, input hashes and output
HTML hash. Keep encrypted fields opaque and do not export private reasoning.
Other pages go only to independent reviewers. Preserve first products before
review; later rework cannot replace a first result. Ordinary rework returns only
failure facts and current data to the same author without presentation advice.

Independent evaluation reports A (real effective editing) separately from B
(content-specific UI), following [evaluating-effect-ui.md](evaluating-effect-ui.md).
The executor writing page-operation drivers is not the UI author and receives no
source comments, author entrance hints or author driver. A five-choice guess is
not enough: real feedback, usable capability coverage, wireframe relations,
interchange and visual provenance all require their own evidence.
