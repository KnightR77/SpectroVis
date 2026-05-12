# SpectroVis

Compact audio spectrum visualizer and clock.

<img src="res/1.jpg" width="500">
<img src="res/2.jpg" width="500">

Modes supported:

- **Clock**: `HH:MM` display
- **AUX IN**: external audio visualization
- **Microphone**: ambient sound visualization

## Major Hardware

| Category | Hardware / Function |
|---|---|
| Microcontroller | ESP32-based controller |
| Display | 13 × 5 RGB LED matrix, 65 addressable LEDs |
| Audio acquisition | PCM1808 I2S ADC for AUX input |
| Microphone | I2S digital microphone |
| Control | Physical mode button |
| Wireless | ESP32 WiFi |
| Storage | SPIFFS settings and web UI |
| Time | NTP sync over WiFi |
| Enclosure | Custom compact enclosure |

## Features

### Audio Visualization

- Real-time spectrum display
- AUX and microphone inputs
- 48 kHz sampling
- 1024-sample window
- Goertzel frequency analysis
- 13-column RGB bars
- Gain, bias, and decay adjustment

Frequency bands:

| Band | Center Frequency |
|---:|---:|
| 1 | 63 Hz |
| 2 | 160 Hz |
| 3 | 400 Hz |
| 4 | 1 kHz |
| 5 | 2.5 kHz |
| 6 | 6.25 kHz |
| 7 | 16 kHz |

### Clock

- `HH:MM` display
- 3 × 5 digit font
- NTP sync
- Timezone setting
- Daylight-saving setting
- Optional night auto-dimming

### Display

- 13 × 5 RGB LED matrix
- Five color schemes
- Separate clock and visualizer colors
- Brightness control
- Auto dimming

### Web Configurator

Local web interface included.

Default AP:

```text
SSID: SpectroVis
Password: 1145141919810
IP: 192.168.4.1
```

Open:

```text
http://192.168.4.1
```

Configurable items:

- Mode
- WiFi
- Timezone
- Daylight saving
- Brightness
- Auto dimming
- Color scheme
- AUX gain, bias, decay
- Microphone gain, bias, decay
- Firmware update

## Pin Mapping

| Function | Pin |
|---|---:|
| I2S BCK | GPIO 27 |
| I2S WS / LRCLK | GPIO 25 |
| PCM1808 data | GPIO 34 |
| Microphone data | GPIO 35 |
| PCM1808 MCLK | GPIO 0 |
| RGB LED data | GPIO 33 |
| Mode button | GPIO 32 |

## Dependencies

- ESP32 Arduino core
- `WiFi.h`
- `WebServer.h`
- `SPIFFS.h`
- `Update.h`
- `ESP_I2S.h`
- `Adafruit_NeoPixel`

## License

Non-commercial use only.

Commercial use, resale, paid manufacturing, or use in commercial products requires permission from the project owner.

Suggested license split:

- Code: PolyForm Noncommercial License 1.0.0
- Hardware files and documentation: CC BY-NC-SA 4.0

## Disclaimer

Provided as-is without warranty.
