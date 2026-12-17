# Vocal Recording in LMMS: Plan

Branch: `vocal-recording` in the fork <https://github.com/AlgoRen/lmms>.
Upstream: <https://github.com/LMMS/lmms> (base: `master`, Dec 2026, after 1.2.2).
Status of this document: draft written 2026-12-17. Nothing has been posted to LMMS yet.

## Goal in one sentence

Make it possible, and then pleasant, to record a vocal (a microphone) into an LMMS
Sample Track on Windows: pick your mic, press record, hear yourself, and get a clip that
lines up with the beat and is saved with the project.

## What already exists (research, Dec 2026)

You do **not** have to start from nothing. Recording has existed half-finished in LMMS for years.

| Piece | Where | State |
|---|---|---|
| Audio input from **SDL** driver | `src/core/audio/AudioSdl.cpp` (`sdlInputAudioCallback`) | In `master`, works; it opens the default mic whenever LMMS runs (see #7520) |
| Audio input from **JACK** driver | `src/core/audio/AudioJack.cpp`, PR [#7567](https://github.com/LMMS/lmms/pull/7567), [#7919](https://github.com/LMMS/lmms/pull/7919) | In `master` (JACK is rare on Windows) |
| Audio input from **PortAudio** driver (WASAPI / MME / DirectSound, later ASIO) | `src/core/audio/AudioPortAudio.cpp` | **Broken in `master`:** the setup dialog lets you pick an input device and the stream opens it, but `processCallback` ignores the `input` pointer and never sets `m_supportsCapture`. Mic audio is thrown away. Since the refactor in [#7444](https://github.com/LMMS/lmms/pull/7444). |
| Input buffer in the engine | `AudioEngine::pushInputFrames()`, `inputBuffer()`, `inputBufferFrames()` in `src/core/AudioEngine.cpp`, `include/AudioEngine.h` | In `master`; double buffer, not realtime-safe (it takes a mutex) |
| Record "play handle" that writes input into a clip | `src/core/SampleRecordHandle.cpp`, `include/SampleRecordHandle.h` | In `master`, but unreachable: the UI to arm clips for recording is commented out in `src/gui/clips/SampleClipView.cpp` |
| Record buttons in Song Editor | `src/gui/editors/SongEditor.cpp` (`record()`, `recordAccompany()`), `src/core/Song.cpp` | In `master`, enabled only when `audioDev()->supportsCapture()` |
| **Recording "stage one" (the UI to actually record)** | Branch `feature/recording-stage-one`, draft PR [#7786](https://github.com/LMMS/lmms/pull/7786) (continues [#5990](https://github.com/LMMS/lmms/pull/5990), [#3947](https://github.com/LMMS/lmms/pull/3947), original author Reflexe) | **Open draft, stalled.** Last commit Sep 2026; in Jun and Nov 2026 users asked about its status and got no reply. 17 files, +130/-95. |
| Real-time-safe input ring buffer | PR [#7903](https://github.com/LMMS/lmms/pull/7903) (targets the feature branch) | Open, changes requested, merge conflicts, last activity Dec 2025 |
| Saving recorded samples to a file | PR [#7627](https://github.com/LMMS/lmms/pull/7627) "sample exporter" (closes #7452) | Open, changes requested, last activity Jun 2025 |
| Standalone "AudioRecorder" tool plugin | PR [#8074](https://github.com/LMMS/lmms/pull/8074) | Open, Linux/ALSA only, separate approach; not reviewed |
| ASIO for Windows (low latency) | PR [#8238](https://github.com/LMMS/lmms/pull/8238), tracking issue [#1173](https://github.com/LMMS/lmms/issues/1173) | Open draft (licensing question) |
| Count-in before recording | PR [#3467](https://github.com/LMMS/lmms/pull/3467) | Open, very old |

Related issues and requests:
[#1297](https://github.com/LMMS/lmms/issues/1297) Audio Sample Recording ·
[#1471](https://github.com/LMMS/lmms/issues/1471) Better Sample Track support ·
[#6022](https://github.com/LMMS/lmms/issues/6022) Save recorded sample tracks as files ·
[#8027](https://github.com/LMMS/lmms/issues/8027) Multiple recording inputs + monitor (per-mixer-channel input, FL Studio style) ·
[#7520](https://github.com/LMMS/lmms/issues/7520) LMMS uses the microphone (Windows privacy icon always on) ·
[#5900](https://github.com/LMMS/lmms/issues/5900) Audio stream left open on Windows ·
[#3943](https://github.com/LMMS/lmms/issues/3943) Standalone sample recorder ·
[#5044](https://github.com/LMMS/lmms/issues/5044) Loop/live recorder.

People who know this area (from PRs): JohannesLorenz (drives #7786), steven-jaro (#7899, #7903),
szeli1 (#7627), michaelgregorius (JACK input #7919, PipeWire #8631), sakertooth (PortAudio refactor #7444),
messmerd (ASIO #8238, Qt6/MSVC builds).

## What is missing for recording vocals well

1. **Windows input through PortAudio** (the driver Windows users should use) does not reach the engine.
2. **A working record workflow** (arm a track, record, stop, see the clip) is only in the unmerged feature branch.
3. **Saving takes** as real WAV files next to the project (otherwise recordings live only in memory / the project file).
4. **Real-time safety** of the input path (avoid clicks and dropouts under load).
5. **Input monitoring**: hear your voice, ideally through the track's effects, with a toggle so you can turn it off.
6. **Latency compensation**: shift the recorded clip by the input + output latency so vocals line up with the beat.
7. **Input selection per track** (left/right channel of an interface, mono mic to stereo track).
8. **Quality-of-life**: count-in, punch-in/out using loop points, multiple takes, input level meter, mic open only when needed (#7520).

## Milestones

Estimates are for you working evenings with Claude's help, learning C++ and the codebase as you go.
LMMS reviews are done by volunteers and often take **weeks to months**; that waiting time is not included.

### M0: Build LMMS from source on Windows (this session)
- Install MSVC Build Tools, CMake/Ninja, vcpkg and Qt 6.8, then configure and build (see "Windows build steps" below).
- Done when: `lmms.exe` built from this branch launches.
- Effort: 1-3 hours, mostly unattended downloads and compiling.

### M1 (first contribution, small): PortAudio audio input
Wire the PortAudio driver's input into the engine so the existing record path works on Windows with WASAPI/MME (and ASIO later).
- In `AudioPortAudio::processCallback`, convert the interleaved `float` input (1..N channels) to stereo `SampleFrame`s
  (mono mic is copied to both sides; with 2+ channels use the first two) and call `audioEngine()->pushInputFrames()`.
  Use a buffer sized up front, so nothing is allocated inside the audio callback.
- Set `m_supportsCapture = true` only when an input device was actually opened.
- Possibly in the same PR, or a follow-up: if the input device cannot be opened with the output (sample-rate mismatch,
  device unplugged), open output-only instead of failing the whole driver; add a "[None]" input choice so the mic
  is not opened when you do not record (#7520).
- Target: `master` (SDL and JACK input already live there, so this matches existing behavior). To confirm with maintainers.
- How to test: PortAudio + WASAPI, pick the mic, use `feature/recording-stage-one` merged locally to record a clip; verify mono and stereo inputs and no crash without an input device.
- Effort: 2-4 evenings to code and test; 1-2 small PRs.

### M2: Help land recording stage one (#7786)
Rather than writing a competing recording feature, help finish the one maintainers already designed:
- Test `feature/recording-stage-one` on Windows (SDL and PortAudio), report results on #7786.
- Offer to take over or rebase #7627 (save recordings as WAV) and/or #7903 (ring buffer), only after asking the current authors.
- Effort: 2-6 weeks of evenings, depending on what maintainers want; waiting on review dominates.

### M3: Vocal-friendly recording (larger, design discussion first)
- Input monitoring through the track (on/off per track), with an input level meter.
- Latency compensation using `Pa_GetStreamInfo()` input/output latency (and the matching values for SDL/JACK).
- Per-track input channel selection and record-arm button on the track (#8027).
- Count-in (#3467), punch-in/out over the loop range, keep takes.
- Effort: 2-4 months part-time. Needs agreement on the design with maintainers before coding.

## Open questions for maintainers

1. Should PortAudio input (M1) target `master` now, or `feature/recording-stage-one`?
2. Who is driving #7786 now, and what is the agreed remaining checklist? Would they accept help with #7627 / #7903?
3. Is real-time safety (#7903) a blocker for merging stage one, or a follow-up?
4. Saving takes: reuse #7627's exporter, or a simpler "write WAV into the project's samples folder on stop"?
5. Mono microphones: always duplicate to both channels, or let the user pick the input channel per track?
6. Where should monitoring and latency compensation live (Sample Track, mixer channel, or AudioEngine)?

## Draft message to introduce this work (NOT posted; needs your OK)

Suggested place: a comment on PR #7786, or the `#programming` channel on the LMMS Discord.

> Hi! I'm a music producer on Windows who'd like to help get audio/vocal recording over the line.
> I noticed that the PortAudio backend opens the selected input device but never forwards the input to
> `AudioEngine::pushInputFrames()` and never sets `m_supportsCapture`, so recording via PortAudio
> (WASAPI/MME on Windows) can't work. I'd like to open a small PR that wires that up. Should it target
> `master` or `feature/recording-stage-one`?
> I'm also happy to test #7786 on Windows and help with whatever is left there (#7627, #7903) if the
> current authors would like help. Is there an up-to-date list of what still blocks stage one?

## Windows build steps (filled in as they are verified)

Route: the same as LMMS's own CI job `msvc` in `.github/workflows/build.yml` (MSVC + vcpkg + Qt 6.8 + Ninja).
Status: tools installed; **first build blocked by Smart App Control** (see below).

1. Tools (installed 2026-12-17):
   - Visual Studio Build Tools 2026 with the C++ workload (MSVC 14.52, Windows SDK, CMake, Ninja):
     `winget install --id Microsoft.VisualStudio.BuildTools --override "--passive --wait --norestart --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"`
   - Qt 6.8.3 for MSVC (qtbase, qtsvg, qttools) in `C:\Qt`, downloaded with aqtinstall (the tool LMMS CI uses):
     `aqt install-qt windows desktop 6.8.3 win64_msvc2022_64 --outputdir C:\Qt --archives qtbase qtsvg qttools`
     (aqtinstall needs Python: `winget install Python.Python.3.12 --scope user`, then `pip install aqtinstall` in a venv)
   - vcpkg in `Documents\Code\vcpkg`: `git clone https://github.com/microsoft/vcpkg` then `bootstrap-vcpkg.bat -disableMetrics`
2. Get the code: clone the fork, then `git submodule update --init --recursive`.
3. Configure and build with the helper script `Documents\Code\lmms-dev.bat` (outside the repo):
   `lmms-dev.bat configure` (first run also compiles ~41 libraries from `vcpkg.json`, 30-60 min), then
   `lmms-dev.bat build`, then `lmms-dev.bat run`.
   It runs `vcvars64.bat`, puts Qt on `PATH`/`CMAKE_PREFIX_PATH`, and calls
   `cmake -S . -B build -G Ninja --toolchain <vcpkg>\scripts\buildsystems\vcpkg.cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -DWANT_QT6=ON -DVCPKG_TARGET_TRIPLET=x64-windows -DVCPKG_HOST_TRIPLET=x64-windows`.

**Blocker: Smart App Control.** On this PC Windows Smart App Control is On. It blocks running any freshly compiled,
unsigned program: the vcpkg build of `fontconfig` failed because meson's sanity-check `.exe` was blocked
(`[WinError 4551] An Application Control policy has blocked this file`, CodeIntegrity event 3077/3118).
The built `lmms.exe` would be blocked the same way. Building and running your own programs needs Smart App
Control turned off (Windows Security, App & browser control, Smart App Control settings). That is the PC
owner's decision. On some Windows versions it cannot be turned back on without resetting Windows.

## Key files

- `src/core/audio/AudioPortAudio.cpp`, `include/AudioPortAudio.h`: PortAudio driver (M1)
- `src/core/audio/AudioSdl.cpp`, `src/core/audio/AudioJack.cpp`: drivers that already push input
- `src/core/audio/AudioDevice.cpp`, `include/AudioDevice.h`: `m_supportsCapture`
- `src/core/AudioEngine.cpp`, `include/AudioEngine.h`: `pushInputFrames`, input double buffer
- `src/core/SampleRecordHandle.cpp`: copies input into the recorded clip
- `src/tracks/SampleTrack.cpp`, `src/gui/clips/SampleClipView.cpp`: record arming
- `src/gui/editors/SongEditor.cpp`, `src/core/Song.cpp`: record buttons and transport
- Build docs: `doc/wiki/Compiling.md`, CI recipe `.github/workflows/build.yml` (job `msvc`), `vcpkg.json`
