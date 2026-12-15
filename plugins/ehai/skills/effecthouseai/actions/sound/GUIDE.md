---
name: sound
description: Give an effect sound that works — "add sound effects", "it has no
  sound", "make it hit on the beat", "show me a clip with sound". Plan a sound
  sheet, find CC0 recordings with sounds_sfx, check the result with effect_sound.
---
# sound — plan it, find it, check it

> **Signed out?** Every tool answers `not signed in` (or `session EXPIRED`) until
> the user has signed in. Do not send them to a terminal: call the `auth_login`
> tool — it shows a QR code in the chat that they scan with the TikTok app, then
> wait for the scan with `auth_login_status` until it reports `signedIn` and
> retry what they asked. Tell them, briefly and in their language, along these lines:
> "Using the EHAI plugin requires signing in — scan this QR code with the TikTok app."
> Only if `auth_login` itself fails do you fall back to the CLI:
> run the command the refusal literally hands you plus `--no-wait --json`
> (normally `~/.ehai/runtime/current/bin/ehai login --no-wait --json`; on Windows
> `~/.ehai/runtime/current/bin/ehai.cmd login --no-wait --json`; it is not on PATH).
> It writes `ehai-login-qr.png` into the current directory and returns at once —
> show that image to the user, end your turn, and when they say they scanned run
> the same command with `--wait`. Nothing else works until they are signed in.

You cannot hear. Sound still decides whether an effect feels alive, so treat it
as three steps, and say plainly at the end that the user should listen.

**1. Plan — a sound sheet, written while you design the picture.** One row per
moment the user should feel. Do not start building sounds before it exists.

| Moment (what the eye sees) | Sound (plain words) | Role | Loudness |
|---|---|---|---|
| ice cracks, x3 | short dry ice crack | hit | loudest of the three states |
| frozen, waiting | cold wind | loop | under everything |
| ice shatters | glass-like burst + sparkle | hit, the climax | the loudest moment of the effect |
| result held on screen | soft bells | loop | quiet, so the ending is not silent |

Rules for the sheet: every input the user makes gets a sound within a frame;
the climax is the loudest moment; nothing loops at full volume; the held result
is never silent unless a bound song is meant to carry it; a sound that can fire
several times a second needs 3–5 variants on separate Audio Players, played in
turn (an Audio Player has no pitch control and a restart cuts itself off).

**2. Find — `sounds_sfx`, not synthesis.** `sounds_sfx {query}` searches CC0
recordings (free to ship, no credit owed); `sounds_sfx {id}` fetches one as an
.mp3 and answers its `shape`: `onsetSeconds` (silence before the sound),
`peakSeconds` (its loudest moment — put the visual hit there) and `kind`
(`hit`, `swell`, `sustained`). Fetch two or three candidates per row and choose
by shape and length: a `hit` for impacts, a `sustained` one for loops. Skip a
recording that names a game, film or brand. Write code-generated tones only for
plain UI ticks, and only when the search has nothing. A fetch records where the
recording came from in the project's `.ehai/sound-sources.json` (`source`
says where); fetch with the project open. If `sounds_sfx` answers `disabled`,
the library is off in this release: use the project's own sounds or the
engine's (skills/audio), and tell the user library recordings are not available.
Never install an encoder or any other software to make or convert a sound.

A sound file the user gives you must be an `.mp3` of at most 5 MB:
`eh.resources.importFile` refuses `.wav`, `.m4a` and a larger file with the same
words and no reason. Convert it with what this machine already has; leave the
user's file as it is.

**A sound you cannot get does not stop the effect.** When nothing fits, or a
file cannot be imported and nothing here converts it, keep going, even when
the user named that file for that moment: the user would rather play the
effect now and add the sound later. Build and check the whole effect without
that sound (when it drives the effect, as music a beat follows, build on a
stand-in and say so), keep its row on the sheet as open (`effect_sound` names the gap,
as expected), and at the end of the same reply ask for each open row's file,
an `.mp3` of at most 5 MB. A reply that leaves the effect unbuilt to wait for
a file is wrong. Name the open rows again before any publish. Add a file when
it arrives and check again.

**3. Check — `effect_sound`.** `eh.preview.record` clips carry the effect's own
sound, not a bound song, and nothing in them says when each sound played.
`effect_sound {}` (current project; optional `seconds`, `clip`,
`taps: [{t, x, y}]` for tap-driven effects) renders the effect offline with its
real audio and answers:

- `cues` — every Audio Player's start and stop, in seconds of the clip;
- `quiet` — stretches of 1 s or more with no effect sound, and `findings` in
  plain words (a player that never played, a silent ending, full-scale peaks);
- `levels` — peak and loudness per half second of the effect's own track;
- `video` — the rendered clip **with sound**: the demo to show the user.

`clip` is a `preview_set_clip` id, but the check reads only the footage inside
the engine. When it answers `no_clip` it names the clips it can read; for a sound
that only another clip starts (a hand gesture), put the preview on that clip with
`preview_set_clip`, record it with `eh.preview.record`, give the user that
recording and say that its sound was not measured.

Compare `cues` with the sheet row by row, fix what `findings` names, and run it
again. When `findings` begins "The offline render holds none of the effect's own
sound", the check could not hear this effect (it listens to the music): the cue
times still hold, the clip for the user comes from `eh.preview.record` instead,
and you say that the loudness was not measured. A bound TikTok song (`song`)
is mixed under the effect's sounds in the
clip from the start of its preview when `songInClip` is true; otherwise it is
not in the clip and `note` says why. On a phone TikTok plays it from the part
the creator picked. `levels` and `quiet` never count the song. The check tells you when sounds
play and how loud, never whether they are the *right* sounds — give the user
the clip and say which sounds you chose.

## Following a song's beat

The engine hears beats itself; do not hard-code beat times. Read the engine's
`<workspace>/skills/audio/SKILL.md` (detection) before writing the script. In short: build a
Beat or Onset detector in `onInit` (later it is `null`, with no error) and act
when its result changes. Source `ExternalFile` (an Audio Player's clip) works in
the editor and in `effect_sound`; source `Music` (the bound TikTok song) reports
only on a phone, and `effect_sound` may hear nothing of an effect that builds a
detector on it (see step 3). Beat can report every other beat and its bar count needs a few
seconds to settle, so drive the picture from "a beat arrived", not from the
number.

To check the timing, log each beat-timed action from the script
(`console.log('swap outfit')`) and run `effect_sound`. With music at least 4 s
long on an Audio Player it adds `beat`: the `player`, the `times` the engine
reported a beat, `everySeconds`, `gaps` (stretches with no report — a
beat-driven action pauses there) and `timed`: each of your log lines and each
other player's sound with `fromBeat`, its seconds from the engine's nearest
beat report (negative is early). Without music the log lines come back as
`marks` with their clip time. These are the engine's reports, which is what
your script reacts to, so a script driven by the detector lands near 0 by
construction: `fromBeat` finds a cue that does not follow the beat at all, not
whether it sounds on the beat. The reports themselves come late: on drum
tracks at 100–137 BPM the engine reported a beat 8–80 ms after it sounded
(64 ms typical), and at some tempos skipped up to one beat in five, most in the
first 3 s. A picture that reacts to a report is that late. For a hit that must
land on the beat, start a steady timer at the song's tempo from the first
reports and act on the timer. Give the user the clip to listen to.
