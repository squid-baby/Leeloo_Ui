# LEELOO Project

> Voice-interactive music sharing gadget for Raspberry Pi with 3.5" LCD display

## Quick Start

```bash
# SSH into Pi
sshpass -p 'gadget' ssh pi@leeloo.local

# Run the automated tests first (no Pi needed)
python3 -m pytest
(cd leeloo_server && npm test)

# Deploy code changes (all device code: *.py + display/ + boot/)
sshpass -p 'gadget' scp *.py pi@leeloo.local:/home/pi/leeloo-ui/
sshpass -p 'gadget' scp -r display boot pi@leeloo.local:/home/pi/leeloo-ui/
sshpass -p 'gadget' ssh pi@leeloo.local "sudo systemctl restart leeloo.service"

# View logs
sshpass -p 'gadget' ssh pi@leeloo.local "sudo journalctl -u leeloo.service -f"

# Run manually (for debugging)
sshpass -p 'gadget' ssh pi@leeloo.local "sudo systemctl stop leeloo.service && cd /home/pi/leeloo-ui && sudo python3 leeloo_brain.py"
```

## Architecture

**Main Entry Point:** `leeloo_brain.py` (asyncio orchestrator)

```
leeloo_boot.py                  # Boot sequence, first-run portal
  → captive_portal.py           # WiFi setup (AP mode)
  → leeloo_brain.py             # Main brain

LeelooBrain (asyncio):
  ├── _display_loop()           # Repaints ONLY when content changed (thread executor)
  ├── _data_loop()              # Weather + Spotify polling in a worker thread
  ├── _voice_interaction()      # Tap→STT→Claude→action (always returns UI to NORMAL)
  ├── show_frame()              # The ONE way to open an expanded frame (replaces the open one)
  └── expand_frame()            # Typewriter + smooth scroll (holds the frame lock)

Subsystems:
  ├── TapManager                # ADXL345 tap detection
  ├── VoiceManager              # INMP441→Deepgram STT
  ├── IntentRouter              # Claude Haiku classification
  ├── LeelooDisplay             # PIL→framebuffer rendering
  └── LeelooClient              # WebSocket relay (wss://leeloobot.xyz/ws)
```

## Hardware (Raspberry Pi Zero 2 W)

| Component | Connection | Pin | Notes |
|-----------|-----------|-----|-------|
| **Waveshare 3.5" LCD** | SPI, fb1 | - | 480x320, ILI9486 driver |
| **ADXL345 Accel** | I2C (0x53) | GPIO 2,3,4 | Tap detection |
| **INMP441 Mic** | I2S | GPIO 18,19,20 | 16kHz mono |
| **WS2812B LEDs** | GPIO 12 (PWM) | Pin 32 | 3 LEDs, **wire on Pin 32 NOT Pin 11** |

**Critical:** `fbcon=map:0` in `/boot/firmware/cmdline.txt` keeps console on fb0

## Voice Commands

Tap device → speak → Haiku classifies:

| Intent | Trigger | Action |
|--------|---------|--------|
| `WEATHER_EXPAND` | "what's the weather" | Show 24hr rain viz (60min bars) |
| `ALBUM_INFO` | "tell me about this band" | Artist facts (Haiku, 1.5s) |
| `SONG_PUSH` | "share [song name]" | Spotify search + validate + push |
| `MESSAGE_SEND` | "tell them [message]" | Send to crew |
| `MESSAGE_READOUT` | "what did I miss" | Read messages |
| `TIME_QUERY` | "what time is it" | Tolkien-style cosmic time (65 words) |
| `NUDGE` | "send a nudge" | Cyan LED ping |
| `HANG_PROPOSE` | "let's hang saturday at 8" | Sends a proposal to the crew |
| `HANG_CONFIRM` | "i'm in" | Confirms a friend's proposal (you cannot confirm your own) |
| `SPOTIFY_SETUP` | "connect spotify" | Shows the Spotify QR code again |
| `TELEGRAM_SETUP` | "telegram setup" | Shows the bot name and crew code |
| `AGENT_CONNECT` | "connect my agent" | QR code for the page that makes the agent's connector link |
| `AGENT_DISCONNECT` | "disconnect my agent" | Deletes all connector links of this device |
| `PACK_ACCEPT` | "use it" | Installs the look that a friend offered |
| `PACK_RESET` | "default look" | Removes the installed look |

