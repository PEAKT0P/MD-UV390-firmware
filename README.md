# PEAKT0P RadioFoundry 2027.01 — Advanced Receiver Edition

**Independent port and modifications by PEAKT0P**

Advanced receiver functionality, spectrum analysis, digital communications and hardware-specific improvements for the TYT MD-UV390 family.

<p align="center">
  <a href="https://peakt0p.github.io/">
    <img src="https://img.shields.io/badge/PEAKT0P-Project_Hub-blue?style=for-the-badge" alt="Project Hub">
  </a>
  <a href="https://github.com/PEAKT0P/MD-UV390-firmware/releases">
    <img src="https://img.shields.io/badge/Downloads-GitHub_Releases-success?style=for-the-badge" alt="Releases">
  </a>
</p>

---

## Overview

PEAKT0P RadioFoundry is a firmware port based on **DM32-nxdn-p25**, incorporating RadioFoundry components, hardware-specific adaptations and additional functionality developed by PEAKT0P. Original firmware by [@donttellmeimcute](https://github.com/donttellmeimcute).

The project focuses on extending the capabilities of compatible handheld radios through receiver improvements, digital voice processing, signal analysis, scanning tools and enhanced user interface functionality.

### Main Features

- Karina-style Spectrum Analyzer with live spectrum visualization and waterfall.
- Advanced frequency scanning and signal identification.
- Morse RX and keyed-carrier TX.
- Automatic digital mode detection (AUTO).
- P25, DMR Tier III, NXDN, YSF, M17 and D-STAR.
- dPMR reception (RX only).
- RX Smart Gain, Digital RX Quiet and FM RX Quiet.
- Extended receiver frequency coverage.
- Satellite tracking and Doppler compensation.
- Hardware-specific 5W and 10W configurations.

## Supported Hardware

| Radio | Hardware profile | Status |
|---|---|---|
| TYT MD-UV380 | 5W | Supported |
| TYT MD-UV390 | 5W | Supported |
| Retevis RT3S | Compatible 5W | Supported |
| TYT MD-UV390 Plus | 5W | Supported |
| TYT MD-UV390 Plus | 10W | Main development target |

**Hardware compatibility is important.**

The 5W and 10W boards use different amplifier-control and backlight GPIO configurations. Always select the firmware matching the actual hardware power variant.

Do not determine the hardware version solely from the radio's model name. Check the original label and hardware configuration.

GPS availability depends on the radio itself.

---

## Spectrum Analyzer

The **Karina-style Spectrum Analyzer** is one of the main features of this firmware.

It provides real-time spectrum visualization, waterfall display, frequency selection, signal monitoring and digital signal identification.

Open it from `Tools → Spectrum` or with a long press of `5`.

### Capabilities

- Live spectrum graph.
- Waterfall visualization.
- Frequency marker and peak positioning.
- Adjustable frequency range and resolution.
- Configurable scan points and dwell time.
- Adjustable signal detection threshold.
- FM signal monitoring.
- Signal skipping and frequency bans.
- Digital signal identification.
- Manual CTCSS/DCS search.
- Direct transfer of selected frequencies to VFO.

### Spectrum Controls

| Key | Function |
|---|---|
| Encoder | Move frequency marker; scroll range at edges |
| Up / Down | Shift scan range |
| 1 / 7 | Increase / decrease frequency grid step |
| 2 / 8 | Increase / decrease scan points |
| 3 / 9 | Cycle frequency presets |
| 4 | Adjust tuning dwell time |
| 5 | Set scan start and optional end frequency |
| 6 | Toggle 12.5 / 25 kHz bandwidth |
| 0 | Toggle signal monitoring |
| * / # | Increase / decrease squelch threshold |
| OK / PTT | Transfer marker or monitored frequency to VFO |
| Long OK | Move marker to signal peak |
| SK1 (hold) | Monitor marker frequency |
| SK2 | Temporarily skip target band |
| Long SK2 | Ban target band or marker |
| Long 0 | Clear all bans and skips |
| Long # | Voice filter: V1 (keep all) → V2 (fast scan) → off |
| Long 4 | Turbo (shown as “Fast on”): quicker signal confirmation |
| Long 6 | Identify signal / detect digital mode |
| Long 7 | Open manual CTCSS/DCS search |
| Back | Cancel search, close panel or exit Spectrum |

- **V1** cuts buzzers, alarms, tones and data bursts.
- **V2** does everything V1 does and also leaves an open channel after 2.5 s without speech.
- **Turbo** confirms a caught signal faster. It is off after power-up.

**Receiver protection:** Transmission is disabled while Spectrum is active. PTT operates as OK.

---

## Frequency Scan & Receiver Tools

The firmware includes an extended scanning system designed for signal discovery and receiver monitoring.

### Frequency Scan

Available under:

`Tools → Frequency Scan`

Features include:

- RSSI-based signal detection.
- Configurable scan step and threshold.
- Automatic testing of selected receive modes.
- All RX Bands scanning.
- Individual band selection.
- Custom scan start and end frequencies.
- Signal monitoring and RX-only channel storage.
- Automatic digital signal identification.

The frequency scanner is a sequential receiver-based scanning system, not a wideband real-time spectrum receiver.

Transmission is blocked while the scanning subsystem owns the receiver.

### Extended RX Coverage

| Configuration | Receive coverage |
|---|---|
| Nominal bands | 136–174 MHz / 400–480 MHz |
| RX past bands enabled | 134–174 MHz / 200–260 MHz / 400–520 MHz |

Extended reception depends on the AT1846S tuning windows, RF filtering and antenna characteristics. Actual sensitivity outside nominal bands varies.

Standard firmware transmission limits remain 136–174 MHz and 400–480 MHz.

---

## Morse Operations

Available under:

`Tools → Morse`

| Menu item | Function |
|---|---|
| Decode Morse | Start / stop RF envelope (RSSI) Morse reception |
| Decoded text | Shows the received characters |
| Speed | 5–40 WPM (15 by default) |
| Sidetone | Tone pitch, 400–1000 Hz in 25 Hz steps (650 Hz by default) |
| Practice key | Hold Monitor to key a local tone through the speaker |
| Play CQ / callsign / 73 / message | Local practice playback, nothing is transmitted |
| Send CQ / callsign / 73 / message (FM) | Transmit over FM with an on/off keyed carrier and audio tone (keyed F2A) |

- Custom messages of your own can be played locally or sent over the air.
- When opened from a VFO in a digital mode, Morse temporarily switches it to FM and restores the previous mode on exit.
- Both radios should use the same frequency and WPM setting.
- The receiver decodes the keyed carrier, not an audio tone inside a continuous FM signal.
- Leaving the Morse menu stops reception and transmission.
- During transmission the microphone is muted, and TX frequency, calibration and safety restrictions remain active.

---

## Digital Communications

### Supported Digital Modes

| Mode | Functionality |
|---|---|
| DMR | Digital voice and trunking improvements |
| P25 Phase 1 | Conventional and trunked reception |
| NXDN | Digital voice reception |
| YSF | Digital voice |
| D-STAR | Digital voice (experimental) |
| M17 | Digital voice (experimental) |
| dPMR | RX only |

Some modes and advanced functions have different validation levels. Experimental functionality is identified separately.

### AUTO Digital Reception

AUTO mode provides automatic digital protocol detection using the decoders included in the installed firmware.

Features include:

- Sequential digital mode detection.
- Signaling identifier recognition.
- Receive-only operation.
- Supported trunking control-channel following.
- Automatic channel reacquisition.
- RX-only frequency storage.
- Manual mapping for missing voice-channel assignments.

Supported trunking functions include selected DMR Tier III and P25 Phase 1 FDMA features, as well as NXDN Type-C site information where frequency assignments are available.

AUTO mode enforces receive-only operation while controlling the receiver.

**Limitations:** P25 Phase 2 TDMA voice is not supported by this decoder. A single receiver probes protocols sequentially and may miss short transmissions.

### P25 Improvements (experimental)

- Software-based P25 Phase 1 reception on the 10W Plus profile using the HR_C6000 discriminator path.
- Receiver synchronization and timing recovery improvements.
- Simulcast echo compensation.
- Trunking control and voice frequency display.
- Site NAC diagnostics.
- P25 ADP (ARC4-40) support.
- Improved handling of consecutive calls and frequency transitions.

Simulcast compensation is an adaptive experimental receiver improvement. Its effectiveness depends on the signal conditions and cannot eliminate every form of simulcast distortion.

### DMR Tier III

- Improved channel assignment handling.
- Correct timeslot selection.
- Improved synchronization handling before voice and data transmission.
- System-specific radio ID handling.
- Improved trunking channel following.

### Motorola Capacity Plus (experimental)

Single-site Capacity Plus support, including:

- Site configuration.
- Physical LCN mapping.
- Control-channel acquisition.
- Group call following.
- Experimental transmit support with configured system parameters.

Linked Capacity Plus and several advanced network functions are not implemented.

---

## Audio & DSP Improvements

- **RX Smart Gain** — levels decoded digital voice and limits loud peaks (on/off).
- **Digital RX Quiet** — three steps of quieter decoded voice output.
- **FM RX Quiet** — three steps of quieter analog FM audio output.
- Improved digital audio FIFO handling.
- Recovery after RX audio overruns.
- Independent audio FIFO servicing.
- Improved audio continuity during digital reception.
- D-STAR TX audio profiles: Normal, Low cut and Bright.
- Improved receiver transitions between operating modes.

M17 and D-STAR audio performance depends on the hardware modem and requires continued interoperability testing.

---

## RF & Hardware

### Master Power

Available under:

`Settings → Talk & Listen → Master Power`

Provides nine selectable power levels for channels using the Default power setting.

Explicitly configured channel power levels are preserved.

A sequential power selector is also available through:

`Quick Menu → * → 1`

### Hardware-Specific Improvements

- Separate 5W and 10W amplifier configurations.
- Hardware-specific RF control GPIO mapping.
- Improved 10W backlight duty-cycle handling.
- Preserved factory calibration requirements.
- Improved receiver and modem configuration.
- Protection against invalid hardware power configurations.

Transmission remains subject to frequency limits, calibration data and hardware safety checks.

---

## User Interface & Additional Features

- Night Shift Green display theme.
- Black/Orange display theme.
- Talk Around functionality.
- Long Back shortcut to VFO.
- Improved D-STAR late-entry handling.
- Extended VFO operation.
- Satellite Tracking with Doppler compensation.
- Receiver diagnostics and signal monitoring.
- Additional scanning and operating controls.

### Satellite Tracking (experimental)

Available under:

`Tools → Satellite`

Provides satellite pass information and FM Doppler compensation.

Requires suitable location and time information and updated TLE orbital data.

Physical validation is still required.

---

## Build System

The firmware uses a reproducible build process based on the upstream DM32-nxdn-p25 source tree.

### Requirements

- Git
- Python 3
- GNU Make
- Arm GNU Toolchain 15.2.Rel1 (GCC 15.2.1)

### Build Commands

Build all standard profiles:

```bash
python3 build.py
```

Build only the 10W hardware variant:

```bash
python3 build.py --power 10w
```

Build only the 5W hardware variant:

```bash
python3 build.py --power 5w
```

Specify a custom ARM toolchain prefix:

```bash
python3 build.py --cross /path/to/arm-none-eabi-
```

Build the additional AIR RAW diagnostic profile:

```bash
python3 build.py --power 10w --air-raw
```

### Build Profiles

| Profile | Purpose |
|---|---|
| Clean | Standard firmware image |
| Debug | Additional diagnostics and hardware testing |
| AIR RAW | Additional receiver diagnostics |

The debug profile is intended for development and diagnostics, not ordinary daily operation.

### Build Artifacts

The build system generates:

- Firmware binary images.
- JSON firmware manifests.
- SHA-256 checksums.
- Build provenance information.
- License and attribution notices.

The `dist/` directory contains the generated artifacts.

GitHub Actions provides automated build validation and publishes build artifacts.

---

## Installation

**Important: Back up your codeplug before installing.**

1. Read the hardware label and identify the correct 5W or 10W configuration.
2. Back up your existing codeplug using a compatible CPS.
3. Keep the original factory firmware for your exact radio.
4. Download the matching firmware image and JSON manifest.
5. Enter DFU mode by holding `PTT + SK1` while powering on the radio.
6. Open the PEAKT0P Web Flasher.
7. Select the correct hardware variant and follow the flashing instructions.

**Web Flasher:**

https://peakt0p.github.io/dm32-web-cps-flasher/flash/

The firmware images do not include proprietary codec data. The flasher may ask for the original stock firmware file for your radio.

The bootloader is preserved by the installation procedure.

Never flash a 10W image onto a 5W board or vice versa.

---

## PEAKT0P Development Ecosystem

The firmware is part of the wider PEAKT0P radio development project.

| Project | Description |
|---|---|
| [PEAKT0P Project Hub](https://peakt0p.github.io/) | Main project website and documentation |
| [Firmware Repository](https://github.com/PEAKT0P/MD-UV390-firmware) | Firmware source and patches |
| [GitHub Releases](https://github.com/PEAKT0P/MD-UV390-firmware/releases) | Published firmware builds |
| [Web Flasher](https://peakt0p.github.io/dm32-web-cps-flasher/flash/) | Browser-based firmware installation |
| [Web CPS](https://peakt0p.github.io/dm32-web-cps-flasher/codeplug/) | Codeplug editing tools |

The project website also provides a browser-based Spectrum demonstration. This is a simulation and does not represent live radio reception.

---

## Testing & Validation

Development and validation combine:

- Host-side regression tests.
- Automated firmware builds.
- Flash and RAM usage checks.
- Hardware-specific configuration checks.
- Receiver and modem simulation.
- Real-radio testing.
- Codeplug compatibility checks.
- Physical RF validation where available.

Not every feature has the same validation status.

Experimental functionality may require additional testing on different hardware revisions, antennas, RF conditions and digital networks.

---

## Credits & Acknowledgements

Original firmware by [@donttellmeimcute](https://github.com/donttellmeimcute).

This project builds upon the work of the original DM32-nxdn-p25 developers, XE1POC and the RadioFoundry contributors.

Original copyright notices and applicable third-party license terms are preserved.

**Special thanks to Dante** for valuable technical discussions, feedback, testing and contributions throughout the development process.

Thanks to the upstream developers and the open-source radio community for their continued work and knowledge sharing.

And thanks to everyone who tests the firmware, reports issues and helps improve the PEAKT0P project.

---

## License

The firmware port is distributed under **GPL-3.0-or-later**.

Third-party components retain their respective licenses and copyright notices, including the MIT-licensed RadioFoundry components.

See the repository license files for complete terms.

---

**PEAKT0P — Built for reception. Engineered for control.**
