---
name: effect-play
description: Say how the effect is played, as the `play` block of its spec, so the host draws the page beside the preview that shows what starts the effect, what happens and everything that can come of it. Written once with the effect's first build; also when the user asks for that page or changes what the effect's play is made of.
---
# How the effect is played

If signed out, call `auth_login` and show its QR code. Only if that fails use the exact product CLI
remedy: `~/.ehai/runtime/current/bin/ehai login --no-wait --json` (Windows:
`~/.ehai/runtime/current/bin/ehai.cmd login --no-wait --json`), then repeat with `--wait` after the
user scans.

Beside the preview the host draws a page that shows how the effect is played: what starts it, what
happens, and everything that can come of it. You write a short `play`; the host draws the page,
takes its pictures from the running effect and cuts each one to what that step shows. A press on
the page sends the preview there; playing in the preview lights the page.

Write only what one learns by playing. No colours, sizes, sounds or other values to tune: this is
not the editor, and the card's sliders tune those. What the effect is built from (its levels, its
circuit, where its holes are) is shown on the page, and changed there. Never write or publish an
effect UI page yourself.

## Whether it needs one
Take these in order and stop at the first that fits. The page is for what a user cannot see and
cannot guess, and for what a creator would redesign; whatever else the effect draws on screen is
neither.

- **No page**: nothing in it a creator would redesign (a map, a route, where several things sit),
  and the user learns it all by looking (a makeup, a sticker, a filter, a background,
  falling snow), or by using a picker the effect draws itself — a row of lipstick shades, a strip
  of filters, arrows through the outfits. The page would only say the screen back. Write nothing
  and call nothing. The card stays as it is. More of them changes nothing: twenty shades on screen
  are still on screen.
- **Steps only** (`play` without `outcomes`): the move is one the camera sees and nothing on screen
  says it — a blink, a tilt of the head, an open mouth, a heart made with the hands. A tap, a
  swipe, a drag or a press on a button is not one of those: every user knows them, and the kind's
  one line already covers them. Steps are a sequence, in the order they happen: things one picks
  between are never steps.
- **Full** (`play` with `outcomes`): there are levels (one board or maze counts), questions, pages
  with choices, waves, a song, a map or route of its own (a race circuit, a patrol), several things
  placed where the game is played (holes, targets, obstacles, hidden things), or more than five
  things that can come out, and the effect does not already show them. A map, a route or placed
  things count even when the screen shows them (a minimap, the holes): a creator redesigns them,
  and the page is where. A race, a brick breaker or a whack-a-mole is a kind everyone knows, but
  its circuit, its wall or its holes are this effect's own: it gets the page.

