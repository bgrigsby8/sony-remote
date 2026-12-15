# Model brad-grigsby:sony-remote:camera

A `rdk:component:camera` for a Sony body on wired USB, driven by the Sony Camera
Remote SDK. Live-view streaming, full-resolution RAW capture saved direct to the
host, absolute focus control, and exposure settings in machine config.

Developed against the **A7R V (ILCE-7RM5)**; other CrSDK-supported bodies should
work, but only the A7R V is verified.

## Configuration

```json
{
  "serial": "",
  "crsdk_archive": "/home/viam/CrSDK_v2.02.00_Linux64PC.zip",
  "capture_dir": "/tmp/sony-remote",
  "strict_capture_names": true,
  "live_view_max_fps": 10,
  "connect_timeout_s": 10,
  "capture_timeout_s": 15,
  "autofocus_timeout_s": 5,
  "focus_tolerance": 2,
  "binding": "native",
  "apply_on_connect": {
    "shutter_type": "mechanical",
    "aperture": "f/11",
    "shutter_speed": "1/160",
    "iso": 100,
    "white_balance": "flash",
    "file_format": "raw"
  }
}
```

### Attributes

Every attribute is optional.

| Name | Type | Default | Description |
|---|---|---|---|
| `serial` | string | — | Which body to claim. Required if more than one Sony camera is on USB; with two cameras and no `serial`, the component refuses to connect and says so in `get_status.last_error` rather than picking one at random. Matched exactly or as a suffix. |
| `crsdk_archive` | string | — | Path to the Camera Remote SDK zip downloaded from Sony (or an extracted copy). On configure, the module installs the SDK's runtime libraries from it into `/opt/sony-crsdk` if they aren't there yet, then never touches it again — the attribute can stay in the config. Sony's licence keeps these libraries out of the module itself; this automates the one manual install step (see the README's "Machine setup"). |
| `capture_dir` | string | `/tmp/sony-remote` | Where the SDK writes stills. Created if missing. **Must be exclusive to this module** — nothing else should write here (see below). The module never deletes from here on its own. `~` is expanded. |
| `retention_max_files` | number | — | **Ignored.** Kept only so old configs still load (a warning is logged). The module used to delete its oldest stills beyond this count, which removed RAWs that had not uploaded yet. Captures now stay until `delete` or `cleanup` with `force: true` removes them. |
| `strict_capture_names` | boolean | `true` | Only accept a new file as the capture if it is named the way Sony bodies name stills, `DSCnnnnn.<ext>` (an AdobeRGB body's `_DSC` prefix included), on top of the always-on check that its extension matches the current `file_format`. Set `false` only for a body configured with a custom file-name prefix. |
| `live_view_max_fps` | number | `10` | Ceiling on how often live view is actually fetched from the camera. `get_images` calls inside the interval return the cached frame without a USB round trip. |
| `connect_timeout_s` | number | `10` | Per-attempt connection timeout. Failures retry forever with capped exponential backoff. |
| `capture_timeout_s` | number | `15` | How long `capture` waits for the still to reach `capture_dir`. A ceiling, not a delay — capture returns as soon as the file lands. |
| `autofocus_timeout_s` | number | `5` | How long `autofocus_once` waits for focus lock before giving up and releasing the half-press. |
| `focus_tolerance` | number | `2` | How far, in raw SDK units, a focus read-back may differ from the target and still count as landed. Overridable per call. |
| `binding` | string | `"native"` | `"native"` drives a real camera through the `_crsdk` extension. `"fake"` drives a simulated A7R V that writes synthetic files — for bring-up before hardware arrives. A `"fake"` component logs a warning on every configure. |
| `apply_on_connect` | object | `{"shutter_type": "mechanical"}` | Settings pushed to the body on every connect, including after a reconnect. Keys are the same as `set_settings` (below). Unknown keys are rejected at config-validation time. |
| `focus_emulation` | string | `"auto"` | `"auto"`: when the body never reports an absolute focus position (the ILCE-7RM5 over USB doesn't, with any lens — verified against Sony's own RemoteCli), rebuild it over the relative near/far drive: home into the near stop, count nudges. `"off"` disables the emulation and focus-position commands fail with `[unsupported_value]`. |
| `emulated_step_size` | number | `3` | Near/far magnitude (1–7) used for every emulated nudge. One position unit = one nudge of this size, so changing it invalidates stored focus tables. |
| `emulated_travel_nudges` | number | `150` | Homing budget and position ceiling: this many nudges must cross the lens's full travel with margin. Calibrate per lens with `focus_near_far`. |
| `emulated_nudge_interval_s` | number | `0.03` | Pause after each nudge, letting the drive settle. |
| `focus_on_connect` | number | — | Drive focus to this position on every connect, including reconnects after a camera power cycle (which can physically move a power-zoom lens). With emulated focus this homes first. For a rig whose stations share one focus plane, this single number replaces all other focus handling; a failure is recorded in `apply_errors`, never fatal. |
| `focus_method` | string | `"auto"` | `"auto"`: the body's own absolute focus if it reports one, else the near/far emulation (the behaviour before this attribute existed). `"movie"`: closed loop on the lens's real position, read from the movie-mode follow-focus channel — see [Movie-mode focus](#movie-mode-focus). `"nudge"`: always the emulation. |
| `movie_focus_fallback` | string | `"nudge"` | What `"movie"` does when movie mode can't run (no follow-focus channel, a mode switch that won't take): `"nudge"` switches to the emulation until the next connect or `home_focus`, keeping positions in follow-focus units; `"none"` fails the focus command. `"nudge"` is invalid with `focus_emulation: "off"`. |
| `movie_focus_tolerance` | number | `400` | How close, in follow-focus units (0–65535), the read-back must land. The smallest nudge that moves the FE PZ 16-35 (size 2) is ~380 units and the closed loop stops within half of one, so a window much narrower than that can miss by a little. Overridable per call. |
| `movie_focus_accept_tolerance` | number | per zoom: 1000 at 16mm, 2 × tolerance at 35mm | Near-miss window, in follow-focus units. A read-back outside `movie_focus_tolerance` but within this returns `ok: true` with `near_miss: true` and a `warning`, so the caller can shoot and flag the frame. Unset: with the built-in `movie_nudge_units_by_zoom` tables, a per-zoom default — 1000 at 16mm (a size-2 nudge there is ~1700 units, so the closest reachable position can be ~850 off), 2 × tolerance at 35mm, the nearest end outside that range and a log-linear blend between, never below 2 × tolerance; otherwise (own tables, or no focal length) 2 × the tolerance in force. All provisional until the sharpness test (CONSULT-2297 Step 1.3). Never narrower than the tolerance. Precedence: per call (`accept_tolerance`) > this attribute > per-zoom default > 2 × tolerance. |
| `movie_mode_timeout_s` | number | `5` | Longest wait for a stills↔movie switch, and for the lens to start publishing its position. |
| `movie_nudge_units` | list | `[0, 382, 693, 2329, 6470, 18893, 40000]` | Follow-focus units one nudge of each size 1–7 moves the lens: the closed loop sends the largest size that won't overshoot. Defaults measured on the FE PZ 16-35 (2026-10-27). Size 1 doesn't move that lens, and a size listed as `0` is never used. Measure another lens with `focus_near_far` followed by two `get_focus_position` calls (the first is stale; see [Movie-mode focus](#movie-mode-focus)). |
| `movie_nudge_units_by_zoom` | object | `{"16": [0, 1690, 4160, 10980, 30409, 88797, 188000], "35": [0, 354, 995, 2878, 6470, 18893, 40000]}` | Per-focal-length versions of `movie_nudge_units` (keys in mm). On the FE PZ 16-35 a nudge moves focus ~4-6× further at 16mm than at 35mm (CONSULT-2297), so each move picks the table for the lens's current focal length: the calibrated one, the nearest end outside the calibrated range, or a log-linear blend between two. Defaults measured on the rig 2026-11-05 for sizes 2-4; at 16mm sizes 5-7 are extrapolated (35mm × 4.7). Used whenever the lens reports a focal length; `{}` turns it off. A config that sets its own `movie_nudge_units` and not this gets no per-zoom tables. |
| `movie_max_nudge_size` | number | `6` | Largest nudge size the closed loop sends. Size 7 can run the lens for seconds, into a stop. |
| `movie_read_timeout_s` | number | `4` | After a nudge, how long a read waits for the body to publish the move. |
| `movie_read_stable_s` | number | `1` | How long the published position must hold still before it is trusted (a long move publishes intermediate positions). |
| `movie_units_per_nudge` | number | `2100` | Follow-focus units per nudge of `emulated_step_size`, used only to convert positions under the nudge fallback. |
| `movie_max_nudges` | number | `60` | Nudge budget for one closed-loop move before it reports `ok: false`. |

`apply_on_connect` values are validated all the way down to their raw SDK
encoding when the machine config is saved, so a mistyped aperture is a config
error rather than a surprise in a shot nobody looks at until it's on a product
page. A value the *camera* rejects (it can only know at connect time) is logged
and reported in `get_status.apply_errors`, but does not stop the component
working.

**`shutter_type` defaults to `"mechanical"`** with or without an
`apply_on_connect` block: the rig fires a strobe and this body's electronic
shutter reads the sensor progressively, so a flash would light only part of the
frame. Set `"shutter_type": "auto"` to opt out.

**`capture_dir` must be exclusive to this module.** Do not point another
component's output (for example `color-correction`'s `output_dir`) at the same
directory, and do not drop files into it by hand while the rig is shooting. The
SDK writes the still into this directory on its own schedule, and on some
bodies it reports completion without naming the file, so `capture` has to work
out which new file is the shot. It only ever considers files whose extension the
current `file_format` can produce and (with `strict_capture_names`) whose name is
the camera's own `DSCnnnnn.<ext>`; if more than one candidate still appears for a
shot it takes the newest and logs a warning naming them all. Retention likewise
only deletes files this module itself wrote. Those guards are the safety net,
not the design: a directory shared with another writer means a warning on every
ambiguous shot and a directory that fills with files nobody prunes. Give each
writer its own directory.
| `zoom_tolerance_mm` | number | `0` | How far a `set_zoom` read-back may be from the target and still count as landed. `0` means exactly on a reportable position, which the closed loop reaches in 1-3 passes on the FE PZ 16-35. |
| `zoom_timeout_s` | number | `20` | Ceiling on one `set_zoom` (or `zoom_on_connect`). |
| `zoom_max_drive_s` | number | `10` | Watchdog for an open-ended `zoom_drive` (no `duration_s`): the lens is stopped this long after the last drive command if nothing stops it first. |
| `zoom_on_connect` | number | — | Drive zoom to this focal length (mm) on every connect, before `focus_on_connect` (zooming can move a PZ lens's focus group). A failure is recorded in `apply_errors`, never fatal. |

### Settings vocabulary

Used by `apply_on_connect`, `set_settings` and returned by `get_settings`.

| Key | Accepts | Examples |
|---|---|---|
| `aperture` | An f-number, with or without the `f/` | `"f/11"`, `"11"`, `11`, `1.8` |
| `shutter_speed` | A fraction, a number of seconds, or bulb | `"1/160"`, `"1/8000"`, `"2\""`, `"30s"`, `"bulb"` |
| `iso` | A number or `"auto"` | `100`, `"400"`, `"auto"` |
| `white_balance` | `auto`/`awb`, `daylight`/`sun`, `shade`, `cloudy`, `incandescent`/`tungsten`, `fluorescent`, `flash`/`strobe`, `underwater`, `color_temp`, `custom1` | `"flash"` |
| `shutter_type` | `auto`, `mechanical`/`mech`, `electronic`/`silent` | `"mechanical"` |
| `file_format` | `raw`, `raw+jpeg`, `jpeg`, `raw+heif`, `heif` | `"raw"` |
| `raw_file_type` | `uncompressed`, `compressed`/`lossy`, `lossless`, `lossless_l`, `lossless_m`, `lossless_s`, `compressed_hq` | `"lossless_l"` |

`raw_file_type` is the body's **RAW File Type** menu: how the RAW is packed,
and so how big each still is. It matters for speed because stills are saved
straight to the host, and a capture does not return until the file has
arrived — a smaller RAW is a shorter capture. On the A7R V, `uncompressed` is
about 120 MB a frame; `lossless_l` keeps all 61 MP and every bit of the image
at roughly half that; `lossless_m` and `lossless_s` are also lossless but
record fewer pixels (26 and 15 MP); `compressed` is Sony's lossy packing at
full resolution. Which types exist depends on the body (the A7R V has the
three sized lossless types, older bodies a single `lossless`), so a type the
camera doesn't have is refused with the list it does. Leave the key out to
keep whatever the camera's menu is set to. After changing it, take one shot
and check that whatever develops the RAW downstream still reads it: Sony's
lossless-compressed ARW needs a recent LibRaw.

Anything the *lens or body* won't accept produces an `[unsupported_value]` error
that lists what the camera says it does accept, in this same vocabulary — the
aperture range depends on the mounted lens, so the camera is the authority, not a
table.

## DoCommand

Two invocation styles work everywhere:

```json
{"set_focus_position": {"position": 1234}}
{"command": "set_focus_position", "position": 1234}
```

Compatibility commands answer **nested under the command name** (matching the
`ptp` model, which is what `color-correction` reads). New commands answer
**flat**, in the shapes below.

### `capture`

Fire the shutter; return once the full-resolution file is on the host.

```json
{"capture": {}}
```

Options: `timeout_s` overrides `capture_timeout_s` for this shot. `ptp`'s
`{"af": true}` is accepted and ignored — this camera's focus comes from stored
calibration, not from AF at capture time. Use `autofocus_once` during
calibration.

```json
{"capture": {
  "path": "/tmp/sony-remote/DSC00042.ARW",
  "saved_to": "/tmp/sony-remote/DSC00042.ARW",
  "name": "DSC00042.ARW",
  "mime_type": "application/octet-stream",
  "size": 87421952,
  "paths": ["/tmp/sony-remote/DSC00042.ARW"],
  "capture_count": 42,
  "duration_s": 1.83,
  "focus_position": 1180,
  "settings": {"aperture": "f/11", "shutter_speed": "1/160", "iso": 100,
               "white_balance": "flash", "shutter_type": "mechanical",
               "file_format": "raw"}
}}
```

`path` and `saved_to` are the same host path — direct-to-host means there's no
separate on-camera location. In `raw+jpeg`, `paths` holds both files and `path`
is the RAW. Every capture also writes this same information to the log, which is
the audit trail when someone questions an image.

### `trigger` / `download` / `download_all` / `list_files` / `delete` / `cleanup` / `summary`

`ptp` compatibility. See the table in [README.md](README.md#compatibility-with-ptp)
for how each differs on a direct-to-host camera. Response shapes are identical to
`ptp`'s, with one difference: `cleanup` deletes only when called with
`{"cleanup": {"force": true}}`. Without `force` it reports what it would remove
and deletes nothing, because it cannot tell whether a file has been uploaded.

### `get_focus_position`

```json
{"get_focus_position": {}}   ->  {"position": 1180, "units": "sdk_raw"}
```

The raw integer the SDK reports. **No unit conversion, deliberately** — the SDK
does not document a physical unit, and inventing one would be a precision we
don't have. Calibration stores whatever integer the camera reported at a station
and plays it back.

On bodies that never report an absolute position (the ILCE-7RM5 over USB),
`units` is `"emulated_nudges"` instead: the position is a count of near/far
nudges from the lens's near stop, maintained by the module (see the
`focus_emulation` attributes). The first focus operation after a connect,
autofocus, or manual nudge **homes automatically** — it drives the lens hard
into the near stop and calls that zero, which takes
`emulated_travel_nudges × emulated_nudge_interval_s` seconds. Calibration works
exactly as before: store the integer, play it back.

With `focus_method: "movie"`, `units` is `"follow_focus"` and the position is
**read from the lens**, not counted: 0 at the near stop, 65535 at the far stop.
Each read costs two mode switches (about 4s on the A7R V); see
[Movie-mode focus](#movie-mode-focus).

### Movie-mode focus

The ILCE-7RM5 does report where its lens is focused — `FollowFocusPositionCurrentValue`
— but **only in movie mode**. In stills mode the value freezes at whatever it
read last in movie mode. With `focus_method: "movie"` every focus command:

1. switches the body to the movie counterpart of its stills mode (M → Movie M,
   P → Movie P, …) and waits until the lens publishes its position;
2. reads it, and for `set_focus_position` nudges near/far in a closed loop until
   the read-back is within `movie_focus_tolerance` (each nudge is the largest
   size in `movie_nudge_units` that won't overshoot; an overshoot steps the
   size down). The table is picked for the lens's current focal length
   (`movie_nudge_units_by_zoom`): at 16mm a nudge moves focus ~4-6× as far
   as at 35mm (CONSULT-2297). It is still only the starting guess: every
   read-back updates how far each size really moves during that move. Once the lens is within
   half the smallest nudge (as measured), another would only land further
   away, so it stops there rather than hunting. If it still goes back and
   forth across the target, it stops at the closer of the two positions. A
   read-back outside the tolerance but inside `movie_focus_accept_tolerance`
   is a near miss (`ok: true` with a `warning`); further off is `ok: false`
   with where the lens actually is;
3. switches back to the stills mode it found.

**The read-back is late.** The body publishes a new position well after the
lens gets there (over a second, measured on the rig): a read straight after a
nudge, and the first read of a movie session after the lens moved in stills,
both return the old position. So after a nudge every read waits for the value
to change (`movie_read_timeout_s`) and then to hold still
(`movie_read_stable_s`). When the module doesn't know where the lens is (after
a stills nudge, autofocus, a zoom or a reconnect), the first read of a session
waits for the update too. Before this, the loop trusted the first two reads
that agreed, chased a position one nudge behind the lens, and hunted.
[`trace_focus_read`](#trace_focus_read) records the read-back over time, to
tune those waits.

Nothing is counted, so nothing homes, drifts, or needs re-homing after
autofocus, zoom or a reconnect: a hand on the focus ring shows up in the next
read. The cost is the round trip, about 4s per command on the A7R V.

Safety nets: a body found in movie mode at connect (a focus command
interrupted mid-way) is switched back to stills, and `capture` refuses to fire
— with an `[sdk_error]` naming the stills switch — while a failed switch-back
is outstanding. `get_status` reports `focus_method` (the backend actually in
use) and `focus_fallback_reason`.

When movie mode fails and `movie_focus_fallback` is `"nudge"`, the command
completes on the emulation instead, converting positions with
`movie_units_per_nudge` (results then carry `"method": "nudge_fallback"` and
`"estimated": true`). `home_focus` retries movie mode.

**The lens's AF/MF switch must be on AF** (set MF on the body). With the lens
switch on MF the body disables the near/far drive and silently ignores every
nudge; every command that nudges (movie, the emulation, `focus_near_far`) now
fails with a `[configuration]` error saying so instead.

### `set_focus_position`

```json
{"set_focus_position": {"position": 1180}}
{"set_focus_position": {"position": 1180, "tolerance": 5}}
```

Puts the lens in MF if it isn't already, drives focus, reads back, and retries
once if the read-back is further than `tolerance` from the target.

```json
{"position": 1181, "target": 1180, "tolerance": 2,
 "attempts": 1, "ok": true, "units": "sdk_raw"}
```

A second miss returns `"ok": false` with the position it did reach, rather than
retrying forever — whether that's good enough for a given station is the
caller's call.

Under `focus_method: "movie"`, `attempts` is the number of nudges and `ok` is
an honest read-back comparison — `false` means the lens really isn't there.
`stop_reason` says which exit ended the closed loop: `within_tolerance`,
`within_half_nudge` (closer than one more nudge could get), `hunting` (back
and forth across the target, or too many reversals; it ends at the closer of
the last two positions), `stalled` (four nudges in a row didn't move the read-back —
a lens against a stop, a hand on the ring), `at_stop` (stalled at 0 or 65535)
or `budget` (`movie_max_nudges` spent). On a miss, the warning log also lists
every nudge and the read-back after it:

```json
{"position": 30112, "target": 30000, "tolerance": 400, "accept_tolerance": 800,
 "miss": 112, "near_miss": false,
 "attempts": 9, "ok": true, "units": "follow_focus", "method": "movie",
 "stop_reason": "within_tolerance"}
```

`miss` is how far the read-back is from the target. A read-back outside
`tolerance` but within `accept_tolerance` (per call, else
`movie_focus_accept_tolerance`, else the per-zoom default — 1000 at 16mm —
else 2 × `tolerance`) comes back as
`"ok": true, "near_miss": true` plus a `warning` string, e.g.
`{"set_focus_position": {"position": 40000, "accept_tolerance": 1000}}`.

### `focus_near_far`

```json
{"focus_near_far": {"step": -3}}  ->  {"step": -3}
```

One raw relative focus nudge: sign is direction (negative = near), magnitude
1–7 is the step size. The bring-up and calibration primitive under emulated
focus — count how many `step: 7` nudges cross your lens's travel to size
`emulated_travel_nudges`. A manual nudge invalidates the emulated position
count until the next focus operation re-homes.

### `trace_focus_read`

```json
{"trace_focus_read": {"step": 4, "duration_s": 6}}
->  {"step": 4, "duration_s": 6, "nudge_at_s": 0.0,
     "changes": [{"t_s": 0.0, "position": 33698},
                 {"t_s": 1.42, "position": 36027}]}
```

(The timing above is illustrative, not measured.) Diagnostic for movie-mode
focus: switches to movie mode, sends one nudge of
`step` (0 or absent: none), and records every change of the published
follow-focus position for `duration_s` (default 6, max 30), then switches back.
The delay between `nudge_at_s` and the first change is the read-back's lag,
and the spacing of later changes shows how a long move is published. That's
what `movie_read_timeout_s` and `movie_read_stable_s` should be set from. With
`step: 0` it shows how long the first read of a session stays stale. Moves
the lens and leaves it there.

### `home_focus`

```json
{"home_focus": {}}  ->  {"emulated": true, "position": 0, "units": "emulated_nudges"}
```

Re-zero emulated focus against the near stop. Sweep orchestration should call
this at sweep start so per-station positions stay honest; it is otherwise
called automatically by the first focus operation that needs it. On bodies
with native absolute focus it reports `{"emulated": false}` and does nothing.

Under `focus_method: "movie"` nothing needs zeroing: it reads the lens's real
position instead, without moving it, and gives movie mode another chance if an
earlier command fell back to the emulation —
`{"emulated": false, "method": "movie", "position": 30112, "units": "follow_focus"}`.

### `autofocus_once`

```json
{"autofocus_once": {}}  ->  {"position": 1204, "units": "sdk_raw", "acquired": true}
```

Under emulated focus, `position` comes back `null` and the stored count is
invalidated (AF moved the lens an unknown amount); the next focus operation
re-homes.

One-shot AF (half-press equivalent), then report where focus ended up. **For
calibration only**: run it once per station with the product in place, store the
resulting `position`, and drive focus from the stored value from then on.
`"acquired": false` means AF didn't lock — the reported position is wherever the
lens stopped.

### `get_settings` / `set_settings`

```json
{"get_settings": {}}
{"set_settings": {"iso": 400, "aperture": "f/8"}}
{"command": "set_settings", "settings": {"iso": 400}}
```

Both return the full settings block after the change. A setting this body doesn't
support is omitted from `get_settings` rather than failing the whole read.

### `get_status`

```json
{"get_status": {}}
```

```json
{"connected": true, "model": "ILCE-7RM5", "serial": "12345678",
 "battery_pct": 87, "lens": "FE 35mm F1.8",
 "capture_dir": "/tmp/sony-remote", "capture_count": 42,
 "connect_attempts": 1, "last_error": null, "apply_errors": []}
```

Works whether or not a camera is attached — `connected` reflects the truth and
`last_error` says why not. `model` and `serial` are the last-known values when
disconnected. `apply_errors` lists any `apply_on_connect` values the camera
refused.

### Zoom (power-zoom lenses)

The body refuses `ZoomPositionSetting` over USB, as it does focus, but it
reports the focal length (`ZoomDistance`), so absolute zoom is a closed loop
over the continuous zoom drive, in real millimetres. Nothing needs homing.
Any zoom movement invalidates emulated focus, and the next focus operation
re-homes.

```json
{"get_zoom": {}}
```
```json
{"focal_length_mm": 24.0, "min_mm": 16.0, "max_mm": 35.0, "step_mm": 0.1,
 "speed_range": [-8, 8], "drive_available": true, "driving": false,
 "zoom_type": "optical", "scale": 1.0,
 "bar": {"boxes": 1, "box": 0, "position_pct": 42}, "units": "mm"}
```

`drive_available: false` means no power-zoom lens (or the body is busy).
`step_mm` is what the body advertises. The FE PZ 16-35 actually reads back in
0.5mm steps.

```json
{"set_zoom": {"focal_length_mm": 24}}
{"set_zoom": {"mm": 24, "tolerance_mm": 0.5}}
```
```json
{"focal_length_mm": 24.0, "target_mm": 24.0, "tolerance_mm": 0.0,
 "passes": 2, "ok": true, "resolution_limited": false, "units": "mm"}
```

Drives toward the target at a speed scaled to the distance, stops, waits for
the lens to stop coasting, and corrects at halved speed after each overshoot.
A target outside the lens is clamped. A target between two reportable
positions (25.2mm on a lens that reads 25.0/25.5) ends with
`resolution_limited: true` on the closer one, rather than hunting. Like
`set_focus_position`, a miss is `ok: false`, not an error.

```json
{"zoom_drive": {"speed": 3, "duration_s": 0.5}}
{"zoom_drive": {"speed": -8}}
{"zoom_stop": {}}
```

The raw drive: `speed` > 0 is tele and < 0 is wide, magnitude up to
`speed_range` (clamped). With `duration_s` it moves, stops, and returns the
settled focal length. Without it the lens keeps moving until `zoom_stop`,
another drive, or the `zoom_max_drive_s` watchdog. That is the primitive for
press-and-hold jog buttons. At speed 8 the FE PZ 16-35 crosses its whole
range in about 1s.

```json
{"zoom_preset_save": {"slot": 1}}
{"zoom_preset_load": {"slot": 1}}
```

The body's own presets (`ZoomAndFocusPosition_Save/Load`) store zoom **and**
focus in the camera and survive its init. Loading takes up to ~2s to start
moving, and the answer reports the focal length after the lens settles.

### `set_property_raw` (diagnostic)

```json
{"set_property_raw": {"name": "zoom_operation", "value": -1, "value_type": "0x2002"}}
```

Writes a known property with an explicit value and declared `CrDataType`,
bypassing every encoding rule. This is for bring-up questions like "which
encoding does this body honour". It is how the zoom drive's wide direction
was found to need RemoteCli's `UInt16Array` declaration: declared as the
reported `Int8`, negative speeds are accepted and silently ignored.

### `capture_count`

```json
{"capture_count": {}}          ->  {"capture_count": 42, "source": "module"}
{"capture_count": {"set": 150000}}
```

Shutter actuations counted by this module, persisted in
`capture_dir/.sony-remote-state.json` so it survives restarts. It is **not** the
body's own lifetime count (CrSDK doesn't expose that); use `set` once to seed it
from the body's service-menu figure if you want the number to mean total shutter
life. Tracked because mechanical shutters wear out.

## Errors

Every failure is prefixed with a category a caller can branch on:
`[disconnected]`, `[timeout]`, `[unsupported_value]`, `[busy]`, `[configuration]`,
`[sdk_error]`. See [README.md](README.md#errors).

## Streaming

`get_images` returns a single `live_view` JPEG — the body's downsized viewfinder
frame, for a UI preview. It is not the capture path: a full-resolution RAW is far
too large to hand back over gRPC, which is why `capture` returns a file path
instead. When the camera is disconnected, `get_images` raises rather than
returning the last frame it saw.

`get_point_cloud` raises; `get_geometries` returns `[]` (the arm's frame system
owns where the camera is).
