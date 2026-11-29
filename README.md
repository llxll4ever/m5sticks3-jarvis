# M5Stack StickS3 — Jarvis Voice Assistant (`m5sticks3-jarvis`)

ESPHome (`2026.11.1`, ESP-IDF `5.5.6`) firmware for the **M5Stack StickS3** (`esp32s3`) acting as an on-device wake-word (`hey_mycroft`) and push-to-talk voice satellite for the Home Assistant **`Jarvis`** Assist pipeline.

---

## Hardware & Pinout

- **MCU**: ESP32-S3 (`8MB` Flash, Octal PSRAM `80MHz`)
- **I2C Bus** (`SDA: GPIO47`, `SCL: GPIO48`, `100kHz`):
  | Device | I2C Address | Role |
  |---|---|---|
  | **M5PM1** | `0x6E` | PMIC power sequencing (`L3B` → ES8311 at boot priority `850`; `PYG3` → AW8737 speaker amp at priority `500`) |
  | **ES8311** | `0x18` | Audio DAC / ADC codec (`16kHz`, `16bit`, MCLK enabled, default DAC volume `80%`) |
  | **AW8737** | via M5PM1 | Speaker amplifier (enabled after codec initialization) |
- **I2S Half-Duplex Audio** (shared clocks `LRCLK: GPIO15`, `BCLK: GPIO17`, `MCLK: GPIO18`):
  - `i2s_input` (`DIN: GPIO16`, channel `left`, `mclk_multiple: 256`) → `sticks3_microphone`
  - `i2s_output` (`DOUT: GPIO14`, channel `left`, `buffer_duration: 1s`, `timeout: 3s`) → `sticks3_speaker`
- **SPI LCD Display** (`CLK: GPIO40`, `MOSI: GPIO39`, `20MHz`):
  - Controller: `ST7789V` (`135x240`, offset `52x40`, rotation `90°`, `invert_colors: true`)
  - Pins: `CS: GPIO41`, `DC: GPIO45`, `RST: GPIO21`, Backlight: `GPIO38` (`lcd_backlight`)
- **Physical Buttons & Home Assistant Switches**:
  - `GPIO11` (active-low pullup): **Push to Talk** (`push_to_talk`)
  - `GPIO12` (active-low pullup): **Botón Ahorro Batería** (`battery_saver_button`, toggles `battery_saver`)
  - HA Switch `Silenciar Micrófono` (`microphone_mute`): stops `voice_assistant` & `micro_wake_word`
  - HA Switch `Modo Ahorro Batería` (`battery_saver`): disables wake-word listening for PTT-only mode

---

## Firmware Behavior

### 1. Display States (`sticks3_display`)
| `va_screen_state` | Screen Title | Meaning |
|---|---|---|
| `0` | `LISTO` | Ready (`Hey Mycroft / BTN`, or `AHORRO: SOLO BTN` when `battery_saver` is ON) |
| `1` | `ESCUCHANDO...` | Listening for user speech (`on_listening`) |
| `2` | `ENTENDIDO` | Shows recognized STT text from `last_heard` (`on_stt_end`, `font_small` includes Spanish glyphs `áéíóúüñÁÉÍÓÚÜÑ¿¡`) |
| `3` | `PENSANDO...` | Intent / LLM processing (`on_intent_start`) |
| `4` | `HABLANDO...` | TTS audio playback (`on_tts_start`) |
| `5` | `ERROR` | Displays `last_error` (`on_error` / `8s` `va_listen_timeout`) |

### 2. Display Auto-Sleep & Instant Wake
- Tracks activity with `last_activity_ms` (`uint32_t`, `esphome::millis()`) and `display_asleep` (`bool`).
- An `interval: 5s` check verifies `lcd_backlight` is ON, `voice_assistant` is not running, `va_screen_state == 0`, and `millis() - last_activity_ms >= 30000` (30 seconds idle).
- On sleep: sets `display_asleep = true`, runs `component.update: sticks3_display` (lambda fills black to flush SPI), turns off `lcd_backlight` (`GPIO38`), and logs `"Pantalla apagada por inactividad"`.
- `wake_display` (`mode: single`) resets `last_activity_ms`, clears `display_asleep`, turns `lcd_backlight` ON if off, and refreshes the screen on:
  - Boot (`priority: -100`)
  - Wake-word detection (`on_wake_word_detected`)
  - Voice Assistant events (`on_listening`, `on_stt_end`, `on_intent_start`, `on_tts_start`, `on_error`, and return to `LISTO`)
  - Physical presses (`push_to_talk`, `battery_saver_button`) and HA switch changes (`microphone_mute`, `battery_saver`)

