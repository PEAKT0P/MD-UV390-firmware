# PEAKT0P RadioFoundry 2027.01.2 — Messaging Update

Independent firmware development by PEAKT0P.

### Changes
- **DMR:** new **Messages → New DMR message** entry, sends to the current PTT target (talkgroup or radio ID).
- **APRS:** sending with an empty “To callsign” now shows a hint instead of “Couldn't send”.
- **M17 text messages (experimental):** send and receive SMS on M17 channels via **Messages → New M17 message**.

### M17 messaging notes
- A callsign must be set. Messages go to the channel destination (ALL by default).
- No delivery confirmation.
- Not sent on encrypted channels.
- Up to 143 bytes of UTF-8 text.
- Packet frames are checked against libm17; not yet tested on air.

### Which file to flash
- `rfoundry-mduv380-uv390-…-clean.bin` — 5W models
- `rfoundry-mduv380-10w-uv390-…-clean.bin` — MD-UV390 Plus 10W

⚠️ Check your hardware power version before flashing.

Based on [DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25) and RadioFoundry.
