# WEEWOO — Dub siren + PT2399 delay

**Rev A: incomplete circuit study / NOT ready to build or manufacture.**

This native KiCad schematic is a documented first-pass core pin-level study, not an electrically complete circuit. It currently includes the XR2206, CD40106, CA3080 and PT2399 core connections. The missing circuits must be completed and checked before any PCB is produced.

## Missing / blocking items

- Verify XR2206 pinout and complete AM level, sine-shaping, output and FSK switching
- Proper XR2206 waveform selection / modulation network
- Envelope generator and CA3080 Iabc driver, zero-attack muting, output transimpedance stage
- PT2399 full input/output analog filter and feedback circuits *per manufacturer reference*
- Audio summing, input/output and delay feedback + tone, boost and kill
- Fuse, reverse polarity and all local power bypass capacitors
- Ensure noise/reference domains and caps are correct (PT2399 2.5 V versus analog 6 V)
- Electrical rule check with KiCad, bench testing and revision of BOM

## Source references

- PT2399: https://www.princeton.com.tw/en-us/Products/Multi-Media-Audio/Echo-Processor/EP-PT2399
- CA3080: https://media.digikey.com/pdf/Data%20Sheets/Intersil%20PDFs/CA3080%28A%29.pdf

Note: the project uses an embedded custom symbol library to avoid dependency on local KiCad symbol packages.
