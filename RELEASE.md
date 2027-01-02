# PEAKT0P RadioFoundry 2027.01.1 — FM RX Quiet Update

Independent firmware development by PEAKT0P.

### Changes
- **FM RX Quiet reworked:** it now controls the AT1846S receiver audio gain, separately from the volume knob.
- Off keeps the stock level; Quiet 1 / 2 / 3 are progressively quieter.
- Also works in the Spectrum Analyzer when squelch opens.

### Which file to flash
- `rfoundry-mduv380-uv390-…-clean.bin` — 5W models
- `rfoundry-mduv380-10w-uv390-…-clean.bin` — MD-UV390 Plus 10W

⚠️ Check your hardware power version before flashing.

Based on [DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25) and RadioFoundry.
