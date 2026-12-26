# FRIDAY: in-car voice assistant (design note)

Status: idea only. Nothing is built or tested on the Pi. JARVIS (the home assistant) stays the
big brain; FRIDAY is the small offline one that lives in the car.

## Pieces

| Piece | Choice | Notes |
|---|---|---|
| Wake word | openWakeWord, "hey Friday" | Trained on synthetic Piper clips. Claimed 15–20 models per Pi 3 core; not measured on our Pi 5. **Check its license and the training data license before publishing models.** |
| Speech to text | Offline, small (e.g. whisper.cpp tiny/base or Vosk) | Runs only after a wake, never continuously |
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

## Open
- Which STT and local model, after measuring on the Pi.
- How FRIDAY reaches JARVIS (phone hotspot, Tailscale) and what she does with no signal.
- Licenses of every model before the repo ships any of them.
