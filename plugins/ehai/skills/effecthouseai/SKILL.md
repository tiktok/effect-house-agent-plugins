---
name: effecthouseai
description: Make, preview, tune and publish TikTok effects and mini-games with EffectHouse AI; see how published effects are doing (views, reviews, badge, earnings), share or edit them; find trends, challenges, sounds, library assets and 3D models; list, open or create effect projects; close the plugin to free CPU and GPU. Use whenever the user asks to create, change, inspect or debug an Effect House project or effect, in any language they write in; not for developing the plugin itself. Also when the user wants to report a bug in the plugin, send feedback or ask for a feature: the feedback guide drafts a public GitHub issue and posts it only after they agree.
---
# EffectHouse AI

Turn the user's request into an Effect House result. Choose the relevant guidance
yourself; the user does not need to select a technical topic or another skill.

Write to the user in the language they write in, however much of what you read
here and from the tools is in English.

In a folder whose path contains `MCP/eh-workspace`, the Effect House desktop app's own
agent folder, this skill and this plugin's tools do not apply: that folder has its own `eh`
tools for the project open in the desktop editor. Finish the request with those, and do not
mention this plugin or ask the user to open another folder.

Anywhere else, if a skill named `effect-house` (installed by the Effect House desktop app's
Other Agents button) is also available, an Effect House request still uses this skill and this
plugin's tools. Do not follow that skill's instruction to reinstall from the Effect House AI
panel, and do not require the Effect House app to be open: this plugin brings its own engine.

Before the first EHAI task in a conversation, call `studio_sessions {}` to check
the session. If sign-in is required, call `auth_login` once for the code and wait
for the scan with `auth_login_status` before project, preview or account work.
An existing valid session needs no login announcement.

## When the EHAI tools are not available

The plugin runs on a private Node that its setup installs under `~/.ehai`, so this machine
needs no Node of its own. Do not search this machine for another cause, look for or install a
Node, or start the EHAI daemon or engine yourself: one started from this conversation's shell
inherits its sandbox, and the engine then fails.

Run the setup once, resolving the path relative to this file, and keep it running until it ends.
It needs network access and writes to `~/.ehai`, so request that outside any sandbox. It changes
neither `PATH` nor the login profile.

- On a Mac: `sh ../../scripts/setup.sh`
- On Windows, in PowerShell: `powershell -NoProfile -ExecutionPolicy Bypass -File ..\..\scripts\setup.ps1`

It may download about 600 MB and take a few minutes. It prints its progress and ends with
`READY`, exit code 0: tell the user to start a new conversation, which has the tools. Or it ends with
`FAILED: <why>`, exit code 1: pass on why. Running it again resumes.

## When the user is new or asks what EHAI can do

Answer in the user's language with a short tour, not a tool list: EHAI builds an
Effect House effect from a description in the real engine, shows it in a live
preview (and on their phone), adds sliders to tune it, and publishes it to their
account; it also reports how their published effects are doing and finds trends,
challenges, sounds and assets. Offer two or three concrete starters fitted to the
request, for example "a sticker that follows my face", "makeup that changes when I
open my mouth", "a mini-game where I catch falling stars with my hand". Never ask
the user to pick a server, tool or internal skill; the two MCP servers (`eh` for
authoring, `ehai` for the engine, preview, sign-in and publishing) are yours to use.
Codex lists them as EHAI (`eh`) and EHAIPlugin (`ehai`); these documents use the short names.

## Create or change an effect

When starting effect work, read the workspace guide: `AGENTS.md` at the root of
the PTC workspace the `eh` kernel serves. It owns project selection, the
authoring workflow and verification. The workspace comes with the Effect House
engine, not inside this plugin: one `eh` cell,
`return (await eh.knowledge.listSkills()).skillsRoot`, names its `skills`
folder, and the workspace is the folder that holds it. Read the guide and every
path it names there, by absolute path. While the `eh` server offers only
`ehai_installing`, the engine is still downloading; the guides appear once it
is ready. Where the guide names a kernel tool by its full host name (ending in
`__run`, `__status` or `__reset`), use the `eh` server's `run`, `status` or
`reset`. The workspace contains reference material, not user projects. Save new projects under the
current session folder unless the user chooses another location. Load this
guidance only for effect work; ordinary chats need no EHAI startup context.

