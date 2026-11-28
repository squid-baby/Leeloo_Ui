# LEELOO as a Framework (design)

> **Status:** proposal. Nothing in this document is built yet, except where a
> section says "exists today".
> **Date:** 2026-11-28
> **Demo:** the "LEELOO Robot Setup" artifact shows the flows of this document
> step by step (private link, ask the owner).

## 1. Goal

LEELOO is a small framework for a social screen. The owner points their own
robot (Claude, ChatGPT, any agent) at it, and the robot changes what LEELOO
shows: game scores, the books they read, crew photos, their music.

A person can have:

- a physical LEELOO,
- a LEELOO widget on their laptop,
- or both, where the laptop mirrors the device.

The framework stays small and safe. The robot changes **data**, not code.

## 2. Decisions already made

| Decision | Why |
|---|---|
| **Show and share music only.** LEELOO does not play music. | No speaker, no Spotify playback rules, no DMA conflict with a sound output. |
| **A 10-year-old can do the setup.** | The robot gives one link to open and one big box to paste into. Every error says what to do. |
| **Setup is fun.** The device shows a programming animation with lights. | The owner sees the device learn. |
| **A pack is data, not code.** | A friend's pack must never control your device. This rule exists today (`docs/PACKS.md`). |
| **A key never goes into the chat.** | Chats are stored. Keys go into a **key slot** page (section 5). |
| **Each owner makes their own Spotify app.** | Spotify allows 5 users for each app in Development Mode (section 6). |

## 3. What exists today

- **Packs** (`docs/PACKS.md`, `leeloo_packs.py`, `validatePack()` in
  `leeloo_server/server.js`): colours, header, box labels, data sources, up to
  6 panels for the weather box.
- **Agent Connect**: the device shows a QR code for `/connect/<code>`. The page
  makes a connector link `https://leeloobot.xyz/mcp/<token>`. MCP tools today:
  `get_status`, `get_pack_guide`, `validate_pack`, `install_pack`,
  `share_pack`, `reset_pack`, `send_message`.
- **Relay data fetch**: the relay fetches pack sources (allowed hosts only) one
  time for all devices and sends `pack_data`.
- **Device key**: each device has a secret `device_key` in `crew_config.json`.
- **Spotify**: one shared Spotify app. The client secret is on the relay **and**
  in the device `.env` (`leeloo_music_manager.py`). The OAuth `state` is the
  `device_id`.

## 4. Architecture

### 4.1 Layers

```
            ┌───────────────────────────────────────────────┐
  robot ───►│ Agent Connect (MCP)  ·  public SKILL.md        │  relay
            │ key slot pages       ·  live details endpoint  │
            └──────────────┬────────────────────────────────┘
                           │ WebSocket (device_key)
            ┌──────────────▼────────────────────────────────┐
            │ Brain (leeloo_brain.py): intents, frames, crew │  device
            ├────────────────────────────────────────────────┤
            │ Extension points: Look · Panels · Data ·       │
            │                   Music source · Keys          │
            ├────────────────────────────────────────────────┤
            │ Platform layer: input · voice in · light ·     │
            │                 screen   (Pi  |  laptop)       │
            └────────────────────────────────────────────────┘
```

### 4.2 Platform layer (new)

One interface for each kind of hardware. The brain does not know which machine
it runs on.

| Interface | Pi version (exists today) | Laptop version (later) |
|---|---|---|
| Input | `leeloo_tap.py` (ADXL345) | Click on the widget, a keyboard shortcut |
| Voice in | `leeloo_voice.py` (`arecord`, INMP441) | The laptop microphone |
| Light | `leeloo_led.py` (WS2812B) | A coloured dot on the widget |
| Screen | framebuffer `/dev/fb1` | A 480×320 window |

The tests already use fakes for these parts (`tests/test_brain.py`), so the
interfaces exist in practice. This work makes them explicit.

### 4.3 Extension points

| Point | What the robot can change | Exists today? |
|---|---|---|
| **Look** | Colours, header, box labels | Yes (pack `theme`) |
| **Panels** | Rows in the weather box, with `when` and rotation | Yes (pack `panels`) |
| **Data from allowed websites** | The relay fetches and sends values | Yes (pack `sources`) |
| **Data from the robot** | The robot sends values itself (books, page numbers) | No (section 8.1) |
| **Images** | Crew photos in the art box | No (section 8.2) |
| **Music source** | Spotify with the owner's own app; later Last.fm, laptop media, iTunes search | No (section 6) |
| **Keys** | The owner gives a key to the device through a key slot | No (section 5) |

