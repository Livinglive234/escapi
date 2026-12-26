# FRIDAY: in-car voice assistant (design note)

Status: idea only. Nothing is built or tested on the Pi. JARVIS (the home assistant) stays the
big brain; FRIDAY is the small offline one that lives in the car.

Three labels are used here: **decided** (the owner chose it), **proposed** (a starting point, free
to change) and **open** (nobody has chosen yet).

## Decisions

| Topic | Decided |
|---|---|
| Wi-Fi | The existing rule stays: radio off until Scan or a manual join. No exception for a phone hotspot |
| Calls, texts, music | Siri or Google Assistant, by the phone on the Carlinkit dongle. Never FRIDAY or JARVIS (JARVIS can't start calls or send texts) |
| Web search, weather | Yes, when the Pi has internet |
| Offline look-ups | The full-text English Wikipedia (49 GB, no pictures) once there's storage for it; until then, the introductions-only copy if wanted |
| Home Assistant | Wanted from the car, through JARVIS (relayed from the JARVIS side) |
| Tailscale | Ordinary device with full tailnet access, no restricted ACL. No tag. Key expiry off for the Pi. The owner removes it if the Pi is ever gone |
| Requests while offline | Anything that needs a connection is refused out loud and never queued, plain messages included |
| Doors, garage, locks | Anything that opens the house needs a step-up (PIN or single-use code) |
| Follow-ups | She keeps listening briefly after answering, without the wake word; stops at once for a call or Siri |
| Steering wheel button | None. Wake word only |
| Access from the car | Limited "Car" access by default; a person's PIN or single-use code raises it to that person's own access. Lists and limits below |

Everything else in this note is proposed unless it says otherwise.

## Pieces

| Piece | Choice | Notes |
|---|---|---|
| Wake word | openWakeWord, "hey Friday" | Trained on synthetic Piper clips. Claimed 15–20 models per Pi 3 core; not measured on our Pi 5. **Check its license and the training data license before publishing models.** |
| Speech to text | Offline: Vosk for fixed commands, whisper.cpp for free-form (see Models) | Runs only after a wake or in the short follow-up window, never continuously |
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
- **Follow-ups (decided):** after she answers, she listens for a few seconds without the wake
  word. A call or Siri closes that window at once. Its length is to be tuned in the car.

### 2. False wakes from car audio
The mic hears the speakers: radio, music, CarPlay speech, nav prompts.
- **Simple first:** suppress wake detection while glue knows our own output is playing speech
  (nav, Siri, FRIDAY herself), and raise the detection threshold while music plays.
- **Better later:** echo cancellation with the Pi's own output as reference (PipeWire's
  `echo-cancel` module, WebRTC AEC). Only works for audio the Pi plays (the iPod path), not
  for the factory radio tuner, so FM speech stays a threshold problem.
- Measure false wakes per hour on real drives before deciding.

### 3. Voice button
**Decided: none for FRIDAY.** She is hands-free only. The button keeps its two jobs: short press =
SYNC voice, hold = Siri/Assistant.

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
offline Wikipedia needs), may conflict with DPI panel output (GPIO 0/1 are also the HAT ID pins), and adds heat. Check for model
support before buying.

## Online and offline

- **Wi-Fi rule unchanged** (plan §3): the radio is off until Scan or a manual join, so a normal
  drive is offline. JARVIS, web search and weather work only after a network is joined.
- **JARVIS** is reached over Tailscale, which the image already installs. Sign in once with
  `sudo tailscale up`; the Pi is an ordinary tailnet device, with no special ACL.
- **When offline** she says so for JARVIS requests, and answers look-ups from Wikipedia.

### Offline first: three separate checks

Everything in build steps 1–3 must work with no network at all. Being on Wi-Fi doesn't mean
there's internet, and having internet doesn't mean JARVIS answers, so FRIDAY tracks each one:

| Check | How (proposed) | If it fails |
|---|---|---|
| Network joined | glue's `wifi` state (no new probing, and never turns the radio on) | Everything below is off; no requests are tried |
| Internet | A small HTTPS request with a short timeout; also catches hotel-style login pages | No web search or weather; use Wikipedia |
| JARVIS | `GET /ping` over Tailscale, short timeout | "I can't reach JARVIS right now"; web search still works |

- Internet and JARVIS don't depend on each other: either can be up while the other is down.
- Check on joining, then about once a minute while joined, and again after a failed request.
  Nothing is checked while Wi-Fi is off.