Taps: single = talk (or close the open frame). Double = nudge when idle, love on a crew
message. Triple = fire on a crew message. Reactions work ONLY on frames opened with
`show_frame(..., reactable=True)`.

## Packs and Agent Connect

Full specification: `docs/PACKS.md`. Example: `packs/unc-hoops.json`.
Planned next steps (key slot, owner Spotify apps, agent-first setup): `docs/FRAMEWORK.md`
(a proposal, not built yet).

- A **pack** is one JSON file: colours, header, box labels, data sources and up to 6
  panels for the weather box, with `when` conditions and rotation. It is **data, not
  code**. Never add a pack feature that runs code or shell text from a pack.
- `leeloo_packs.py` (device) and `validatePack()` in `leeloo_server/server.js` (relay)
  check the same rules. Change both, plus `docs/PACKS.md`, together. The relay keeps a
  copy of the guide and the example; `npm test` fails if the copies differ.
- The **relay** fetches the pack's data sources (allowed hosts only) one time for all
  devices and sends `pack_data`. The device never fetches a pack URL.
- A pack from the owner's agent installs at once. A pack from a friend is only
  **offered**; the user says "use it".
- The agent's connector link `https://leeloobot.xyz/mcp/<token>` is a key to one
  device. The relay stores only its hash. Never print or log a token.
- `tests/test_e2e_agent_connect.py` runs the real Node relay with the real Python
  client and an MCP agent call.
- **Device key:** the relay gives each device a secret `device_key` at its first
  registration (stored in `crew_config.json`). A `device_id` alone is not an identity:
  the crew can see it. Never log the key. **Deploy the device code BEFORE the relay**:
  an old client does not save the key and is refused when it reconnects.
- Relay limits: 12 members for each crew, 6 data-source URLs for each crew, 50 in total.

## Key Conventions

### Code Style
- **Prefix:** All device modules use `leeloo_` prefix
- **Async:** Never block event loop (use `run_in_executor()` for >50ms work)
- **Display:** 480x320 PIL Image → RGB565 → row-by-row fb1 writes
- **Album art:** 243x304 (244px art + 60px scancode/bar)
- **Colors:** Defined in `COLORS` dict (navy bg, green/purple/lavender/tan/rose accents)

### Critical Patterns
```python
# ✅ GOOD: Offload display rendering
await loop.run_in_executor(None, self._render_normal)

# ❌ BAD: Blocking on event loop
self._render_normal()  # 200-500ms on Pi Zero!

# ✅ GOOD: WebSocket safety
data.get('field', default_value)

# ❌ BAD: Bracket access
data['field']  # KeyError crashes device

# ✅ GOOD: Spotify search validation
if query_word in artist_name or query_word in track_name:
    return result  # Valid match

# ❌ BAD: Accept any result
return tracks[0]  # Spotify returns fuzzy matches!
```

### Display Constraints
- **Screen:** 480x320, no vsync (row-by-row writes prevent tearing)
- **Framebuffer:** `/dev/fb1` (fb0 = HDMI console)
- **RGB565:** `((r>>3)<<11) | ((g>>2)<<5) | (b>>3)`
- **Fonts:** DejaVuSansMono (16px normal, 20px large, 12px small)

## Development Workflow

### Local Testing
```bash
# Preview mode (no Pi needed)
python3 gadget_display.py  # Creates /tmp/leeloo_preview.png

# Run demos
python3 demos/demo_weather_typewriter.py
python3 demos/demo_message_expand.py
```

### Deploy to Pi
1. Edit code locally
2. `scp` to Pi
3. `systemctl restart leeloo.service`
4. Check logs with `journalctl -f`