A line with nothing under it is not a page: `how` alone, with no `steps`, no `outcomes` and no
`more`, is refused at the build. A game of a kind everyone knows that has none of those (only speeds,
counts and times, which the card's sliders already tune) has nothing the page could say, so it
belongs in the first case and gets no page at all.

**Build what a creator would redesign from one field.** A map, a route, where things sit, a set of
questions or prizes, a chart of when things come: the effect lays it out from one string script
field holding it (JSON, or rows of characters for a map), read at its start, never from values
written into the code. That field is what the page shows and changes; written into the code, the
page has nothing to change. Do this in the first build, not when the page is made.

## Say only what cannot be guessed
Ask what a user does not already know, and give the page to that.

- The effect is played the way its **whole kind** is played — a brick breaker, a race, a quiz, a
  tower defence, a rhythm game. Everyone knows you drag the paddle, that bricks break, that a
  power-up falls. Steps would say it back to them. Write **`how`**, one line, and leave `steps`
  out: the page is then this effect's own content, which is the part nobody can guess — what its
  three levels look like, what is in its prize pool, which questions it asks, what each wave brings,
  the way its circuit runs, where its holes are.
- The effect's **move cannot be guessed** — blink to change the outfit, tilt your head to answer,
  make a heart, open your mouth to draw. Here the steps are the whole point: write `steps`, and
  `how` is unnecessary.
- A picture on a step earns its place only when words cannot say it. A frame of a game that looks
  like the frame before it is not worth the room; leave `picture`/`wait` off that step and let the
  words carry it.

An effect may have both when a known kind starts in an unusual way (a race you start by nodding):
one line for the kind, steps for the part that is this effect's own.

## In the script (about ten lines)
In the script that owns the effect's flow:

1. A field the page holds to send the effect somewhere, and what it last sent:
   `@serializeProperty private playAt: string = "";` and `private wentTo: string = "";`
   In `onUpdate`, before any early return:
   `if (this.playAt !== this.wentTo) {this.wentTo = this.playAt; if (this.playAt !== "") this.goTo(this.playAt);}`
2. `goTo(where)`: goes there at once from any state, `where` being each step's `go` (or its id) and
   each item of `outcomes` (below). It goes to the state the script already has; a step someone
   must do (catch, hit, answer) the script does itself there. It may keep the state's own short
   entrance (a countdown, a card turning over) when that is what the step is.
3. One `console.log("[play] " + step + " " + item)` each time the effect reaches a step, whether by
   itself or through `goTo`; without the item where the step has none (the opening screen). `step`
   is one of the steps' ids. Never every frame.

`playAt` is only for this page: the effect must play exactly as before while it is empty.

## The spec
Write `<project folder>/.ehai/effect-ui/spec.json`:

```json
{"schema": "ehai.effect-ui-spec/v1", "title": "…", "groups": [], "play": {
  "at": "playAt",
  "colors": {"paper": "#rrggbb", "card": "#rrggbb", "text": "#rrggbb", "ink": "#rrggbb", "accent": "#rrggbb"},
  "how": "…",
  "steps": [{"id": "walk", "title": "…", "note": "…", "go": "l0", "wait": 2}],
  "outcomes": {"part": "levels", "script": "levels", "title": "…", "cells": [{"ch": "#", "label": "…", "image": "Assets/X.png"}]},
  "more": {"title": "…", "items": [{"label": "…", "note": "…", "image": "Assets/X.png"}]}}}
```

- `at`: the script field of step 1. `groups` holds the editor's values, which are not this page: empty in a
  new spec; in one that has them, keep them, and change only the items your change touches.
- `how`: one line in the user's language, for a kind of game everyone knows (see above). With it, leave `steps`
  out. One of `how` and `steps` is required, and `how` needs `outcomes`, `more` or `steps` under it.
- `steps`: 2 to 5, in the order they happen. `title` at most 8 Chinese characters (or 4 words),
  `note` at most 8; what to do, and what it does. Both in the language this conversation is in, not the
  language of the effect's own words: the host writes the page's headings and its lists' words in the
  language it reads here, so a page half in each is a page written half in the wrong one.
  `wait`: seconds the step needs to *look* like itself once it is there (an animation settling, a picture loading),
  roughly; leave it out when it looks right at once. The host does not use it to decide the step was reached — it waits
  for that step's own `[play]` line — so it is a settling time, not a guess at how slow the machine is.
- `colors`: from the effect's own pictures; `paper` the page, `accent` what is lit. The text must be
  readable on both `paper` and `card`.
- `outcomes` — leave it out for a steps-only page. `script` is the string field that holds the data
  and `title` says how many there are and in what order. By `part`:
  - `levels`: a JSON array of maps (rows joined by `\n`). `cells` says what each character is
    (`empty` the ground; `color` or `image`; `count: true` for one whose number tells levels
    apart), `names` the levels' names. Items `l0`, `l1`…
  - `pool`: a JSON array of records that can be drawn; `name`, `weight` and `picture` are their
    keys, `images` the files by the picture's value. Items `g0`, `g1`…
  - `quiz`: `[{prompt, options, answer}]`, the answer the option's text or its place. Items `q0`…
  - `story`: `{nodes: [{id, kind, text}], edges: [{from, to, text}]}`; `kinds: [{kind, label,
    image, end}]`. Items are the nodes' ids.
  - `waves`: records; `weight` the key of the number, `facts: [{key, label: "{0} …"}]`, `boss`,
    `route`, `sites`, `images: {foe, tower, ground}`. Items `w0`, `w1`… `route` and `sites` are the
    script fields of the way the enemies walk (`[{x, y}]`) and where towers can stand (`[{x, y}]`),
    fractions of the picture; the page lets both be moved. `start: {x, y}` when an opening screen
    hides the field: where a press on it shows the field under the route and the sites.
  - `track`: `[{t, lane}]`; `lanes` (names, or `{label, color}`), `seconds`, `section`. The script prints `[play] play t<second>` each
    second. Items `t0`, `t4`… A song's notes, and anything else that comes lane by lane over a run
    (a runner's obstacles, enemies by the second).
  - `points`: things placed, `[{kind, x, y}]` with `kinds: [{kind, label, color}]` (holes, targets,
    coins, obstacles), or with `path: true` an ordered route `[{x, y}]` (a circuit, a patrol, a course).
    x and y are fractions of the picture from its top-left; with `map: true` (or `"W/H"`, its shape)
    they are of the effect's own plane, drawn from above (a race track, a level's floor). `loop: true`
    for a route that closes on itself, `templates: [{label, value}]` other whole values the effect
    plays well, `min`/`max` how many, `start: {x, y}` where a press on the opening screen shows the
    field. It has no items: the page changes it, the effect restarts and lays it out again; print no
    item for it, but keep `at` and its field (step 1 of the script's part). Its `title` says what it is
    ("The circuit", "Where the moles pop up"), not how many: the page counts them as they change. A
    race gives its circuit here and draws both its road and its minimap from it.
- `more`: what is in the effect and what each one does, where that shows only as it happens. At most
  6. Its numbers must be the script's and the scene's own.

You know the effect from its script: look up only the values the scene sets.

## Build it
Call `effect_editor` with `{"action": "build", "project": "<project absolute path>"}` once, and stop
at what its `next` says. The host checks the spec, plays the effect for the steps' pictures and
publishes the page itself; if it refuses, it says what is wrong in the spec or the script. Write the
script's part and the spec once, then build: do not keep rewriting them first.

A later change to what the effect's play is made of (its levels, questions, prizes, waves, notes, its
map, route or placed things, or a step that is no longer there) updates `play` and builds again the
same way.

When the spec holds the editor's `groups` with items, the card shows the editor and not this page, the
first time as every later time: write or update `play`, update the items of `groups` the change touches,
and hand the editor to a sub-agent as the main skill says, without building here.
