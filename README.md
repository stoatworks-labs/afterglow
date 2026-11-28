# Afterglow

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. In Resolume it has **only had its
> preset menu checked** (Arena 7.29 on macOS), which sets values and reads them back rather
> than looking at the picture. The OpenFX build has rendered as a tool on Resolve's Fusion
> page (from v0.1.5, which fixed every render failing there) and nowhere else, and both the
> macOS universal bundle and the Windows x64 DLL build in CI. Beyond that it's only been
> compiled, rendered and measured offline, by a harness that drives the plugin class itself in
> a headless GL context:
> the shipped GLSL agrees with an independent C++ version of the same maths in **365,696
> comparisons with zero disagreements**, and footage that isn't moving comes out byte-for-byte
> as it went in. More under [Status](#status). Check it in your own rig before you trust it in
> a show.

Afterglow keeps the last few dozen frames and lays them back over the picture, each
one further gone than the one in front of it. It's an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue, and an OpenFX plugin for
DaVinci Resolve, Vegas, Nuke and Natron.

It works as a **queue**. Every frame goes in, the whole queue comes back out over
the picture, and each frame in it is dimmer, coarser, more crushed, further drifted
and further round the colour wheel than the one in front of it, until it reaches the
end and drops off. That makes it neither a blur nor a feedback loop, and there's a
section further down on why.

The [project page](https://stoatworks-labs.com/software/afterglow/) has the downloads, the [user guide](https://stoatworks-labs.com/software/afterglow/guide/), the video and the [browser demo](https://afterglow-demo.stoatworks-labs.com/).

![A trail of discrete ghosts behind a moving disc, over a static card that is untouched](docs/trail.png)

*The harness's own moving test card rather than footage. Note what **hasn't**
happened: the colour bars, the ramp and the checkerboard aren't moving, so they come
out of the effect exactly as they went in.*

[![Afterglow — frame trails that decay as they age, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=SNWJKGV-dAU)

*[Watch it](https://www.youtube.com/watch?v=SNWJKGV-dAU) (55 seconds): four, twelve and thirty-two frames of discrete ghosts, Hold spreading a dozen across two seconds and Decay shaping the fall-off, the four blend modes, Pixelate coarsening each ghost with its age, Warp boiling and then swelling, Drift, Zoom and Spin carrying the trail away, Hue Shift, Bleach and Halation, and Background and Mix back to the clip. Crush doesn't get a moment of its own, because on real footage it barely moves a pixel (see the user guide). Rendered by the plugin's own harness over Resolume's bundled demo clips rather than captured from Resolume.*

<!-- downloads:start -->

## Download

**[v0.1.5](https://github.com/stoatworks-labs/afterglow/releases/tag/v0.1.5)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`afterglow-0.1.5-macos-universal.dmg`](https://github.com/stoatworks-labs/afterglow/releases/download/v0.1.5/afterglow-0.1.5-macos-universal.dmg) | 239 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`afterglow-macos-universal.zip`](https://github.com/stoatworks-labs/afterglow/releases/latest/download/afterglow-macos-universal.zip) | 201 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`afterglow-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/afterglow/releases/latest/download/afterglow-ofx-macos-universal.zip) | 264 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`afterglow-0.1.5-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/afterglow/releases/download/v0.1.5/afterglow-0.1.5-windows-x86_64-setup.exe) | 227 KB |
| x64 · .zip archive | [`afterglow-windows-x86_64.zip`](https://github.com/stoatworks-labs/afterglow/releases/latest/download/afterglow-windows-x86_64.zip) | 121 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`afterglow-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/afterglow/releases/latest/download/afterglow-ofx-windows-x86_64.zip) | 75 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`afterglow-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/afterglow/releases/latest/download/afterglow-ofx-linux-x86_64.zip) | 725 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/afterglow/releases](https://github.com/stoatworks-labs/afterglow/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What it does

**The trail.** Frames sets how many pictures are in the queue, from 4 to 32.
Hold sets how many host frames each one covers, so a dozen ghosts can span two
seconds. Decay shapes how the weight falls away along the trail: low and it
hangs on and drops late, high and only the last few frames read at all. Blend
decides how they combine: a weighted average, added, screened, or the
brightest of them.

From v0.1.6 a frame is a new moment on the host's clock, not a draw. Resolume
draws each instant more than once (the preview, the output, the thumbnails),
and before v0.1.6 every one of those draws went into the queue as another copy
of the same frame, so under Resolume the trail held every frame twice and
lasted half as long as Frames said. Now a draw at the same host time, to within
half a millisecond, still draws but doesn't move the queue on. More than eight
of those in a row is taken as a stopped clock, and then every draw counts
again, as before.

**The decay.** This is the part that makes it more than an echo. Every control below
describes what has happened to a frame by the time it reaches the *end* of the
queue, and each frame gets that much of it in proportion to its own age:

- **Crush**: the bit depth collapsing, 8 bits down to 1 by the end of the
  queue. It's the quietest control here, because the most-crushed ghosts are
  also the faintest, so on real footage it's a texture rather than a look.
- **Pixelate**: the grid coarsening, down to six cells across the frame.
- **Warp**: a boiling noise field pulling the picture apart, with its own
  scale and speed.
- **Drift**, **Direction**, **Zoom**, **Spin**: where the ghost has travelled
  to, and what it's done on the way.
- **Hue Shift**: how far round the wheel the colour has gone. Half a turn is
  the complement, which is where the trail stops reading as the same picture
  and starts reading as a second one.
- **Bleach**: the saturation draining out.

**Halation.** Highlights spilling off the ghosts, warm by default because that's
the colour a real halation ring is: red light scattering back off the film base,
the emulsion having already stopped the blue. It's weighted to peak in the
*middle* of the queue, since the newest frame hasn't aged into anything yet and
the oldest isn't there any more.

![The same card in Ghosts mode with the bit depth, grid, drift and zoom turned up](docs/decay.png)

*The same card with **Background → Ghosts**, which leaves the live frame out of
the queue: what's left is the decay on its own, which is how it's meant to be
set. Crush, Pixelate, Drift and Zoom are all up.*

**Eight factory presets**: Clean Echo, Slow Burn, Datamosh, Undertow, Spin
Cycle, Bad Tape, Phosphor, Ghost Print.

**Resolume's own preset menu** (the dropdown at the top of the effect's panel)
has twelve from v0.1.6: the eight above, which also set the Preset control so
the two agree, plus four the control doesn't have. **Long Smear** is the
longest queue, thirty-two frames, falling away late; **Rainbow Trail** turns
each ghost further round the colour wheel, with no bleach or halation to dull
it; **Ghosts Only** is the trail on black with the live frame left out, the
brightest ghost winning; **Pixel Drift** coarsens, crushes and drifts each ghost
with its age, added. There's nothing to install: the first time Arena or Avenue
loads Afterglow, it writes them into `Documents/Resolume Arena/Presets/Video
Effects/SW Afterglow/` (Avenue's own folder in Avenue) before Resolume reads
that folder. Loaded anywhere but Resolume, it writes nothing. They leave
Resolution, Mix and Arena's Opacity alone. Afterglow only replaces a preset it
wrote and you haven't changed: edit one and yours stays, delete one and it stays
gone. Delete the folder to get them all back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## The one thing worth knowing

**A picture that isn't moving comes out untouched.** Twelve copies of the same
frame average to that frame, exactly, whatever the queue length or the falloff
curve, so you can leave the effect switched on for a whole show and it only
does something when something moves. The per-slot weights are built to
guarantee that, and `agtest --still` fails the build if it ever stops being true.

Screen is the exception, on purpose. It lifts wherever the ghosts actually
differ, which is the reason to choose it, and it's checked for never
*darkening*.

## Why a queue and not a feedback buffer

The obvious way to build this is recursive: keep one buffer, blend each new
frame into it, show the result. One texture instead of thirty-two, and it makes
a pretty similar trail, since an exponential falloff is exactly what a recursive
blend produces.

What it can't do is make an old frame look *older*. Fold the frames together and every
degradation compounds on the accumulator instead of on the frame it belongs to:
yesterday's crush gets crushed again today, the drift integrates into a smear,
and there is no way back to the picture. Keeping the frames separately costs
memory and buys the thing the effect is actually for.

## Install

**Resolume (FFGL).** Drop `Afterglow.bundle` (macOS) or `Afterglow.dll`
(Windows) into Resolume's extra effects folder and restart:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
         ~/Documents/Resolume Avenue/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

**Resolve, Vegas, Nuke, Natron (OpenFX).** Copy `Afterglow.ofx.bundle` into the
standard OpenFX folder and restart the host:

```
macOS    /Library/OFX/Plugins/
Windows  C:\Program Files\Common Files\OFX\Plugins\
Linux    /usr/OFX/Plugins/
```

The two builds share their controls, their conversions and their whole decay
model, so a look set up in one reads the same in the other. They differ in
one place only, and it's documented in [AGENTS.md](AGENTS.md): the FFGL
build *remembers* the last N frames, because that's all FFGL offers, while the
OpenFX build *fetches* frame `t − k` from the clip. The OpenFX side is
therefore exact and deterministic where the FFGL side is merely faithful.

**Resolve's Fusion page reports the frame rate on the effect but not on its clips.**
The first OpenFX builds read a clip's rate, which Fusion leaves out, and failed
every render there. Now Afterglow asks the output clip, the source clip and then the
effect, so in Fusion Warp Speed runs at the timeline's own rate (checked at 24 and
25 fps). It assumes 24 fps, Resolve's default timeline rate, only where a host
reports no rate at all.

## Build

```bash
git clone --recursive https://github.com/stoatworks-labs/afterglow
cd afterglow
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build     # straight into Resolume's plugin folder, on macOS
```

macOS builds universal (arm64 + x86_64) by default. Add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster development build, and
`-DBUILD_OFX=OFF` to skip the OpenFX target.

A bundle you build yourself is unsigned, which is fine locally, since quarantine
only applies to files that arrive from a browser.

## Memory

The queue is the memory cost, and it's the one number worth knowing before a
big show. Frames × the picture × 4 bytes, divided by the square of the
Resolution divisor:

| | 1080p | 1440p | 4K |
| --- | --- | --- | --- |
| 12 frames, Full | 100 MB | 177 MB | 398 MB |
| 32 frames, Full | 265 MB | 472 MB | 1061 MB |
| 32 frames, Half | 66 MB | 118 MB | 265 MB |
| 32 frames, Quarter | 17 MB | 30 MB | 66 MB |

Resolution defaults to **Full**, because the ghosts are most of what you see on
a static shot and a reduced queue softens it. The live frame is always read at
full resolution whatever Resolution says, so dropping it costs sharpness in the
trail and nowhere else.

## Status

Verified by measurement on an M4 Max, macOS 26.4:

| Check | Result |
| --- | --- |
| A still picture is not touched | Blend, Add and Lighten: **0/255 deviation**. Screen: never darker. |
| GLSL decay vs C++ decay | 15 cases × 4 aspect ratios × 2 noise scales × 2 phases × 127 points — **365,696 comparisons, 0 disagreements** |
| No dead controls | all **23** parameters measurably change the picture |
| Factory presets | all 8, against all 3 host behaviours, in both builds |
| The same instant drawn three times | 40 frames drawn once and the same 40 drawn three times each: **the same picture to the byte**, with Hold at 1 frame a slot and at 5 (`agtest --repeat 3`) |
| Resolume's preset menu matches the Preset control | `tools/arena_presets_table.py --check`, and the preset kit's `build . --check` on the compiled-in XML |
| Browser demo | its GLSL is this repo's, character for character; its ported maths agrees to 1.8e-7 |
| macOS binary | universal (`x86_64 arm64`), exports `plugMain` |
| Windows x64 | builds green in CI, plus the OpenFX bundle and the NSIS installer |
| OpenFX bundle | loads and renders through `ofxprobe`, exports `_OfxGetPlugin`, ad-hoc signs |
| Linux x64 | the OpenFX bundle builds in AlmaLinux 8 and `dlopen`s on Rocky 8, the distro Resolve supports |
| Render cost | 0.66 ms/frame at 1080p, 2.6 ms at 4K with the defaults; 1.5 ms and 5.9 ms with 32 frames at Full |

Run it yourself with `tools/verify.sh`.

**Checked in Resolume:** only the preset menu. In Resolume Arena 7.29 on macOS
every preset is listed, and applying each one gives exactly the values it asks
for (`arena_presets.py check`). That check sets values and reads them back.

**Not yet done:** how the trail looks in Resolume is unchecked, and the repeat
fix above is checked in the harness, not there; in Resolve only run as a Fusion
tool (from v0.1.5, which fixed every render failing there), never on its other
pages; and the browser demo has never been watched running, only proved to be running this
repo's shaders and maths. The Linux OpenFX bundle *is* built: it comes out of an
`almalinux:8` container for the glibc 2.28 floor Resolve's supported Rocky 8
needs, a second job `dlopen`s the shipped `.ofx` in `rockylinux:8` and calls the
entry points a host calls first, and the zip is in the download block above. That's
a build and a load, not a render, and no OFX host has opened it on Linux (the
Fusion renders were on macOS). See [AGENTS.md](AGENTS.md) for the full list of
what is assumed rather than measured, and for the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