### Debug on Pi
```bash
# Stop service, run manually
sudo systemctl stop leeloo.service
cd /home/pi/leeloo-ui
sudo python3 leeloo_brain.py  # See print() output

# Check tap detection
sudo python3 test_tap_live.py

# Test display
sudo python3 show_on_display.py
```

## Configuration Files

| File | Purpose | Location |
|------|---------|----------|
| `.env` | API keys (Deepgram, Anthropic, Spotify) | `/home/pi/leeloo-ui/.env` |
| `device_config.json` | WiFi, user, location | Created by portal |
| `crew_config.json` | Crew code, members | Created by portal |
| `spotify_tokens.json` | OAuth tokens (auto-refresh) | Created by OAuth |
| `current_music.json` | Cached music display data | Updated every 20-120s |

## Critical Gotchas

### 1. **Asyncio Guard Flags**
Set flags **BEFORE** `create_task()`, not inside:
```python
# ✅ GOOD
self._welcome_qr_active = True
asyncio.create_task(self._show_welcome())

# ❌ BAD
asyncio.create_task(self._show_welcome())  # Task doesn't run immediately!
# Inside task:
self._welcome_qr_active = True  # Too late, display loop already fired
```

### 2. **Spotify Search Validation**
Spotify returns fuzzy matches for ANY query. Must validate:
```python
# Extract query words
query_words = [w for w in query.split() if w not in {'the', 'and', 'a'}]

# Check if ANY word appears in result
if not any(w in artist.lower() or w in track.lower() for w in query_words):
    return None  # Reject poor match
```

### 3. **NetworkManager After AP Mode**
```bash
# MUST restart NetworkManager after captive portal
sudo systemctl start NetworkManager
nmcli device wifi connect "SSID" password "..."
```

### 4. **Album Art Cache Invalidation**
When changing image dimensions, **delete stale cache first**:
```python
if os.path.exists(cached_path):
    os.remove(cached_path)  # Clear before re-downloading
```

### 5. **Music Polling (Tiered)**
- 20s when actively playing
- 60s when recently played (<5min)
- 120s when idle
- Saves 54% API calls (~2,000/day vs 4,320/day)

### 6. **Display Render Latency**
PIL rendering takes 200-500ms on Pi Zero. Always render in a worker thread.
`_render_normal()` skips the work when nothing on the screen changed:
```python
await self._in_thread(self._render_normal)        # repaint if changed
await self._in_thread(self._render_normal, True)  # force (after a frame closed)
```

### 7. **Scroll Timing**
- Typewriter: 25ms/char, 80ms line pause
- Overflow: Immediate smooth scroll (no 2s pause)
- Hold: 20s for info frames

### 8. **Pin Numbering**
- **Physical Pin 11** = GPIO 17 (LCD touch IRQ)
- **Physical Pin 32** = GPIO 12 (LED DIN) ← **Check this first if LEDs don't work!**

### 9. **Anthropic Model Name — one place only**
The model name is `CLAUDE_MODEL` in `leeloo_intent.py` (override: `LEELOO_CLAUDE_MODEL` in `.env`).
All Claude calls go through `ask_claude()`. Old models get retired (Claude 3 Haiku
stopped working in April 2026), so never copy a model name into another file.
```python
# ✅ Current Haiku, no date suffix
CLAUDE_MODEL = "claude-haiku-5-5"

# ❌ Retired / wrong
model="claude-3-haiku-20240307"   # retired, every call fails
model="claude-3-5-haiku-latest"   # -latest suffix: 404
```
Prompt caching: the `system` prompt is STATIC and cached. Changing data
(device state, date, transcript) goes in the user message only.

### 10. **OAuth State Parameter**
```python
# state MUST match device_id
state = self.ws_client.config.device_id
# NOT a new UUID or random string!
```

