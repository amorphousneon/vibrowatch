# VibroWatch

Real-time structural resonance and anomaly detection system built on an **STM32 Blue Pill** (`STM32F103C8T6`), piezoelectric transducer, and desktop oscilloscope dashboard.

VibroWatch captures impact-induced vibrations on a metal plate, estimates the dominant natural frequency using a zero-padded FFT with parabolic peak interpolation, learns a baseline from the first 5 strikes, and flags frequency shifts outside a configurable tolerance window.

> **Branches**
> - `rust` (default) — STM32 C++ firmware (`vibrowatchback_cpp_v7/`) + Rust `eframe`/`egui` GUI (`vibrowatchfront_rust_v7/`)
> - `py` — STM32 C++ firmware (`vibrowatchback_cpp_v7/`) + Python `matplotlib` dashboard (`vibrowatchfront_py_v7.py`)

---

## Architecture

```text
27mm PZT Piezo + Bias/Clamp Network (Signal Node)
  │  (1.65 V DC bias, 1N4148 clamping diodes, 10 µF cap)
  ▼
LM358 Voltage Follower (unity-gain buffer)
  │
  ▼
STM32 Blue Pill (PA0 ADC, 1000 Hz phase-locked)
  ├──► I²C (400 kHz, 0x3C) ──► SSD1306 128×64 OLED
  ├──► PA1 (optional/hw)   ──► Active Buzzer
  └──► UART (115200 baud)  ──► CP2102 USB-to-TTL ──► Desktop GUI (Rust / Python)
```

---

## Bill of Materials

| Component | Qty | Notes |
| :--- | :---: | :--- |
| STM32 Blue Pill (`STM32F103C8T6`) | 1 | Main microcontroller |
| CP2102 USB-to-TTL adapter | 1 | Flashing + 115200 baud UART telemetry |
| SSD1306 128×64 I²C OLED | 1 | Address `0x3C`, `OLED_RESET = -1` (optional) |
| LM358 dual op-amp (DIP-8) | 1 | Voltage-follower impedance buffer |
| 27 mm PZT piezoelectric disc | 1 | Vibration transducer |
| 100 kΩ resistors | 2 | Voltage divider setting 1.65 V DC bias |
| 1N4148 diodes | 2 | Signal node clamping protection |
| 10 µF electrolytic capacitor | 1 | Signal node to GND |
| Active buzzer | 1 | Wired to `PA1` (not yet driven in `v7` firmware) |

---

## Schematics & Wiring

### Pin-to-Pin Connections

#### CP2102 (USB-to-TTL) → STM32 Blue Pill
| CP2102 | STM32 Blue Pill | Notes |
| :--- | :--- | :--- |
| `RXI` | `PA9` (`TX1`) | UART receive ← MCU transmit |
| `TXD` | `PA10` (`RX1`) | UART transmit → MCU receive |
| `+5V` | `5V` | Powers Blue Pill `+5V` rail |
| `GND` | `GND` | Common ground rail |
| `3V3` | `NC` *(or 3.3 V rail)* | Leave unconnected when powering via `+5V` to avoid fighting the Blue Pill's onboard 3.3 V regulator |

#### SSD1306 OLED → STM32 Blue Pill
| OLED | STM32 Blue Pill |
| :--- | :--- |
| `VCC` | `3.3V` |
| `GND` | Common `GND` |
| `SCL` | `PB6` |
| `SDA` | `PB7` |

#### Active Buzzer → STM32 Blue Pill
| Buzzer | STM32 Blue Pill |
| :--- | :--- |
| `+` (Positive) | `PA1` |
| `-` (Negative) | Common `GND` |

#### LM358 Op-Amp
| LM358 Pin | Name | Connection |
| :--- | :--- | :--- |
| Pin `1` | `OUT1` | STM32 `PA0` |
| Pin `2` | `IN1-` | Jumper wire directly to **Pin `1` (`OUT1`)** |
| Pin `3` | `IN1+` | Piezo **Signal Node** |
| Pin `4` | `GND` | Common `GND` |
| Pin `8` | `VCC` | `3.3V` or `5V` rail |

#### Piezo Front-End (Signal Node)
All components below meet at a single breadboard row (**Signal Node**) feeding **LM358 Pin 3**:

- **2× 100 kΩ Resistors:** One from `3.3V` → Signal Node; one from `GND` → Signal Node (sets 1.65 V DC bias).
- **2× 1N4148 Clamping Diodes:**
  - `D1`: Signal Node → `3.3V` (black cathode band facing **`3.3V`**).
  - `D2`: `GND` → Signal Node (black cathode band facing **Signal Node**).
