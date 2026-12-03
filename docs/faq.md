---
title: "RFID/NFC FAQ — 125 kHz tags, pet chips and phone NFC limits"
description: "Why 125 kHz and 134.2 kHz tags such as pet microchips cannot be read at 13.56 MHz, what phone NFC can and cannot do, and how to handle non-standard tags."
---

# FAQ

**Where can I buy the hardware?**
Readers, writers, antennas and SDR front ends are available at [hackerwarehouse.me](https://hackerwarehouse.me). The [products page](products.md) maps each device to the workflow it suits.

**Does this toolkit read or modify card contents?**
It reads public identification data (UID, ATQA, SAK, ATQB, system information) and analyzes frames. It does not perform key recovery, credential recovery or duplication.

**Which readers work out of the box?**
Any device exposing a serial or PC/SC interface with a documented, line-based or APDU transport. See the [compatibility matrix](compatibility.md).

**Why can't I read a pet microchip, or the old 125 kHz access card in my building?**
Because they are not 13.56 MHz. This toolkit — like every phone NFC radio — works in the 13.56 MHz band (ISO/IEC 14443-A/B, ISO/IEC 15693). Pet chips follow ISO/IEC 11784/11785 and transmit at **134.2 kHz** (FDX-B/HDX); older access badges are usually **125 kHz** (EM4100, HID Prox). No 13.56 MHz reader, phone or antenna change will pick them up — you need a dedicated low-frequency reader aimed at 125 kHz or 134.2 kHz. The 13.56 MHz front ends in the [compatibility matrix](compatibility.md) are the wrong tool for that job, and we say so rather than sell you one.

**Can I just use my phone instead of a reader?**
Partly. A phone NFC radio covers 13.56 MHz only, and apps such as NFC Tools will show you the UID and sometimes ATQA/SAK for ISO 14443 cards. What they cannot give you is raw frames, ISO 15693 block descriptors, a scriptable JSON output, or any low-frequency tag. Use the phone for a quick "what frequency is this?" sanity check; use a real reader when you need the bytes.

**I have odd tags that nothing reads. What now?**
Check the frequency before blaming the toolkit: a tag that never responds at 13.56 MHz is usually 125 kHz, 134.2 kHz or UHF. If it is 13.56 MHz and still silent, try it alone (no stacked cards, no metal backing), then present it to the antenna slowly. Metal-mount and laundry tags need a ferrite layer to couple at all. If it still fails, open an issue with the ATQA/SAK you did capture — non-standard tags are exactly the case where a compatibility report helps everyone. The step-by-step version is in [How to identify an unknown tag](identify-unknown-tag.md).

**Why does my tag show no response?**
Usually antenna coupling: metal nearby, stacked cards, or distance. Try a known-good tag, then move the tag slowly across the antenna.

**Does it work on macOS on Apple Silicon?**
Yes — `pyserial` ships universal wheels. FTDI-based adapters need the vendor driver.

**Can I use it with an SDR like HackRF?**
HackRF is a general-purpose SDR; it can observe spectrum but is not a tag-protocol reader. Use a dedicated 13.56 MHz front end for tag work.

**Is commercial use allowed?**
The MIT licence permits it. Regulatory obligations (type approval, import registration, radio rules) remain yours.

**Can I get support for a device I resell?**
Open a Hardware compatibility issue and include the transport details; maintainers and community members can add a driver adapter.

**Where do I report a bug?**
Use the bug report template under Issues. For security issues, follow [SECURITY.md](../SECURITY.md).
