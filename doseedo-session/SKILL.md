---
version: 0.1.19
name: doseedo-session
description: |
  Build, read and edit DAW sessions with doseedo: a recording → a complete
  Logic Pro / Ableton session (stems as tracks, tempo map, per-stem MIDI,
  chord guide) with one `doo session` call, or drive the user's sessions
  over the doseedo MCP — read the arrangement, add tracks, write MIDI, load
  the user's own samples into Quick Sampler without uploading, set faders,
  insert plugins by name, route buses, bounce audio tracks to stems,
  download a native project. With Dø Desktop running, edits land in the
  user's Logic project (saved, backed up, reopened). Use when: "open this song in Logic as tracks",
  "build a session from this recording", "make a drum kit from these
  samples", "add a MIDI bass line to my session", "set the vocal to -6 dB",
  "put the drums on a bus", "bounce my session's stems", "swap my project
  onto this drum pack". NOT for: loose stems or covers (doseedo-audio),
  converting a project to another DAW (doseedo-convert); desktop edits are
  Logic Pro only (build/download: Logic and Ableton).
argument-hint: "[audio-file | session request] [--target logic|ableton] [--midi-stems piano,bass]"
allowed-tools: Bash, mcp__doseedo__*
---

# doseedo session

Two paths, one product:

- **A. Audio → session** — `doo session <mix>` (the CLI). One call, ~4 min,
  a `.logicx` / `.als` with stems as tracks, tempo map, optional MIDI tracks
  and a chords guide.
- **B. Session control** — the doseedo MCP tools. Read a session's full
  arrangement, edit it op-by-op, bounce, download. Works from anywhere
  (including a phone, and from Claude or ChatGPT); with Dø Desktop running
  on the user's Mac the edits go into their Logic project: the app saves
  it, keeps a backup, closes it, writes the edits and reopens it.

## Step 0 — bootstrap

**CLI (path A):** `doo version` (else `npm install -g @doseedo/cli`), then
`doo whoami` (else ask the user to run `doo login`).

**MCP (path B):** the `doseedo_*` tools must be available to you. If they
are not, ask the user to connect the server — Claude Code:

```bash
claude mcp add --transport http --scope user doseedo https://api.doseedo.com/mcp
```