### 11. **WS2812B ↔ INMP441 DMA Conflict**
WS2812B (GPIO 12 PWM DMA) and INMP441 (I2S DMA) share the Pi Zero DMA controller. Any LED activity during arecord causes "Interrupted system call" / 0 audio chunks.
```python
# ✅ Always cancel ambient before voice recording
await self.led._cancel_ambient()
# ❌ Never run a continuous LED loop while arecord is active
```
`LEDManager` enforces this: `led.listening()` sets `led.recording = True`, and
`_set_color()` (the only function that writes to the LEDs) refuses every write
until `off()` / `error()` / `start_processing()`. Start the "thinking" animation
with `led.start_processing()`, never with `create_task(led.processing())`.
`tests/test_led.py` checks this with 1,200 random call sequences.

### 12. **`current_music.json` `is_playing` is Stale**
The JSON cache reflects playback state at write time — never trust it as live. Only treat `is_playing=True` as real if `spotify_tokens.json` exists (live OAuth connection).
```python
has_live_spotify = os.path.exists(spotify_tokens_path)
is_playing = has_live_spotify and self.music_data.get('is_playing', False)
```

### 13. **Asyncio Tight Loops Block Audio on Pi Zero**
Any loop without `await` (even CPU-only work like off-screen PIL draws) blocks the event loop. On Pi Zero single core this starves arecord's stdout read → 0 chunks / Read timeout.
```python
# ✅ Always yield at least once per loop iteration
await asyncio.sleep(0)  # costs nothing, keeps event loop alive
```

### 14. **Boot Splash Image**
File is `LeeLoo_boot.png` in `/home/pi/leeloo-ui/` — scaled to fill 480x320 at boot. Replace by scp-ing new PNG as that exact filename. No code change needed.
```bash
sshpass -p 'gadget' scp new_image.png pi@leeloo.local:/home/pi/leeloo-ui/LeeLoo_boot.png
```

## Testing

### Automated tests (run before every deploy)
```bash
python3 -m pytest                 # device code, fake hardware, ~25 s
(cd leeloo_server && npm test)    # relay server
```
- `tests/test_brain.py` drives the whole brain with fake voice/relay/framebuffer.
- Every new feature gets a test. Tests use plain `asyncio.run()` (no pytest-asyncio).

### Without Hardware
```python
display = LeelooDisplay(preview_mode=True)
display.render(weather, time, contacts, music)
display.show()  # Opens /tmp/leeloo_preview.png
```

### With Hardware
```bash
# Fire.gif animation in message frame
sudo systemctl stop leeloo.service
sudo python3 demos/demo_message_expand.py

# Weather expand with rain viz
sudo python3 demos/demo_weather_typewriter.py

# Tap detection
sudo python3 test_tap_live.py
```

## Server Deployment

**Relay:** `leeloobot.xyz` (Node.js + PM2)
```bash
# Deploy
scp server.js root@leeloobot.xyz:/root/leeloo-relay/
ssh root@leeloobot.xyz "pm2 restart leeloo-relay"

# Logs
ssh root@leeloobot.xyz "pm2 logs leeloo-relay --lines 20"
```

**Relay state** is saved in `/root/leeloo-relay/data/state.json` (crews, members,
Telegram users, messages queued for offline devices). Do not delete it on deploy.
Messages sent while a device is offline are delivered when it reconnects (max 50, 24 h).

**Telegram Bot:** `leeloo_server/telegram_bot.py` (separate process, calls `/api/telegram/*`)
- Bot: `@Leeloo2259_bot`

## Environment Variables

```bash
# /home/pi/leeloo-ui/.env
DEEPGRAM_API_KEY=...           # Nova-2 STT
ANTHROPIC_API_KEY=...          # Claude Haiku
SPOTIFY_CLIENT_ID=...          # Web API
SPOTIFY_CLIENT_SECRET=...      # REQUIRED for Spotify. Never put it in source code.
LEELOO_CLAUDE_MODEL=...        # Optional: override the Claude model
```

## Don't Do This

