# FRIDAY: in-car voice assistant (design note)

Status: idea only. Nothing is built or tested on the Pi. JARVIS (the home assistant) stays the
big brain; FRIDAY is the small offline one that lives in the car.

## Pieces

| Piece | Choice | Notes |
|---|---|---|
| Wake word | openWakeWord, "hey Friday" | Trained on synthetic Piper clips. Claimed 15–20 models per Pi 3 core; not measured on our Pi 5. **Check its license and the training data license before publishing models.** |
| Speech to text | Offline: Vosk for fixed commands, whisper.cpp for free-form (see Models) | Runs only after a wake, never continuously |
| Brain | Small local model for car tasks (pages, settings, radar, battery, nav hand-off) | Harder questions go to JARVIS when the phone has signal |
| Voice | Piper voice, about 60 MB, CPU-only | Being trained separately; not installed |
| Service | `friday` systemd unit, talks to glue over a JSON-lines socket like the other links | Glue decides when she may listen or speak |

## Design questions

### 1. Sharing the mic
One USB mic serves FastCarPlay (Siri, calls). PipeWire can give both the same source.
- Glue already knows when a call or Siri is active (`audio` events, kinds `call` and `siri`).
  During those, glue tells FRIDAY `mute`; the wake-word detector stops feeding audio.
- Because she's muted for the whole call, the other party's voice can't wake her.
- Proposal: FRIDAY never opens the mic exclusively; release is instant.

### 2. False wakes from car audio
The mic hears the speakers: radio, music, CarPlay speech, nav prompts.
- **Simple first:** suppress wake detection while glue knows our own output is playing speech
  (nav, Siri, FRIDAY herself), and raise the detection threshold while music plays.
- **Better later:** echo cancellation with the Pi's own output as reference (PipeWire's
  `echo-cancel` module, WebRTC AEC). Only works for audio the Pi plays (the iPod path), not
  for the factory radio tuner, so FM speech stays a threshold problem.
- Measure false wakes per hour on real drives before deciding.

### 3. Voice button
Now: short press = SYNC voice, hold = Siri/Assistant. Options for FRIDAY:
- **Hands-free only (proposed to start).** No change to the button.
- Add a combo (e.g. Seek+ + Voice) for "talk to FRIDAY" without the wake word, useful when the
  cabin is loud. Seek− + Voice is already the display toggle.

### 4. Audio out and priority
FRIDAY's speech goes through the same emulated-iPod path into SYNC.
Proposed priority, highest first:
1. Call
2. Siri / Assistant
3. Nav prompt
4. FRIDAY
5. Media (ducked under 3 and 4)

FRIDAY waits for a nav prompt to finish rather than talking over it. If SYNC isn't on the
USB source she needs the same cut-in as nav (save source, switch, return).

### 5. CPU headroom
Pi 5 also runs CarPlay video decode, the shell, and glue.
- Wake word: always on, expected small; measure with CarPlay playing.
- STT + model: only after a wake, bursty. Run at lower priority (`nice`) so video never
  stutters; cap threads to 2 cores.
- Thermal: check under a hot dashboard in summer.
- Measurement plan: CarPlay nav + music running, log CPU, temperature, frame drops with
  FRIDAY idle and during a query.

## Features

- **Screen and settings:** open pages, factory screen, radar settings, Wi-Fi scan on request.
- **Car questions:** hybrid battery health, trip data, warning lights, where the car reports them.
- **Radar:** spoken alerts, a summary of what's nearby, hunting-mode guidance, "log that".
- **Driving help:** notes, reminders, trip log, timers.
- **Hand-off to JARVIS** for hard questions when there is signal.
- **Not hers:** phone calls, texts and music (Siri / Assistant), and anything that controls how
  the car drives. She keeps no audio.

## Models

Speeds are estimates until measured on our Pi.

| Job | Start with | Notes |
|---|---|---|
| Fixed commands | Vosk with a limited phrase list | Streams while you talk; no language model needed |
| Free-form speech | whisper.cpp `tiny.en`, then `base.en` | `base.en` is more accurate but may take several seconds on 2 cores |
| Loose phrasing | Qwen3 1.7B, 4-bit, llama.cpp, thinking off | About 1.5 GB of RAM; may only pick from a fixed command list |
| Voice | Piper on the CPU | Expected faster than real time; speak sentence by sentence |

Numbers in her answers come from the car's data, never from the model. The trained voice file
stays out of this repo.

**Optional AI HAT+ 2 (Hailo-10H, 8 GB): only if the CPU test fails.** It frees CPU and RAM, but
isn't expected to be much faster. It takes the PCIe connector planned for NVMe, may conflict
with DPI panel output (GPIO 0/1 are also the HAT ID pins), and adds heat. Check for model
support before buying.

## Build order

1. Wake word, about 10 fixed commands, and the Piper voice. No language model.
2. Spoken radar alerts and car questions.
3. The local model for loose phrasing, then the JARVIS hand-off.

## Open
- Final speech-to-text and local model, after measuring on the Pi.
- How FRIDAY reaches JARVIS (phone hotspot, Tailscale) and what she does with no signal.
- Licenses of every model before the repo ships any of them.