### 4.4 What the robot can never do

- Run code or shell text on the device or the relay.
- See a key that the owner pasted into a key slot.
- Install a pack on a friend's device. A friend's pack is only **offered**.
- Make the device fetch a URL. Only the relay fetches, and only allowed hosts.

## 5. Key slot (new)

A key slot is a one-time web page on the relay. The owner pastes a key there,
and the relay passes it to one device.

### 5.1 Flow

1. The owner asks the robot: "connect my spotify".
2. The robot calls the MCP tool `open_key_slot` with `kind: "spotify_client_id"`.
3. The relay makes a slot with a short, readable name (example `BEAR-42`) and a
   random URL `https://leeloobot.xyz/k/<name>-<random>`. It tells the device.
4. The device shows the slot name, a QR code and "waiting for a key".
5. The robot gives the owner the link and says: "Paste it only in the key slot,
   never here in the chat."
6. The owner opens the link. The page shows the same slot name: "Does your
   LEELOO screen say BEAR-42 too?"
7. The owner pastes the key into one big box. The page checks it while they
   paste (5.3). When it looks right, the device lights turn green.
8. The owner presses "Give it to my LEELOO". The relay sends the key to the
   device over the WebSocket, and the device saves it.
9. The device runs the programming animation (section 7).

### 5.2 Rules

- A slot lives **30 minutes** and works **one time**.
- The URL has a random part of at least 128 bits. The readable name is only for
  the owner to compare with the screen; it is not the secret.
- The relay **never stores** the key on disk and **never logs** it. It keeps it
  in memory only until the device confirms.
- The device saves the key in a file that only the service user can read
  (like `crew_config.json`). It never logs or prints it.
- Rate limits and error pages work like `/connect/<code>` today.
- The page has the same strict security headers as `/connect/<code>`.
- The robot gets only "slot filled" or "slot expired" back, never the key.

### 5.3 Checks on the page (example: Spotify Client ID)

| Input | Message |
|---|---|
| Starts with `http` | "That is a link. Go back and copy the Client ID instead." |
| Has a space | "There is a space in it. Copy it again with the Copy button." |
| Not `0-9a-f` | "A Client ID has only numbers and the letters a to f." |
| Fewer than 32 characters | "Almost! It needs 32 letters and numbers. This has N." |
| More than 32 characters | "That is too long. Maybe it is the secret? You need the Client ID." |
| Correct | "That looks like a Client ID. Your LEELOO can feel it!" |

The device checks the same rules again. Each key kind has its own rules in one
place, shared by the page and the device, with a test that both agree.

## 6. Spotify with the owner's own app (new)

### 6.1 Why

- In Development Mode, Spotify allows **5 users for each app**, and the app
  owner must have **Spotify Premium** (Spotify rules since February 2026).
- Extended quota mode is for registered businesses with a launched service. A
  figure of about 250,000 monthly users is reported in forums (not confirmed
  in an official source).
- So one shared app for all LEELOO owners breaks at user 6.

### 6.2 Flow (10-year-old version)

1. Robot: "Open `developer.spotify.com/dashboard` and log in. Use a Spotify
   Premium account; a grown-up's account is fine."
2. Robot: "Click **Create app**. Copy these into the boxes:" with copy buttons
   for the app name, the description and the redirect URI
   `https://leeloobot.xyz/spotify/callback`. "Tick Web API. Click Save."
3. Robot: "Copy the **Client ID** and paste it in your key slot." (section 5)
4. The device shows a QR code. The owner scans it with their phone and taps
   **Agree** on Spotify's page.
5. The device shows the music. Done.

### 6.3 Technical design

- Login with **Authorization Code + PKCE**. PKCE needs no client secret, so no
  secret is on the device or the relay for owner apps.
- The OAuth `state` becomes a **random one-time value** tied to the slot and
  the device. Today `state` is the `device_id`, and the crew can see a
  `device_id`, so another person could finish a login in the device's name.
  This change also fixes that.
- The relay exchanges the code (with the PKCE verifier) and sends the tokens to
  the device, as `spotify_auth_complete` does today.
- The device refreshes its own tokens with PKCE refresh (no secret).
- **Search** ("share [song]") uses the owner's user token. Today it uses the
  app token (client credentials) from the shared app.
- The `SPOTIFY_CLIENT_SECRET` in the device `.env` goes away. This follows the
  rule "secrets in one place only".

### 6.4 Music source layer