- **27 mm PZT Piezo:** White/silver center (`+`) → Signal Node; outer brass ring (`-`) → Common `GND`.
- **10 µF Capacitor:** Positive leg → Signal Node; negative leg → Common `GND`.

> **Breadboard Verification Checklist**
> - **LM358 Pin 2 (`IN1-`)** must be jumpered directly to **Pin 1 (`OUT1`)** to close the unity-gain voltage-follower feedback loop—do **not** leave it floating.
> - **LM358 Pin 8 (`VCC`)** must be connected to **`3.3V` or `5V`**, **not** `GND`.

---

### Circuit Diagrams

#### 1. STM32 Blue Pill ↔ CP2102, OLED & Active Buzzer
```text
 +-------------+                        +-----------------+
 |   CP2102    |                        | STM32 BLUE PILL |
 |  (USB-TTL)  |                        |                 |
 |         RXI +----------------------->+ PA9  (TX1)      |
 |         TXD +----------------------->+ PA10 (RX1)      |
 |         +5V +----------------------->+ 5V  ---+        |
 |         GND +--------+-------------->+ GND    |        |
 |         3V3 + (NC*)  |               |        v        |
 +-------------+        |               |    [+5V RAIL]   |
                        |               |                 |
                        |               | 3.3V +----------> [+3.3V RAIL]
                        |               | PB6  +----------> OLED SCL
                        |               | PB7  +----------> OLED SDA
                        |               | PA1  +----------> BUZZER (+)
                        |               | PA0  +<---------- LM358 PIN 1
                        |               +-----------------+
                        |
                        +---> [COMMON GND RAIL] (OLED, Buzzer -, LM358)
```
*\*Leave CP2102 `3V3` unconnected if using the STM32 Blue Pill's onboard `3.3V` regulator via `+5V`.*

#### 2. Signal Node (Bias Divider, Clamping Diodes, Cap & 27 mm PZT Piezo)
```text
 [+3.3V RAIL] ----+-------------------+
                  |                   |
              [100k Ohm]          --- (Cathode / Black Band)
                  |               /_\  1N4148 (D1)
                  |                |
                  +--------+-------+-------------+---> [SIGNAL NODE]
                           |                     |     (to LM358 Pin 3)
                  +--------+-------+------+------+
                  |        |       |      |
              [100k Ohm]  ---    ( + )  [ + ] Silver Center
                  |       /_\   [10uF] ( PZT )
                  |        |     ( - ) (PIEZO)
                  |   1N4148 (D2)  |    [ - ] Brass Ring
                  |  (Band to Node)|      |
                  +--------+-------+------+----------> [COMMON GND RAIL]
```

#### 3. LM358 Buffer Stage → STM32 ADC
```text
                    +-------------------+
 [+5V / +3.3V] ---->+ 8 (VCC)    (OUT1) 1 +----+----> STM32 PA0 (ADC)
                    |                   |      |
 [SIGNAL NODE] ---->+ 3 (IN1+)   (IN1-) 2 +----+  (Jumper Pin 1 to 2)
                    |                   |
 [COMMON GND] ----->+ 4 (GND)           |
                    +-------------------+
```

---

## Firmware Pipeline (`vibrowatchback_cpp_v7`)

The firmware runs a deterministic 5-stage loop in `vibrowatch_cpp_v7.ino` / `vibrowatch_cpp_v7.cpp`:

1. **Phase-Locked Sampling:** Collects `SAMPLES = 64` readings from `PA0` at `SAMPLING_FREQ = 1000 Hz` (`1000 µs` period, 500 Hz Nyquist) using a cumulative `micros()` deadline to avoid drift.
2. **Waveform Streaming & Stats:** Prints all 64 raw integer ADC samples (one per line) over UART, flushes, and tracks `raw_min`, `raw_max`, and `raw_sum`.
3. **Impact Gate:** Computes un-gained AC peak-to-peak amplitude (`raw_max - raw_min`). Typical idle noise is ~2–4 counts; processing triggers when `peak_to_peak > IMPACT_THRESHOLD` (`15.0`).
4. **FFT & Sub-Bin Peak Estimation** (triggered only when not in lockout):
   - Subtracts DC mean, multiplies by `AC_GAIN = 6.0`, and zero-pads from 64 to `FFT_SIZE = 256` (`FREQ_RES = 3.90625 Hz/bin`).
   - Applies a **Hamming window** (`FFT_WIN_TYP_HAMMING`), computes forward FFT via `arduinoFFT`, and converts complex output to magnitude.
   - Scans bins `2..127` for the peak bin (`peak_bin`).
   - Applies **parabolic interpolation** across `(peak_bin - 1, peak_bin, peak_bin + 1)` when `3 <= peak_bin < 127` for sub-bin frequency resolution:

    ```math
    p = \frac{1}{2} \cdot \frac{\alpha - \gamma}{\alpha - 2\beta + \gamma}, \quad f_{\text{dom}} = (\text{peak\_bin} + p) \cdot \Delta f
    ```
   - Ignores peaks with `dominant_freq <= 10.0 Hz`.