(OAuth sign-in on the first tool call, or add
`--header "X-API-Key: dsk_live_…"` from https://doseedo.com/settings/api-keys.)
Cursor / Codex / Claude apps: https://doseedo.com/mcp.

## A. Audio → session (`doo session`)

```bash
doo session song.wav                                  # Logic, chords guide on
doo session song.wav --target ableton
doo session song.wav --midi-stems piano,bass          # + MIDI tracks for those stems
doo session song.wav --simple                         # meter + tempo + stems only, faster
```

Cost: 20 credits (the separation; the session build itself is free). Time ~4 min — run
with a 10-minute tool timeout, or `--no-wait` then `doo wait <task_id> --kind session`.

Result: `session_<name>/<Name>.logicx.zip` (or `.als` zip) + a `summary`
(tracks, tempo, what was placed). **Verify** from the summary — one track per
stem and per `--midi-stems` entry, a tempo — then hand over the PATH. The
session IS the deliverable; don't build anything else to "show" it.

## B. Session control (MCP) — the 5-call workflow

1. `doseedo_list_sessions` (or `doseedo_create_session {name}`) → `session_id`.
2. `doseedo_get_session` → every track's ids (`track_id t_…`, its mixer strip
   `channel_id ch_…`), regions in beats AND seconds, mixer in dB, plugins,
   tempo, markers, `key_signature` when the session knows it, and a `sync`
   block with **`live_edits: true|false` + `live_edits_reason`** (will an edit
   reach the user's Logic project now?). It is the WHOLE session (blocks omitted when empty):
   `plugins[].params [{param_id, name, value}]` — `set_device_param` needs
   that `param_id`; `markers[].marker_id` with `beat` ABSOLUTE from bar 1;
   `sends[]` / `output` as `ch_b_…` ids; `tempo_map[]`, `meter_map[]`;
   `automation[]`; per region `midi_cc`, `pitch_bend`, fades, `loop`,
   `clip_id`; per track `instrument`; `counts`, `length_beats`. **Budget:** a
   big session comes back shaped, never cut — notes are inline only while the
   selected tracks hold ≤200 notes (else regions carry `note_count` +
   `notes_omitted: true`): read one track's notes with `{session_id, tracks:
   [t_…], include_notes: true}`; `include_params: false` /
   `include_automation: false` drop the bulky blocks; a `truncated` + `next`
   pair means "call again with these args for the remaining tracks".
   Field-by-field map: `doseedo_edit_ops_reference {section: "summary"}`.
3. `doseedo_edit_ops_reference` — **once per session**, no args: the index
   (units, ids, every op with a one-line summary, the recipe names). Then
   fetch only what you need: `{op: "load_quick_sampler_sample"}` for an op's
   full args, `{section: "recipes"}` for the recipes (drum kit from local
   samples, fix note lengths, one-shots on an audio track, remote sample,
   submix bus, verify). Copy a recipe; don't discover op order by trial. An
   unknown op name gets `did_you_mean`.
4. `doseedo_edit_session` with ALL the ops in ONE call (up to 500, applied
   in order — `add_track`, `load_quick_sampler_sample`, `set_midi_notes`,
   `set_channel_volume` for every track can go together). **Always pass a
   `batch_key`** (any stable id, e.g. `"drumkit-build-1"`): a call that
   times out may have been stored, and re-sending with the same key dedups
   instead of duplicating. Batches are **atomic by default** — one rejected
   op means nothing was stored and the response lists every rejection with
   a `code` and a `reason` — `unknown_op` / `unknown_plugin` (with
   `did_you_mean`), `unknown_id` (with the valid ids), `duplicate_id`,
   `forbidden_group`, `read_only_key`; fix and re-send the whole batch with
   the same `batch_key`.
5. `doseedo_download_session` → a no-auth download URL **plus a `replay`
   report** of what actually landed in the file (per track: sample, note
   count, region count; `deferred` ops; `warnings`). **Verify from `replay`,
   never by unzipping and inspecting the bundle.** Then `curl` the URL into
   `~/Downloads`, unzip, and run every `place_local_files` command if present.

### IDs & units (get these right)

- Mint new ids as 12 random lowercase hex, and on `add_track` ALWAYS pass
  both `track_id: "t_<hex>"` and `channel_id: "ch_<same hex>"` (the strip is
  optional on the wire, but minting both up front is what lets the rest of
  the batch target the strip). Bus `ch_b_<hex>`, marker `m_<hex>`. Every
  other id (`param_id`, `marker_id`, `clip_id`, `pointee_id`) comes from
  `get_session` — never invented.
- Beats are absolute from bar 1 (beat 0 = bar 1) at the project tempo; one
  bar of 4/4 = 4 beats.
- Faders: `set_channel_volume value 0.709` = 0 dB (unity), 1.0 = +6 dB. A new
  track opens at 0 dB in the downloaded project.
- Sends: `level 1 = unity` (linear 0–2); `level_raw` 0–127 where an op
  offers it.
- Quick Sampler plays a loaded one-shot at its recorded pitch on C3 = MIDI 60:
  drum hits at pitch 60, a tuned 808 line relative to 60.

### ★ Samples on the user's machine never leave it

For a drum pack or one-shot already on the user's disk, pass its LOCAL PATH:
`add_track {content_type: "instrument"}` (Quick Sampler is the default
instrument) → `load_quick_sampler_sample {track_id, sample_path: "/abs/file.wav",
audio_info}` (`audio_info` is required for a local sample: the sampler plays the
whole file and needs its length; `mode: "one_shot"` for hits that should always
ring out). In the default `classic` mode a sample stops at note-off — size notes
to the sampler's `plays_beats` from `doseedo_get_session`, or fix them later with
`edit_midi_notes` (legato / duration_beats on a selection; no re-sending).
Audio regions from a local file: `attach_audio {track_id, local_path,
audio_info, start_beats}` or N hits with `set_track_clips` — `audio_info`
(sample_rate, frame_count, channels, bits_per_sample, bytes, data_offset) is
read from the file header locally. `attach_audio` REPLACES the track's primary
region (it does not stack); use `set_track_clips` for several regions — it
REPLACES the track's clips, an earlier `attach_audio` included. Cut one long
stem into sections with `audio_ref.source_offset_samples` per clip (no file
per region). Keep every file at one sample rate: the project runs at it. The download then
returns `place_local_files`: `cp` commands that drop each file into the
unzipped bundle — run EVERY one after unzipping, exactly as given, for local
samples AND local audio regions, or those tracks open empty. A `replay`
track with `audio_source: "place_local_files"` or a "NOT bundled" warning is
action-required, not informational. Local paths are
not limited by plan. Full recipe: [references/local-samples.md](references/local-samples.md).

Upload ONLY when the server must read the audio (separation, transcription,
cover, conversion, bounce) or the file is not on this machine (a phone):
`doseedo_get_upload_url` → `curl -X PUT` → `doseedo_add_audio_to_session
{audio_key}` → sha256 → `load_quick_sampler_sample {sample_path: "<sha256>"}`.
Audio stored in a session stays lossless (WAV/AIFF/FLAC) only on Studio; below
Studio send Opus (`audio/ogg`) — or use the local-path ops above.

### Plugins, live vs offline, bounce

- Plugins insert BY NAME: `add_device {channel_id, device: {name: "Channel EQ"}}`
  — no AU codes. `doseedo_list_plugins` shows the stock palette and, when the
  desktop is connected, what is installed on the user's Mac.
- `doseedo_desktop_status`: `live_edits` + `live_edits_reason` answer "will
  my edit land live?" (the same block is on `doseedo_list_plugins` and
  `get_session.sync`) — relay `live_edits_reason` to the user. With
  `apply_mode: "reopen"` Dø Desktop saves the project (the user's unsaved work
  included), backs it up (`~/Music/Logic/Dø Desktop Backups/`), closes it,
  writes the edits and reopens it, ~10–20 s — so send each change as ONE
  `doseedo_edit_session` batch and tell the user the project will close and
  reopen. `sync.last_apply` says what landed (`applied`, `skipped`) or why it
  waits (`logic_control: "needs_permission"` = the user clicks Allow in Dø
  Desktop once; a cancelled save = they press Try again). The user can Undo
  the last apply from the app. Otherwise edits persist and land in the next
  download or open. Download never needs the desktop. When
  it is not connected the result carries `guidance`: the macOS app's
  download page, whether the user's plan includes it (Pro and up, else a
  one-time licence), how to pair it (install → Sign in → keep it running with
  Logic open), and what works without it. Relay that — **never drive the
  user's screen** (no clicking in Logic, no GUI scripting) as a substitute;
  hand over the downloaded project instead.
- Housekeeping: `doseedo_list_sessions {limit, offset, name_contains}` pages
  (read `next_offset`); `doseedo_delete_sessions` soft-deletes by ids or
  filters — it is a DRY RUN unless `confirm: true`: show the user the
  matched count first, delete only after they agree.
  `replay.deferred` lists ops the offline build could not synthesize —
  rebuild those with a supported op or accept that they apply on the desktop; don't
  re-export blindly.
- `doseedo_bounce_session` renders audio tracks headless on the user's Mac
  (placed regions + third-party plug-ins; Logic's own plug-ins and instrument
  tracks only render inside Logic — `plugins_not_rendered` names them) → poll
  `doseedo_wait_task kind="bounce"`. Save each stem under its `filename` (its
  `format` may be `opus`). From the shell: `doo bounce --session-id <id>`.
- `add_device` puts Logic's stock effects into the project; a third-party
  plug-in by name is reported in `sync.last_apply.skipped` — tell the user to
  insert it in Logic.

## Rules

1. Read the ops reference once, batch every op into one edit call, verify
   from `replay`, hand over the path. Four calls, not forty.
2. Never pass a local path where the SERVER must read the file, and never
   upload a file the server doesn't need (see the sample law above).
3. Don't guess ids, units or op names — they are in `get_session` and the
   ops reference. An op the catalog doesn't list doesn't exist.
4. Say what actually landed. `replay` and `warnings` are the truth; "the
   call returned 200" is not.
5. **A part in a key / at the session tempo is YOUR MIDI.** `tempo_bpm`,
   `time_signature` and (when known) `key_signature` come from `get_session`;
   with no key, `doo analyze-song` a pitched stem or bounce for it — never
   guess or ask — and set it with the `set_key_signature {tonic, mode}` op
   where the ops reference lists it.
   Write the notes yourself and place them with `set_midi_notes` on an
   instrument track; to hear them as AI audio, `doo render-midi --session-id
   <sid> --track-id <t_…> --instrument <id> --bpm <tempo>` (or `--notes`; see
   doseedo-audio). Prompt generation cannot hit a key.
6. Live editing covers Logic Pro today. Building, reading and downloading
   cover Logic Pro and Ableton Live; for other DAWs, build for Logic and use
   doseedo-convert.
7. **Respect the key's policy.** A `403 code=read_only_key` means the
   connected key is read-only (`read:sessions`); `forbidden_group` means it
   may not touch that op category (`ops:<group>` scopes). Don't retry — tell
   the user which scope the key needs (`write:sessions`, or `ops:mixer` etc.)
   and where to mint it (https://doseedo.com/settings/api-keys).
8. **No undo group per batch.** The desktop applies stored ops one at a time;
   a mid-batch failure leaves the earlier ops applied. Prefer one well-formed
   atomic batch over many small calls, and verify from `replay`.
9. **Errors are one JSON shape** — `{error, code, retryable, plane, next,
   request_id}`. Act on `next`: `service_unavailable` / `timeout` = wait 30 s,
   retry ONCE, then tell the user which doseedo service (`plane`) is down;
   never loop. `410 session_deleted` = stop using that id. Never poll a
   session for changes (`/edits` reads are rate-limited): `get_session` is
   the read.

Op groups and the recipe list: [references/session-ops.md](references/session-ops.md).