- ❌ Use `wpa_supplicant` (use NetworkManager/nmcli)
- ❌ Call external APIs in AP mode (no internet)
- ❌ Use `navigator.clipboard` in portal (no HTTPS)
- ❌ Bracket-access WebSocket data (`data['field']`)
- ❌ Accept first Spotify result without validation
- ❌ Block asyncio event loop with PIL rendering
- ❌ Use `-latest` suffix for Anthropic models
- ❌ Create album art at different sizes per script
- ❌ Use `systemd.mask=` without reboot (persists!)
- ❌ Trust "smoke and intolerance" searches 😅
- ❌ Run continuous LED animations (ambient breathe) while voice recording — DMA conflict kills audio
- ❌ Trust `is_playing` from `current_music.json` without checking `spotify_tokens.json` exists
- ❌ Write off-screen content in a tight loop without `await asyncio.sleep(0)` — blocks I2S reads
- ❌ Call `expand_frame()` / `asyncio.create_task(self.expand_frame(...))` directly — use `show_frame()`
- ❌ Call `asyncio.ensure_future()` or touch LEDs from a worker thread — only on the event loop
- ❌ Start an LED animation from a callback without `_led_notify()` (it checks for voice recording)
- ❌ Say "sent" before the send call returned True — show "not sent" when offline
- ❌ Show invented data (weather fallback values, random charts) — show "offline" instead
- ❌ Put secrets or model names in more than one place
- ❌ Put changing data in a Claude `system` prompt (breaks the prompt cache)
- ❌ Build a shell command string from user input (WiFi name/password): pass an argument list
- ❌ Hard-code line breaks by character count for "large" text: `_fit_lines()` wraps by pixel width
- ❌ Show raw message text: `format_display_text()` cleans emoji and characters the font lacks

## Tuning Values

| Parameter | Value | Notes |
|-----------|-------|-------|
| `TAP_THRESHOLD` | 1.2 m/s² | Lower = more sensitive |
| `REFRACTORY_TIME` | 0.12 s | `leeloo_tap.py`. Raise it if ONE tap is seen as a double tap |
| `MULTI_TAP_WINDOW` | 0.50 s | `leeloo_tap.py`. Wait for a 2nd/3rd tap (= single-tap delay) |
| Music polling (active) | 20s | When is_playing=true |
| Music polling (recent) | 60s | Last played <5min |
| Music polling (idle) | 120s | Idle state |
| Typewriter delay | 25ms/char | Character animation |
| Expanded hold | 20s | Info frame display |
| Weather refresh | 10 min (retry 1 min) | Data older than 2 h shows "weather offline" |
| Ambient LED peak brightness | 50% | `AMBIENT_PEAK` in `leeloo_led.py` |
| Ambient LED cycle | 8s | `AMBIENT_CYCLE_S` in `leeloo_led.py` |
| Ambient LED framerate | 10fps (0.1s sleep) | Safe on Pi Zero, visually smooth |

## File Structure

```
/home/pi/leeloo-ui/
├── leeloo_brain.py          # Main entry point
├── leeloo_boot.py           # Boot sequence
├── leeloo_*.py              # Core modules
├── gadget_display.py        # Display renderer
├── display/                 # Frame animator, reactions
├── boot/                    # Systemd service, splash
├── demos/                   # Test scripts
├── album_art/               # Cached album art
├── .env                     # API keys (gitignored)
├── device_config.json       # WiFi, user, location
├── crew_config.json         # Crew setup
└── spotify_tokens.json      # OAuth tokens
```

## Service Management

```bash
# Restart after code changes
sudo systemctl restart leeloo.service

# View status
sudo systemctl status leeloo.service

# Live logs
sudo journalctl -u leeloo.service -f

# Stop for manual run
sudo systemctl stop leeloo.service
```

## Documentation

- `README.md` - Project overview
- `docs/` - Detailed documentation (see below)
- `archive/` - Historical fixes and session logs
- `.claude.local.md` - Personal dev preferences (gitignored)

---

**Quick Tip:** Press `#` during any Claude session to auto-update this file with learnings!
