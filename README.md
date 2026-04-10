# Interactive Panda

An interactive stuffed panda augmented with an ESP32 microcontroller and capacitive-touch copper tape sensors. When a user touches designated areas on the panda, the ESP32 triggers responses — lights, sounds, or other outputs — giving the toy a second life as an embedded systems artifact.

The aesthetic intentionally exposes the hardware: copper tape traces run across the panda's surface for a mixed-reality feel, and wires snake along the back side to evoke the idea of an exoskeleton that amplifies the panda's natural form.

![Panda front view](assets/panda/panda1.jpg)
![Panda with copper tape detail](assets/panda/panda2.jpg)

---

## Materials

| Item | Details |
|------|---------|
| Microcontroller | ESP32 (e.g. LilyGo T-Display S3, or any ESP32 dev board with enough GPIO) |
| Stuffed animal | Medium-sized panda plush (~30 cm) |
| Copper tape | Conductive adhesive copper foil tape, ≥ 5 mm wide |
| Jumper wires | Male-to-male and male-to-female, assorted lengths |
| Output device | LED strip, buzzer, or small speaker — choose based on desired interaction |
| USB cable | Matching your ESP32 board (USB-C or micro-USB) |
| Host computer | Any OS — used only for flashing firmware |
| Power source | USB power bank or 5 V USB adapter for standalone use |

---

## Wiring

1. **Copper tape sensors** — Cut strips of copper tape and adhere them to the panda at the spots you want to be touch-sensitive (paws, belly, ears are good candidates). Leave a small tail of tape accessible on the inside seam or the back.
2. **Connect sensors to GPIO** — Solder or press a short jumper wire to the tail of each copper tape strip. Connect the other end to a GPIO pin on the ESP32 that supports touch sensing (`T0`–`T9` on most ESP32 boards; these are pins `GPIO 4, 0, 2, 15, 13, 12, 14, 27, 33, 32`).
3. **Connect output** — Wire your LED/buzzer/speaker to another GPIO output pin and GND. For an LED, add a 220 Ω resistor in series.
4. **Route wires** — Thread wires through the panda's back seam so they run along the spine. Hot-glue or tape them down loosely to create the exoskeleton look.
5. **Power** — Connect the ESP32 to USB power. No external power supply is needed if using a low-current output like an LED or passive buzzer.

```
Copper tape (ear) ──── GPIO 4  (T0)
Copper tape (paw L) ── GPIO 13 (T4)
Copper tape (belly) ── GPIO 27 (T7)
LED anode ───────────── GPIO 26 ── 220Ω ──┐
                                           LED
LED cathode ──────────────────────────── GND
```

---

## Software

### Requirements

- [Arduino IDE](https://www.arduino.cc/en/software) 2.x **or** [PlatformIO](https://platformio.org/)
- ESP32 board package — install via Arduino Board Manager:
  - Open **File → Preferences**, add this URL to *Additional boards manager URLs*:
    ```
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
    ```
  - Open **Tools → Board → Boards Manager**, search `esp32`, install **esp32 by Espressif Systems**.

### Libraries

No external libraries are required. The ESP32 Arduino core includes the built-in `TouchRead` and `analogRead` functions used in this project.

### Installation

1. Clone or download this repository.
2. Open `panda_sketch/panda_sketch.ino` in Arduino IDE.
3. Select your board under **Tools → Board** (e.g. *ESP32 Dev Module*).
4. Select the correct port under **Tools → Port**.
5. Click **Upload** (→).

### Configuration

At the top of `panda_sketch.ino`, adjust these constants to match your wiring:

```cpp
// Touch-sensitive GPIO pins (must support capacitive touch)
#define PIN_EAR     4
#define PIN_PAW     13
#define PIN_BELLY   27

// Output pin
#define PIN_LED     26

// Touch threshold — lower value = more sensitive
// Run the serial monitor first to see raw readings, then set this
#define TOUCH_THRESHOLD  40
```

---

## Usage

1. Power the ESP32 via USB.
2. Touch a copper tape area on the panda.
3. When the raw touch reading drops below `TOUCH_THRESHOLD`, the output (LED/buzzer) activates.
4. Open **Tools → Serial Monitor** at **115200 baud** to view live touch readings and debug the threshold for your environment.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Touch never triggers | Threshold too low | Increase `TOUCH_THRESHOLD` |
| Touch always triggered | Threshold too high or noisy environment | Decrease `TOUCH_THRESHOLD`; keep wires short |
| No serial output | Wrong baud rate | Set Serial Monitor to 115200 |
| LED stays on | Output pin logic inverted | Swap `HIGH`/`LOW` in sketch |

---

## Project Structure

```
panda_sketch/
└── panda_sketch.ino   ← main Arduino sketch
assets/panda/
├── panda1.jpg         ← front view
├── panda2.jpg         ← copper tape detail
├── panda3.jpg         ← back / wiring
├── panda4.jpg         ← assembled
├── panda5.jpg         ← in use
└── video.mp4          ← demo video
```

---

*Creative Embedded Systems — Spring 2026 · Olivier Estime*