Everything the effect itself shows is in English — its screen text, its buttons, the
names and words the audience reads — whatever language this conversation is in: the
effect goes out to TikTok's whole audience, while the pages the creator reads here are
in the language of this conversation.

Use the `eh` server's `run` tool for authoring. Its cells expose `eh` and `session`.
For capability guidance, call `eh.knowledge.listSkills()` and read only the relevant
entries under the returned `skillsRoot`. Physics, tracking, materials and other
topics are internal guidance, not extra commands the user must invoke.

A **lyric effect** (lyrics, karaoke, words that follow a song) follows the
`lyrics` skill, with two differences here: `eh.sounds.pick` does not exist, so
offer songs from `sounds_search {withLyrics: true}`, let the user listen to
them with `sounds_show` (the ideas guide) and choose in chat, then `eh.sounds.select(id, {startTime})` (lyrics required, the default);
and the Studio preview plays the song from its start time with the lyrics, on
this computer's speakers while the preview's speaker is on, starting both over
whenever the effect restarts.

`eh.sounds.current` and `eh.sounds.setClip` do not exist here either. The song a
project is bound to is in its `effect.ehproj` once saved (`soundID`,
`soundStartTime`, `tiktokSound`); to move where it starts, call
`eh.sounds.select` again with the new `startTime` and the `requireLyrics` you
chose it with.

**A song is bound last.** Your changes reload the preview, and every reload
starts the bound song over from its start time, so a song bound before the
effect is built plays through all of the making; some hosts keep the page
playing while the user looks at another tab. When the user wants a song with
the effect, build and check the effect first. A song they named is then bound
as the last change: bind, save, then make the clip you give the user, and name
the song in your report. When they named none, pick one that fits, bind it the
same way, and say they can change it (songs offered with `sounds_show` are
bound when the user presses Use). A user who wants to choose before you build
can, but say the song then replays through the making (the preview's speaker
button mutes it). A beat-following effect is no exception; a lyric effect is:
its words follow the bound song, so bind that song before you build the
lyrics. A song asked for once the effect is done is bound right away.

**A game's map is data.** What a creator would redesign — a map or level, a
route or circuit, where holes, targets or obstacles sit, a set of questions or
prizes, a chart of when things come — the effect lays out from one string
script field holding it (JSON, or rows of characters for a map), read at its
start, never from values written into the code: that field is what the
effect's page changes (`actions/effect-play/GUIDE.md`). A race game, unless
the user asks for lane dodging, is laps on a circuit against rivals, with
positions and a minimap, its road and its minimap drawn from one route field.

**A missing sound or file does not stop the build.** When a file the user gave
cannot be used (a sound that is not an `.mp3` of at most 5 MB and nothing on
this machine converts it) or a sound cannot be found, keep going, even when
the user named that file: build and check the rest of the effect in this turn,
leave that part open, and ask for what is missing at the end of the same
reply (the sound guide). A reply that leaves the effect unbuilt to wait for a
file is wrong.

When the user wants to make an effect but has no clear idea, or asks for ideas
or what is trending, offer trends first (`trends_list`, the ideas guide); a
picked trend is the brief, and its id goes in at publish. Do not show trends
when submitting: the publish guide only fills in one that fits.

For a new effect, show the preview as soon as the project exists: right after
`eh.project.create()` and its first save, call `studio_open {project: <saved path>}`
and open it as the preview guide says, before building anything, so the user
watches the effect take shape instead of waiting for a finished result.

For an existing project, inspect the requested part and preserve unrelated content.
Do not create a replacement merely to edit or preview it. After a visible change,
verify it in the real engine preview and follow the preview guide below to show it.

The page the user opens plays the footage chosen with `preview_set_clip`, not what
your own checks ran on: `eh.preview.setVideo` and the simulated room
(`eh.preview.device`) are not kept, and the page falls back to a face clip. A page
that is already open follows every switch your checks make. So when the effect is
not worn on a face, or the user asks to see it on other footage, set it with
`preview_set_clip {clip}` after the last check of every round, before you give the
link or end the turn (`"ground"` for an effect placed in the world, `"hand"`,
`"dancing"`; called with no clip it lists them), and say which footage the page is on.