- She never turns Wi-Fi on by herself to reach something. "Scan for Wi-Fi" is a spoken Scan.
- A JARVIS request made offline is refused out loud, not queued: a light turning on hours later
  would be a surprise. The same goes for plain messages; offline messaging isn't planned.

### Tailscale

- **Already in the image:** `pi/image/build-components.sh` installs it and enables `tailscaled`.
  Its state is on `/data`, so the sign-in survives reboots and the read-only root.
- **Sign-in:** by hand, once, with `sudo tailscale up`. No key goes in the image or the repo.
- **Open until the image is built:** first-boot sign-in from a one-time key file, deleted after use.
- **Key expiry off** for the Pi, set in the Tailscale admin console after it signs in, so it
  doesn't get signed out. **No tag.**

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
- **Long waits:** she says she's asking JARVIS, and a call, Siri or nav prompt still wins.

### Access from the car

**Decided:** the lists, the step-up and the limits. JARVIS enforces all of it; the Pi never decides
what is allowed.

- **Car identity:** the Pi pairs as its own device with its own "Car" contact, starting from
  JARVIS's House rules, because anyone in the car could be talking.

| Without a code | |
|---|---|
| Allowed | Home lights, weather, airport weather (METAR, ATIS), flight routes, web search |
| Denied | TV, the Vector robot, messages, calls to people, reminders, callbacks, memory recall, admin |

- **Step-up:** any person JARVIS knows can unlock the car, not only the owner. The car then has
  that person's own permissions: a family member gets their own calendar, the owner gets owner
  access. Two ways:
  - a **PIN** typed on a screen;
  - a **single-use code** made in the FRIDAY iPhone app, good for about 2 minutes.
- **Limits:** 15 minutes at most, or 5 minutes idle. Three wrong tries in 10 minutes lock the
  device for 15 minutes. It also ends on "sign out all FRIDAY devices", when the Pi goes
  offline, and on a restart.
- **Never spoken,** in either direction: passengers would hear it.
- **On the Pi (proposed):** typed on EscaPi's own screen, since the CarPlay picture belongs to
  the phone. Never saved or logged. The screen
  shows whose access is active, with a button to end it.
- **Refusals:** `refused` {reason} is read out plainly.
- **Home Assistant:** through JARVIS, so its permissions apply and the Pi holds no Home Assistant
  token. JARVIS's side of this isn't finished. **Doors, garage, locks and anything else
  that opens the house always need a step-up.** JARVIS has no lock tool today, and Home
  Assistant offers only what the owner has exposed to it.
  - **On JARVIS's side now** (dry-tested there only, not tried from the car): "lights" from the
    car always means the home's, through Home Assistant. Without a code, home requests about
    opening, locking, alarms, cameras, scenes, routines, TV or streaming are dropped by a word
    list. The reply says a code is needed first, with the reason in `refused`.
  - **Not decided:** whether opening the house needs the owner's code, or any person's whose own
    permissions allow it. The second is the working assumption.
  - **Not decided:** blocking by Home Assistant device type (locks, covers, alarms, cameras, with
    scenes and scripts only from an allowed list). A word list can miss a phrasing, so this
    should be in place before the car is paired. It's a change on the home side, not the Pi's.
- **FRIDAY's own reminders and notes** (Features) stay on the Pi and aren't affected by these
  rules; only JARVIS's are.

### Offline Wikipedia

Kiwix ZIM files, searched locally with libzim. English sizes listed at download.kiwix.org in
December 2026:

| File | Size | Contents |
|---|---|---|
| `en_all_nopic` | 49 GB | **Chosen:** every article, full text, no pictures |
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

**Needs a decision**
- Whose code opens the house, and blocking by Home Assistant device type (both under Access from
  the car).
- First-boot Tailscale sign-in, when the image is built.
- JARVIS's own messaging feature for FRIDAY: deferred.

**Needs a measurement on the Pi or in the car**
- Speech-to-text and local model choice: speed, memory and CarPlay stutter.
- False wakes per hour, and how well the mic hears through road noise.
- The iPod audio path into SYNC, and the delay when FRIDAY has to switch the radio's source.
- Offline search quality and speed with the 49 GB file.
- Heat behind the dash.

**Needs something else first**
- `pending` confirmations, once JARVIS sends them.
- The PIN and code screen, once JARVIS has the API for it.
- Home Assistant control, once JARVIS's side is finished.
- Licenses of every model, voice and training set before the repo ships any of them.