### 3. Reliable Wake-Word (`micro_wake_word`) Restart
- `ensure_wake_word` (`mode: restart`) avoids I2S clock contention and `MicroWakeWord::State::STOPPING` race drops:
  1. Waits up to `30s` for `not: voice_assistant.is_running` and `speaker.is_stopped: sticks3_speaker`.
  2. If `battery_saver` or `microphone_mute` is ON, ensures `micro_wake_word` stays stopped.
  3. Otherwise waits up to `5s` for `not: micro_wake_word.is_running: { id: mww }` before calling `micro_wake_word.start: { id: mww }`.
- `recover_to_ready` (`mode: restart`) acts as a safety net for `on_error`, `va_listen_timeout` (`8s`), PTT abort, and mid-turn client disconnects (`voice_assistant.on_client_disconnected` / `api.on_client_disconnected` when `va_screen_state != 0` and `!voice_assistant.connected`) so an unexpected HA/Wi-Fi drop never leaves the UI stuck or blocks 30s auto-sleep (and never wakes an already-asleep idle screen); `on_end` cancels `recover_to_ready` to avoid duplicate resets.
- `on_wake_word_detected` and `push_to_talk` `else:` branches also invoke `ensure_wake_word` so `mww` never remains permanently stopped when disconnected or busy.

---

## Secrets & Home Assistant Setup

Create `secrets.yaml` in this directory (gitignored; never commit real credentials):

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
wifi_ap_password: "YOUR_UNIQUE_FALLBACK_AP_PASSWORD"
api_encryption_key: "YOUR_BASE64_32_BYTE_ENCRYPTION_KEY"
```

Use a unique fallback AP password of 8–63 characters. OTA updates use the
same encryption key as the ESPHome API. Keep the key private and backed up.

For an existing device that still uses password-only OTA, follow the
[ESPHome OTA encryption migration instructions](https://esphome.io/components/ota/esphome/#enabling-encryption-on-an-existing-device).
Keep its existing `ota_password` in `secrets.yaml` during migration. Verify
the device offers encryption before requiring it, or use the documented
one-install `allow_plaintext_upload` migration and remove that option and the
old password afterward. Serial flashing is a recovery option if needed.

### Home Assistant Integration
- Target pipeline in HA: **`Jarvis`** (`preferred_pipeline`, wake word `hey_mycroft`).
- Adopt **`StickS3 Jarvis`** (`m5sticks3-jarvis.local` / `192.168.31.45`, port `6053`) in Home Assistant (**Settings → Devices & Services → ESPHome**) using `api_encryption_key` from `secrets.yaml` so `voice_assistant.connected` becomes `true`.

---

## Build, Flash & Log Commands (Windows / `uvx`)

Run from `C:\Users\Lalo\.gemini\antigravity\scratch\m5sticks3-jarvis`:

```powershell
# 1. Validate YAML & schema
uvx esphome config m5sticks3-jarvis.yaml

# 2. Compile ESP-IDF firmware
uvx esphome compile m5sticks3-jarvis.yaml

# 3. Flash via Wi-Fi OTA (port 3232)
uvx esphome upload m5sticks3-jarvis.yaml --device 192.168.31.45

# 3b. Flash via USB Serial/JTAG fallback (replace COM port if needed)
uvx esphome upload m5sticks3-jarvis.yaml --device COM17

# 4. Stream live logs (OTA or USB)
uvx esphome logs m5sticks3-jarvis.yaml --device 192.168.31.45
uvx esphome logs m5sticks3-jarvis.yaml --device COM17
```