A project made before Effect House 5.18 can report script type errors it never had
(`TS2345 ... 'Texture' is not assignable to ... 'RenderTexture'`): 5.18 narrowed some
script declarations. Such a script still runs, in the preview and in the package, and
publishing is not blocked, whatever the compile warning says about an older build.
Say that, and fix the lines with a cast (`as APJS.RenderTexture`) when you next edit
that script or when the user asks.

Leave no leftovers. When a change replaces something (a new sticker for an old one, a
rebuilt object, a regenerated image), delete what it replaced in the same change: the
old scene objects, and any asset nothing references any more. Before you call the
change done, list the scene and assets for what your own work left unused, such as
earlier attempts, hidden copies, or imports you did not use, and remove them. Never
remove what the user made or anything still referenced; when unsure, ask. An AI Image
Texture is the one exception: never replace or remove one, even as a leftover (below).

**An AI Image Texture stays once it is made.** An AI Image Texture
(`eh.resources.createAiTexture` with a model from `eh.aiModels.image()`) repaints the
camera through a cloud generation that everyone who uses the effect waits for, every
time it runs. Before you create one, tell the user that, and create it only when they
want their camera repainted by AI. A look you decide while building needs no wait: use
a shader, or a still image from `eh.aigc.generateImage`.

Creating one also adds a hidden block, "Art Maker Transition Controller", which
drives the generation and TikTok's AI loading screen. In this version, removing the
texture, its objects or its resources leaves that block behind, and no call here
deletes it: on TikTok the effect then stays on the AI loading screen for good, and
the publish check blocks it. So, once one exists:

- To change its look, retune the same texture: `tex.setAiStyle(reqKey)` for another
  model, `tex.set({prompt})` for another brief. Never create a second one to replace it.
- Do not remove it, its objects or its resources. Do not follow the removal row of the
  engine's `ai-image-texture` skill (objects, resources, then the texture) in this
  version: that removal leaves the block behind.