5. **State Machine & Event-Driven OLED:** Updates the SSD1306 display only when `oled_dirty` is set to avoid unnecessary I²C traffic.

### Firmware Parameters

| Macro | Default | Description |
| :--- | :--- | :--- |
| `PIEZO_PIN` | `PA0` | ADC input pin |
| `SAMPLES` | `64` | Real ADC samples per frame |
| `FFT_SIZE` | `256` | Zero-padded FFT length (must be power of 2) |
| `SAMPLING_FREQ` | `1000` | Sampling rate in Hz (Nyquist = 500 Hz) |
| `AC_GAIN` | `6.0` | Software gain applied only to FFT input |
| `IMPACT_THRESHOLD` | `15.0` | Un-gained peak-to-peak ADC count threshold |
| `CALIBRATION_STRIKES` | `5` | Strikes averaged to compute baseline frequency |
| `TOLERANCE` | `5.0` | ±Hz window around baseline for `MATCHED` |
| `LOCKOUT_MS` | `300` | Post-strike debounce lockout (ring-down rejection) |
| `SCREEN_TIMEOUT_MS` | `10000` | Hold duration on OLED before reverting to `READY` |
| `HEARTBEAT_INTERVAL_MS` | `500` | Idle `$TEL` packet interval |

### State Machine

| State (`status_msg`) | Transition | OLED Output |
| :--- | :--- | :--- |
| `CALIBRATING` | Initial state before first valid strike | `CALIBRATE` / `Strike plate: 0/5` |
| `CAL` | Valid strikes `1..4` recorded during calibration | `CALIBRATE` / `Strike plate: n/5` |
| `READY` | `cal_count == 5` (baseline locked), or after `SCREEN_TIMEOUT_MS` idle | `Calibrated` / `Base: <f> Hz` |
| `MATCHED` | Post-calibration strike with `|f - baseline| <= TOLERANCE` | `FREQUENCY MATCHED` / `<f> / <base> Hz` |
| `NEW` | Post-calibration strike with `|f - baseline| > TOLERANCE` | `NEW FREQ DETECTED` / `<f> / <base> Hz` |

---

## Flashing the Firmware

### Boot Jumper Configuration (STM32 Blue Pill)

| Mode | `BOOT0` | `BOOT1` | Notes |
| :--- | :---: | :---: | :--- |
| **Upload / Flash** | `1` | `0` | Required for serial bootloader flashing |
| **Run Firmware** | `0` | `0` | Both jumpers aligned in a single line (`0`) |

### Method 1: Arduino IDE
Install the following libraries via Library Manager (with the STM32 core selected):
- `Adafruit_GFX`
- `Adafruit_SSD1306`
- `arduinoFFT` (templated `ArduinoFFT<double>` v2.x API)

1. Set the `BOOT0` jumper to `1` (`BOOT1` at `0`) and reset the board.
2. Open `vibrowatchback_cpp_v7/vibrowatch_cpp_v7.ino`.
3. Select the STM32 Blue Pill board target (`Generic STM32F1 series` / `GenF1`), set the upload method to serial, select the CP2102 port (e.g., `/dev/ttyUSB0`), and click **Upload**.
4. Move `BOOT0` back to `0` (both jumpers aligned at `0`) and reset to run the firmware.

### Method 2: `stm32flash` CLI (Fallback)
If uploading directly through the Arduino IDE fails, flash the compiled `.ino.bin` manually with `stm32flash`:

1. Set `BOOT0` to `1` (`BOOT1` at `0`).
2. Run:
   ```bash
   stm32flash -w <path/to/build/STMicroelectronics.stm32.GenF1/sketch.ino.bin> -v -g 0x08000000 /dev/ttyUSB0
   ```
   Example output on a healthy flash:
   ```text
   stm32flash 0.7

   http://stm32flash.sourceforge.net/

   Using Parser : Raw BINARY
   Size         : 45156
   Interface serial_posix: 57600 8E1
   Version      : 0x30
   Option 1     : 0x00
   Option 2     : 0x00
   Device ID    : 0x0410 (STM32F10xxx Medium-density)
   - RAM        : Up to 20KiB  (512b reserved by bootloader)
   - Flash      : Up to 128KiB (size first sector: 4x1024)
   - Option RAM : 16b
   - System RAM : 2KiB
   Write to memory
   Erasing memory
   Wrote and verified address 0x0800b064 (100.00%) Done.

   Starting execution at address 0x08000000... done.
   ```