`leeloo_music_manager.py` gets one interface: "what is playing", "find a
track", "track to share". Spotify is the first source. Later sources:

- **Last.fm** (free key): "what is playing" for people who connect Spotify to
  Last.fm.
- **Laptop media controls**: the laptop widget reads the song from the
  operating system. No API.
- **iTunes Search API** (no key): search and album art. About 20 calls a
  minute, and the limit is not reliable, so the relay must cache.

The Spotify code bars under the album art need a Spotify track ID, so they
show only for Spotify tracks.

### 6.5 Migration

1. Keep the shared app working for the current devices.
2. Add the key slot and the owner-app flow.
3. Move each device to its own app (the robot or a voice command starts it).
4. Remove the client-credentials search and the device secret.

## 7. Programming animation (new)

The device shows that it is learning. The demo shows the target look.

### 7.1 Sequence

| Phase | Time | Screen | Lights |
|---|---|---|---|
| Glitch | 0 to 12% | Coloured lines move over the old screen | Rainbow |
| Trace | 12 to 74% | Each box draws its outline again, in the new colours, with a spark at the end of the line. A pixel robot works in the middle. "PROGRAMMING" bounces. | Rainbow |
| Progress | whole time | A bar and short fun captions ("polishing pixels…") | Rainbow |
| Done | end | White flash, the new screen, confetti for 1.5 s | Green blinks |

The captions come from the robot's request (for example "painting it carolina
blue…"), with a fixed default list.

### 7.2 Rules from the hardware

- **Never during voice recording.** The lights and the microphone share the DMA
  controller (CLAUDE.md, Gotcha 11). The animation does not start while
  `led.recording` is true; a tap to talk ends the animation first.
- **Yield in every frame** (`await asyncio.sleep(0)`), and draw in a worker
  thread (Gotchas 6 and 13).
- **Frame rate**: about 10 frames a second on the Pi Zero. Full-screen writes
  are slow, so the trace phase redraws only the changed area.
- **Open frames**: the animation uses the frame lock, like `show_frame()`.
- `prefers-reduced-motion` has no device version; a setting can shorten the
  animation to the final flash.

## 8. New panel kinds

### 8.1 Data from the robot

A new MCP tool `send_panel_data` sends a small object, for example:

```json
{ "panel": "weather", "title": "reading",
  "items": [ { "title": "Dune", "author": "Frank Herbert", "page": 212, "total": 412 } ],
  "rotate_seconds": 5 }
```

- Same limits as pack text: short strings, cleaned with
  `format_display_text()`, a size limit, unknown keys refused.
- The device draws it with existing parts (rows and bars).
- Only the owner's robot can send it, with the connector link.

### 8.2 Images (crew photos)

- Crew members send photos through the Telegram bot.
- The relay checks the type and size, makes a 243×304 copy, and sends it to
  the crew's devices.
- The art box shows photos when no song plays.
- **Cost:** the relay stores and sends images. This uses more disk and network
  than text. Limits: number of photos for each crew, file size, age.

## 9. Agent-first setup and sales

Other hardware makers now sell to the customer's agent. Example: Nym's Scout
camera has a public file `usenym.com/scout/SKILL.md`. The customer copies one
line to their agent, and the agent explains the product, prices the order and
sends a payment link. LEELOO uses the same pattern.

### 9.1 What Nym does

1. **One public skill file** for agents. It is the sales guide and the support
   guide.
2. **Live facts.** The file has no prices. The agent reads them from a live
   endpoint, so the file is never out of date.
3. **Two ways in**: plain HTTP for any agent, and an MCP server.
4. **Rules for the agent**: "never charge without a clear yes to the exact
   total", "never handle card numbers", "say only what the details say".
5. **No account to buy.** Payment goes through Stripe (payment link or Link
   wallet).
6. **Business model**: cheap hardware; free with your own agent on your home
   network; paid monthly plans for hosted AI features.

### 9.2 LEELOO version

| Part | Design |
|---|---|
| **`https://leeloobot.xyz/SKILL.md`** | Setup first: connect Spotify, connect an agent, make a pack, invite a friend to the crew. Ordering later, when there is something to sell. |
| **Live details** | `GET https://leeloobot.xyz/api/details`: redirect URI, key slot steps, allowed data hosts, pack limits, plans and prices (when they exist). The skill file says "read the details; do not quote from memory". |
| **MCP** | Agent Connect, plus the new tools `open_key_slot` and `send_panel_data`. |
| **Plain HTTP** | Everything the skill file asks for also works with web requests, for agents without MCP. |
| **Crew tasks** | LEELOO is social, so the skill file also covers "invite Amy to my crew" and "share this look with the crew". |