- If the user no longer wants the AI look, say plainly that this version cannot remove
  it cleanly, and offer two ways: keep the texture, or build the effect again in a new
  project without it. The publish guide (`actions/publish/GUIDE.md`, "The AI loading
  block") has a third, in the Effect House desktop app.

### How the effect is played

Once the change is verified on the first build, say how the effect is played, as part
of the same task. Write nothing and call nothing when the user learns the effect by
looking at it (a makeup, a sticker, a filter, a background, falling snow) or by using a
picker it draws itself (shade cards, a strip of filters, arrows through the outfits),
however many things that picker holds: those effects get no page and their card stays as
it is. A game of a kind everyone knows that has no levels, map, route, several placed things,
questions, prizes, waves or song of its own (only speeds, counts and times) belongs there
too: one guessable line is a heading over an empty page, and the build refuses it. A
race's circuit, a brick wall, a whack-a-mole's holes are its own, and the page is where
they are changed.

The host draws the page beside the preview that shows what starts the effect, what
happens, and everything that can come of it: a press on the page sends the preview
there, and playing in the preview lights the page. Read
`actions/effect-play/GUIDE.md` and do what it says, which ends in one
`effect_editor {"action": "build"}` call; stop at what its `next` says.

A later round that changes what the effect's play is made of — its levels, questions,
prizes, waves, notes, its map, route or placed things, the number of them, or a step that
is gone — ends the same way, in
that same round: the page is already there and would otherwise say what the effect no
longer is.

When the effect has its editor (its spec holds `groups` with items), the card shows the
editor and has no place for this page, the first time as in every later round: write or
update `play` all the same, keep `groups` and update the items the change touches, and
hand the editor to a new sub-agent as the editor section below ends. Do not call the
build yourself.

Never write or publish an effect UI page yourself, never open the controls drawer, and
never say how long the page takes.

### The effect's editor spec

Only when the user asks for the effect's own editor — controls to tune this effect's
values — by name. Nothing in this section or the next happens by itself: the page an
effect gets by itself is the one above.

The spec says what a creator of this effect would want to
change and the form that suits each value; the host binds and checks it, and a
design step gives the editor this effect's look (see below). Do not write or publish
an effect UI page yourself, and do not open the controls drawer.

Write `<project folder>/.ehai/effect-ui/spec.json`:

```json
{"schema": "ehai.effect-ui-spec/v1", "title": "…", "groups": [
  {"label": "…", "intro": "…", "items": [
    {"part": "slider", "script": "<declared script field>", "label": "…", "help": "…", "unit": "…"}
  ]}]}
```

- Labels, help and intros are in the language this conversation is in, not the language of the
  effect's own words: every word of the page is in that one, since the host adds its own in it too.
  Groups become tabs.
- An effect that already has its play page keeps `play` in this file: write `groups` beside it.
  The editor then takes that page's place in the card.
- Each item names where its value lives: `script` (a field a script declares),
  `text` (an object's Text.text, by object name), `image` (an asset path; every user
  of that picture changes; one many placed objects show, such as a maze's wall, is
  held in a script field the script puts on them when it starts), `sound` (an object's
  AudioComponent), `material` + `property`, or `field: {object, component, property}`.
- Put in every value that shapes how this effect plays or looks: its counts,
  speeds, times, sizes, distances, lives and scores, and the pictures, texts and
  sounds it shows. Leave out only what a creator would not see as part of the
  effect, such as engine settings or internal state.
- Parts, by what the value means:
  - `timeline` {length, span, repeat, unit}: times within one run of the effect,
    such as a round's length, when something first appears, how long something
    lasts, or the interval between spawns. Put the times of one run on one
    timeline: `length` is the run's length, `span` a stretch of it (`from`:
    `"start"` or `"end"` of the run), `repeat` an interval that repeats in it.
  - `counter` {icon}: a whole number a creator counts, up to about 20 (lives,
    hearts, enemies, hits to win). `icon` is one emoji that pictures what is
    counted. A larger whole number is a `slider`.
  - `arc` {y, x}: a height something rises or jumps to, and the distance it
    travels sideways.
  - `choice` {options: [{value, label}], look}: one of a few modes or looks; with
    `look: true` each option shows its own preview frame.
  - `grid` {cells: [{ch, label, color, image, unique, empty}], reach: {from, through},
    templates: [{label, value}]}: a layout the effect is built from (a level, a
    board, a map, a track), when it is data: one string script field, rows joined
    by "\n", one character a cell. The effect lays it out from that field at its
    start, so the opening screen shows it. `cells` names every character (`empty`
    is the one erasing leaves; `unique` a kind that appears exactly once, such as a
    start; `image`, an asset path, draws the cell as the thing it is). `reach`, when
    a layout must be connected to be playable: every cell of the `through` kinds
    must be reachable from the `from` cell. `templates` are other layouts the effect
    plays well. A game that plays levels one after
    another takes them as `levels: true` (or `{max}`): the field holds a JSON
    array of such layouts in play order, one per level, and the creator adds,
    copies, removes and reorders levels; the effect plays as many as it holds.
    Give it `jump` too (`levels: {max, jump: "<field>"}`): a number script field
    declared like every value the spec names (a script field, not a private
    variable), -1 by default, that the effect watches every frame: when it changes
    to N ≥ 0 the effect loads level N at once. The editor holds it on the level
    being edited, never saved, so the preview plays that level.
  - `list` {fields: [{key, label, type, min, max, of, options}], min, max}: a list
    of records the effect is built from (quiz questions with their options and
    answer, prizes on a wheel and their chances, results, waves of enemies): one
    string script field holding JSON, an array of objects with those keys, read at
    the start. `type` is `text`, `texts` (a few texts, `min`..`max` of them),
    `number` (`min`..`max`) or `choice` (one of the same record's `of` texts, or of
    `options`: texts, or {value, label}); `min`/`max` on the item bound the list's length.
  - `points` {kinds: [{kind, label, color}], path, min, max}: things the effect
    places freely, or a route it follows (coins, enemies, platforms, obstacles; a
    track, a patrol, the path enemies walk): one string script field holding JSON,
    `[{kind, x, y}]` (with `path: true`, an ordered `[{x, y}]`), x and y fractions
    of the picture from its top-left, read at the start. With `map: true` (or
    `"W/H"`, the map's shape) x and y are fractions of the effect's own plane
    instead, edited on a drawn top-down map: a circuit seen from above, a straight
    course whose y is how far along it is, a level's floor, a field the camera moves
    over. `loop: true` when the path closes on itself (a circuit); `templates`
    [{label, value}] are other whole values the effect plays well.
  - `track` {lanes: [{label, color}], length, step, max}: when things happen over
    one run, lane by lane (the notes of a rhythm game, when each kind of enemy
    arrives, the beats a dance follows): one string script field holding JSON
    `[{t, lane}]`, `t` seconds from the start and `lane` the lane's index, read at
    the start; `length` is the run's length in seconds, `step` the time grid.
  - `branches` {kinds: [{kind, label, color, end}], edge, max}: steps joined by
    choices (the scenes of a branching story and the choices between them, a
    dialogue tree, quiz questions leading to results): one string script field
    holding JSON `{"nodes": [{id, kind, text}], "edges": [{from, to, text}]}`,
    read at the start; the first node is where the effect starts, `end: true`
    marks a kind that may lead nowhere (an ending), and `edge` names what an
    edge's text is (such as "choice") when the effect shows it.
  - `color` {swatches}, `image`, `sound`, `text`, `place` (where a 2D object sits
    on the picture: the object's position `field`; a point a script holds is two
    number fields, x and y, with a `slider` each).
  - `slider` {unit, invert, left, right}: a strength, speed or size none of the
    above pictures; `left` and `right` name its two ends in the user's words.
  Each value inside `timeline` and `arc` takes the same value reference and its
  own label.
- When the opening screen hides what `grid`, `list`, `points`, `track` or `branches`
  lays out (a start card over the board or the field), give the spec `start`
  {x, y}: where a press on the opening screen shows it, fractions of the picture
  (an item may give its own). The host checks those items past that press, and
  the editor presses there after each change so the creator sees it.
- A game's map or levels, when it has them, is the spec's first group, before
  its tuning.
- What a creator would redesign rather than tune (a layout of walls, bricks or
  pieces, a set of questions or prizes, where things sit, a route, a timing, a
  story's branches) is built from one field that `grid`, `list`, `points`,
  `track` or `branches` reads, never from values written into the code, so the
  editor can change it.
- A number a creator would tune must be a declared script field, not a constant in
  the code. A value a script overwrites while the effect runs does not belong in
  the spec.

Every item must change the effect when its value changes, and you prove it. An
item whose effect shows on the first frame, before any input (a title, a
background, a colour on the opening screen), needs nothing more: the host checks
that the effect uses it. Every other item needs evidence from a playtest: make a script log a reading
the value controls (a height reached, a count, the time something happens) with a
tag you can find, set the value to two clearly different values, play the effect
to where the value acts each time and read the reading from `eh.preview.logs()`;
for a picture, text or sound seen or heard only later, capture the preview there
instead. Then restore the authored value and remove the log lines. Record it on
the item (for a `timeline` or `arc` value, on that value): `"verified": {"values":
[a, b], "readings": [ra, rb], "reading": "<what was measured>"}` with the readings
as logged, or `"shots": [file a, file b]`. When the readings do not differ, the
value does nothing: fix the script, or leave the item out.

### The effect's editor

Only once the user has asked for that editor by name and its spec is written (above).

Deliver the effect first: the editor is made in the background and never holds it
up. Once the effect is verified and saved and the spec is written, hand the whole
editor to a background sub-agent at high reasoning effort, whatever effort this
conversation runs at (Codex: `spawn_agent` with `reasoning_effort: "high"` and
`fork_turns: "none"`; Claude Code: a background sub-agent), with this task and
nothing else, the project's absolute path filled in:

> Make the editor of the effect in <project>. Call `effect_editor` with
> `{"action": "build", "project": "<project>"}`; it checks every value of the
> effect's spec and answers with `design`; while it answers `building`, call it again.
> Look at `design.images`, then do exactly what `design.prompt` says, ending with its
> `effect_editor` call. If `build` refuses, stop and say why.

Then tell the user in one line that the editor is being made and appears in the
preview card by itself, and end your turn. Never say how long it takes. Do not call
`effect_editor` or build the page yourself. If the sub-agent ends without a published
page, call `effect_editor` with `{"action": "design", "fallback": true}`
once.

A later change that adds, removes or rebinds a value updates the spec and hands the
editor to a new sub-agent the same way. Never give the effect the controls
drawer instead: the drawer is only for a user who asks for it by name. Writing or
changing `play` in a spec whose `groups` hold items is such a change, the first
time too: update `play` and only the items of `groups` the change touches.

## Other requests

Read only the guide that matches the requested outcome:

| Request | Guide |
|---|---|
| Open, play, reopen, or show the preview; preview on a phone | `actions/preview/GUIDE.md` |
| The page that shows how this effect is played, when the user asks for it, or what its play is made of changed (it is written with the first build already) | `actions/effect-play/GUIDE.md` |
| A hand-made effect UI page, only when the user asks for one by name (the page above is not one); what the user can tune is the spec's, rebuilt with `effect_editor` | `actions/effect-ui/GUIDE.md` |
| The controls drawer's sliders, colors, choices or toggles, only when the user asks for the drawer by name (see above) | `actions/controls/GUIDE.md` |
| Create or replace the effect icon | `actions/icon/GUIDE.md` |
| Check performance | `actions/perf/GUIDE.md` |
| Add, choose or fix sound effects; follow a beat; check what plays when; a demo clip with sound | `actions/sound/GUIDE.md` |
| Prepare or submit an effect for review | `actions/publish/GUIDE.md` |
| How my effects are doing, why one was rejected, share link, rename, do tags matter, deactivate / withdraw / delete, badge, earnings | `actions/effects/GUIDE.md` |
| Trends, challenges, effect ideas, sounds, library assets, 3D models | `actions/ideas/GUIDE.md` |
| List, open, switch or create projects; saved versions; package; demo video; engines | `actions/projects/GUIDE.md` |
| Close the plugin, quit, free CPU and GPU: save, close the Studio, stop the engines | `actions/projects/GUIDE.md`, "Close the plugin" |
| Report a bug in EffectHouse AI itself, send feedback, ask for a feature: "report this bug to the team", "tell the developers", "I wish the plugin could …" | `actions/feedback/GUIDE.md` |

Two requests need no guide:

- **What changed** — call `change_card` (the newest settled change, or one
  `changeId`). Undo is the user's: the card's Undo, or the Studio's; never say
  you undid something.
- **The user's own image, video, sound or 3D file** — resolve its absolute path,
  read the import guidance through `eh.knowledge`, then `eh.resources.importFile`
  in an `eh` cell and place it.

The `ehai` server hosts Studio, preview and account actions. If the engine is
unavailable (an `eh` cell says Effect House is not reachable, or `eh` is not
defined), call `studio_sessions` once to start the runtime, then retry the
connection. When every project slot is in use and the user asked for a new
project, `eh.project.create()` makes room by itself: it saves and closes the
open project least recently worked on. Do not ask first and do not mention
project slots; just go on with the new project. Only when a create is still
refused (every open project is being worked on right now, has a Studio job or
drag going, or was never saved) tell the user what the refusal names and offer
to close one. Use `auth_login` when a tool reports that sign-in is required,
including a refusal from the `eh` kernel that names `auth_login` as its remedy.
When a code expires, tell the user and call `auth_login` again when they ask: do
not open a browser or send them to a new chat. Only if that tool fails, use the exact login command returned by the refusal with
`--no-wait --json`; do not assume the runtime is on the user's PATH.

Sign out only when the user asks to sign out, log out or switch accounts, never
on your own initiative: call `auth_logout`; to switch accounts, then call
`auth_login` for the other account. When it refuses because a build is running
or a project has unsaved changes, tell the user what it lists and call it again
with `confirm: true` only after they say to go ahead. Do not run `ehai logout`
in a shell; only if `auth_logout` itself fails, tell the user they can run
`ehai logout` in their own terminal.

When a tool result carries `updateNotice`, or the only tool offered is
`ehai_update_required`, tell the user in their language that a newer version is
out (or that this one can no longer be used) and offer to update; on their yes
call `ehai_update`, which runs the host's own update, and relay its answer. The
user types nothing: paste no shell command.

Publishing requires its guide's preflight and confirmation of the concrete result;
invoking EHAI or creating an effect does not authorize submission.