3. Return both jumpers to `0` (single line) so the firmware boots normally on subsequent resets/power cycles.

---

## UART Serial Protocol

**Line format:** Newline-delimited ASCII (`\n`) at `115200` baud (8N1).

### 1. Raw Waveform Samples
64 lines per sampling cycle, each containing a single integer ADC reading (centered around ~512 counts with the 1.65 V DC bias on a 10-bit `analogRead` scale):
```text
516
517
524
...
```

### 2. Telemetry Packet (`$TEL`)
Sent immediately after an impact event and every `500 ms` while idle:
```text
$TEL,<dominant_freq>,<status_msg>,<baseline_freq>,<cal_count>
```

| Field | Type | Example | Description |
| :--- | :--- | :--- | :--- |
| `0` | Literal | `$TEL` | Packet header |
| `1` | `float` (2 dp) | `142.38` | Most recent dominant frequency (Hz) |
| `2` | `string` | `MATCHED` | Current state (`CALIBRATING`, `CAL`, `READY`, `MATCHED`, `NEW`) |
| `3` | `float` (2 dp) | `140.12` | Learned baseline frequency (Hz; `0.00` until calibrated) |
| `4` | `int` | `5` | Valid calibration strikes collected |

---

## Desktop Dashboards

### Rust GUI (`vibrowatchfront_rust_v7`)
Built with `eframe` `0.27.2` and `serialport` `4.3.0` (`vibrowatch_gui` v2.4.0).

- **Dynamic Serial Worker:** Background thread parses interleaved waveform integers and `$TEL` CSV packets with non-blocking 20 ms reads and automatic reconnect retry (800 ms backoff).
- **Live Oscilloscope Plot:** 200-sample rolling buffer (`MAX_POINTS = 200`), default view centered at `Y = 512 ± 300` (`212..812`).
- **Interactive Controls:** Pan, box-zoom, view history stack, configurable render FPS (`target_fps = 60` default), pause/resume waveform, and runtime serial port switching dialog.

#### Build & Run
```bash
cd vibrowatchfront_rust_v7
cargo run --release
```

Prebuilt release binaries are also included in the repository:
- Linux: `vibrowatchfront_rust_v7/target/release/vibrowatch_gui`
- Windows: `vibrowatchfront_rust_v7/target/x86_64-pc-windows-gnu/release/vibrowatch_front_rust_v7_windows.exe`

### Python Dashboard (`py` branch)
```bash
git checkout py
python3 vibrowatchfront_py_v7.py
```

---

## Repository Structure

```text
vibrowatch/
├── vibrowatchback_cpp_v7/
│   ├── vibrowatch_cpp_v7.ino       # STM32 Arduino sketch (sampling, FFT, OLED, UART)
│   └── vibrowatch_cpp_v7.cpp       # C++ firmware source
├── vibrowatchfront_rust_v7/
│   ├── Cargo.toml                  # Rust crate manifest (vibrowatch_gui v2.4.0)
│   ├── Cargo.lock
│   ├── src/
│   │   └── main.rs                 # Serial thread, $TEL parser, egui oscilloscope
│   └── target/                     # Prebuilt Linux & Windows release binaries
├── LICENSE                         # GNU GPL v3.0
└── README.md
```

---

## Limitations & Notes

- **Single-channel sensing:** Currently reads one piezo transducer on `PA0`. Scaling to multiple nodes can be done with an analog multiplexer (e.g., `74HC4067`).
- **Sampling vs. UART blocking:** The 64 raw samples are printed synchronously inside `loop()` after each acquisition window, which creates a brief gap between consecutive sampling bursts.
- **ADC resolution:** While the STM32F103 ADC hardware is 12-bit, the default Arduino `analogRead()` scale centers the 1.65 V DC bias around `512` counts (matching `CENTER_Y = 512.0` in the GUI). Update `CENTER_Y` and `IMPACT_THRESHOLD` if you call `analogReadResolution(12)`.
- **Buzzer pin:** `PA1` is included in the hardware schematic for an active buzzer, though the `v7` firmware does not currently drive it.
- **Prebuilt binaries:** Committed executables live under `target/`; rebuild locally with `cargo build --release` if targeting a different platform or verifying source integrity.

---

## Authors & License

Created by **Kameron** and **amorphousneon**.  
Licensed under the [GNU General Public License v3.0](LICENSE).
