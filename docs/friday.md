# FRIDAY: in-car voice assistant (design note)

Status: idea only. Nothing is built or tested on the Pi. JARVIS (the home assistant) stays the
big brain; FRIDAY is the small offline one that lives in the car.

## Pieces

| Piece | Choice | Notes |
|---|---|---|
| Wake word | openWakeWord, "hey Friday" | Trained on synthetic Piper clips. Claimed 15–20 models per Pi 3 core; not measured on our Pi 5. **Check its license and the training data license before publishing models.** |
| Speech to text | Offline: Vosk for fixed commands, whisper.cpp for free-form (see Models) | Runs only after a wake, never continuously |
| Brain | Small local model for car tasks (pages, settings, radar, battery, nav hand-off) | Harder questions go to JARVIS when the Pi is online |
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
- **Web search and weather** (Open-Meteo, approximate location only), when the Pi is online.
- **Offline Wikipedia** (below), so she can look things up with no signal.
- **Not hers:** phone calls, texts and music. Those go to Siri or Google Assistant, whichever
  the phone on the Carlinkit dongle uses. Also not hers: anything that controls how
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
isn't expected to be much faster. It takes the PCIe connector planned for NVMe (which the full
offline Wikipedia needs), may conflict
with DPI panel output (GPIO 0/1 are also the HAT ID pins), and adds heat. Check for model
support before buying.

## Online and offline

- **Wi-Fi rule unchanged** (plan §3): the radio is off until Scan or a manual join, so a normal
  drive is offline. JARVIS, web search and weather work only after a network is joined.
- **JARVIS** is reached over Tailscale, which the image already installs. Sign in once with
  `sudo tailscale up`; the Pi is an ordinary tailnet device, with no special ACL.
- **When offline** she says so for JARVIS requests, and answers look-ups from Wikipedia.

### JARVIS API

As described by the JARVIS side; not tried from here. The address is a setting on `/data`, never
in this repo.

- **Transport:** HTTPS inside the tailnet. `GET /ping` (no sign-in) is the health check.
- **Pairing:** the owner makes a one-time code; `POST /pair` {code, device_name,
  client: "friday"} returns a token, sent as `Authorization: Bearer`. Keep it on `/data`,
  readable only by FRIDAY's service. The owner can revoke it at once.
- **`POST /chat`:** {text (600 characters at most), session, request_id, client} →
  {session, replies, done, busy, pending, refused}. No streaming; a turn can take up to 60 s.
  `busy` means ask again with the same session and empty text.
- **`request_id` on every request:** a retry after a dropped connection reuses the same id, so
  an action never runs twice.
- **Client info:** device "car", city-level location or none, online, hands busy.
- **Confirmations:** for now plain text in `replies`, answered by the next `/chat` in the same
  session. `pending` {kind, prompt} is planned.
- **Access:** house-level by default in the car; owner access only after a code is entered,
  not spoken. The entry screen isn't designed; it should work only when parked.
- **Long waits:** she says she's asking JARVIS, and a call, Siri or nav prompt still wins.

### Offline Wikipedia

Kiwix ZIM files, searched locally with libzim. English sizes listed at download.kiwix.org in
December 2026:

| File | Size | Contents |
|---|---|---|
| `en_all_nopic` | 49 GB | **Proposed:** every article, full text, no pictures |
| `en_top1m_nopic` | 22 GB | Top million articles, full text, no pictures |
| `en_all_mini` | 13 GB | Every article, introduction only |
| `en_all_maxi` | 119 GB | Everything with pictures |

- **Storage:** the full-text file needs the NVMe SSD, 256 GB suggested. It doesn't fit beside
  the system on the 64 GB microSD; use `en_all_mini` there. `/data` defaults to 2 GiB in
  `setup-data.sh`, so pass a larger size when making it.
- **Answers:** find the article, then read out its opening sentences, or have the local model
  answer only from the passage found. She says it's from Wikipedia and how old the copy is.
- **Order:** car data, then the web if online, then offline Wikipedia.
- **Updates:** by hand at home; the file isn't in the image or this repo.

## Build order

1. Wake word, about 10 fixed commands, and the Piper voice. No language model.
2. Spoken radar alerts and car questions.
3. The local model for loose phrasing, then offline Wikipedia.
4. When online: the JARVIS hand-off, web search and weather.

## Open
- Final speech-to-text and local model, after measuring on the Pi.
- Offline search quality and speed on the Pi with the 49 GB file.
- JARVIS: the owner-code screen, and `pending` confirmations once JARVIS sends them.
- Licenses of every model before the repo ships any of them.