### 9.3 Rules in the LEELOO skill file

- Never ask for a key, a password or a card number in the chat. Use the key
  slot, Spotify's own page, or Stripe's page.
- Never install a pack on a friend's device; share it as an offer.
- Before any action that costs money or sends a message to the crew, say
  exactly what will happen and wait for a clear yes.
- Say only what the live details say. When they do not answer, give the
  support address.
- One instruction at a time. Short sentences. A 10-year-old must understand.

### 9.4 Trust

A skill file is instructions from a website that make an agent act. A careful
agent reads it before it follows it. So the LEELOO file must be:

- short (one page) and easy to read,
- free of hidden or surprising instructions,
- the same text as the copy in the repository, checked by a test (like the
  `PACKS.md` copy test in `npm test`).

### 9.5 Plans and cost

| Plan | What the owner gets | Who pays the API cost |
|---|---|---|
| **Free** | Bring your own robot and keys. Packs, crew, music with your own Spotify app. | The owner (their own keys) |
| **Hosted** (later) | Voice and commands through the relay with LEELOO's Deepgram and Claude keys | LEELOO, paid by a monthly price |

The Hosted plan **increases LEELOO's continuous cost** for each user: Deepgram
streaming (third-party sites report about $0.0077 a minute; check Deepgram's
pricing page) and Claude calls. The monthly price must cover both. Prompt
caching keeps the Claude cost lower: the system prompt stays static.

## 10. Cost summary

| Feature | Adds continuous cost? |
|---|---|
| Key slot, owner Spotify app | No (removes the shared-app limit) |
| Programming animation | No |
| Data from the robot | Very small (relay messages) |
| Crew photos | **Yes**: relay disk and network |
| Public skill file and details endpoint | Very small |
| Hosted plan | **Yes**: Deepgram and Claude for each user |
| Laptop widget with relay-hosted voice | **Yes**, same as Hosted |
| Laptop widget with local speech-to-text (Whisper or Vosk, free) | No |

## 11. Security summary

- Packs and panel data are data, never code.
- Keys go only through key slots. Never logged, never stored on the relay.
- The connector link token is stored only as a hash (exists today).
- OAuth `state` is random and one-time (fixes the `device_id` state).
- No client secret for owner Spotify apps (PKCE).
- A friend's pack is only offered (exists today).
- The device never fetches a URL from a pack (exists today).

## 12. Order of work

Each step has automated tests (`python3 -m pytest`, `npm test`). The device
code is deployed before the relay, as today.

1. **Key slot**: relay pages, MCP tool `open_key_slot`, device save, checks
   shared by page and device. Tests: one use, expiry, rate limit, the key never
   in logs or in the MCP reply.
2. **Owner Spotify app with PKCE**: random `state`, PKCE exchange and refresh,
   user-token search. Remove the device secret. Tests: the full flow with a
   fake Spotify, wrong `state` refused.
3. **Programming animation**: display module, light mode, refusal during
   recording. Tests: never starts while `led.recording`, yields every frame.
4. **Public `SKILL.md` and `/api/details`**: setup tasks only. Test: the served
   copy equals the repository copy.
5. **Data from the robot** (`send_panel_data`) and the reading panel.
6. **Music source layer**, then Last.fm and iTunes search.
7. **Platform layer**, then the laptop widget.
8. **Crew photos** (after a cost decision).

## 13. Open questions for the owner

1. Is a laptop user a full crew member? Does a mirrored laptop count as a
   second member or the same member?
2. A crew can have 12 members, but one Spotify app allows 5 users. Each person
   makes their own app (this design). Is that OK?
3. Is there a Hosted plan, and at what price?
4. Crew photos: how many photos for each crew, and for how long?
5. When does ordering go into the skill file (registered business, payments)?

## 14. Sources

- Spotify, February 2026 Development Mode changes:
  https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide
- Spotify, quota modes: https://developer.spotify.com/documentation/web-api/concepts/quota-modes
- Spotify, Developer Terms: https://developer.spotify.com/developer-terms-of-use/
- Nym Scout skill file: https://usenym.com/scout/SKILL.md
- Last.fm `user.getRecentTracks`: https://www.last.fm/api/show/user.getRecentTracks
- iTunes Search API: https://performance-partners.apple.com/resources/documentation/itunes-store-web-service-search-api/
- Deepgram pricing: https://www.deepgram.com/pricing
