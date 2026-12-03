---
title: "How to identify an unknown RFID or NFC tag"
description: "A practical checklist for identifying an unknown RFID/NFC tag: determine the frequency band first, then capture ATQA/SAK or ATQB, map the SAK to a tag family, and record the result."
---

# How to identify an unknown RFID or NFC tag

You found a tag with no markings, or one you cannot match to anything you know. Before reaching for a tool, work out **which frequency band it lives in** — that single fact rules out most possibilities and tells you whether a 13.56 MHz reader can see it at all.

## Step 1 — Determine the band

| Band | Common tags | Typical form factor |
| --- | --- | --- |
| 13.56 MHz | ISO/IEC 14443-A (MIFARE Classic/Ultralight/DESFire, NTAG), ISO/IEC 14443-B, ISO/IEC 15693 (ICODE, Tag-it) | Access badges, key fobs, phone stickers, library and asset labels |
| 125 kHz | EM4100/EM4200, HID Prox, T5577 blanks | Older access badges, clonable fobs |
| 134.2 kHz | ISO/IEC 11784/11785 FDX-B, HDX | Animal microchips |
| 860–960 MHz | EPC Class 1 Gen 2 (UHF) | Vehicle stickers, warehouse labels, long-range inventory |

Quick triage:

- **A phone reads it** → 13.56 MHz. Phones cover ISO 14443 and 15693 only.
- **A phone is silent, a low-frequency reader beeps** → 125 kHz or 134.2 kHz.
- **It reads at a metre or more** → almost certainly UHF.
- **It is a pet chip** → 134.2 kHz, ISO 11784/11785. Nothing in the 13.56 MHz world will see it.

If the tag is silent at 13.56 MHz, stop here: no software setting or antenna change will move it into another band.

## Step 2 — Capture the identification frame (13.56 MHz)

For ISO/IEC 14443-A, the tag answers a REQA with an **ATQA** (2 bytes) and, after the anti-collision loop, a **SAK** (1 byte). Together they identify the family well enough for most work:

| SAK | Family | Notes |
| --- | --- | --- |
| `0x00` | MIFARE Ultralight / NTAG | 7-byte UID common |
| `0x08` | MIFARE Classic 1K | Sector-based, keys required for data |
| `0x09` | MIFARE Mini | 320-byte variant |
| `0x18` | MIFARE Classic 4K | Sector-based |
| `0x20` | ISO/IEC 14443-4 compliant | DESFire, JavaCard, some passports |
| `0x28` | SmartMX with 14443-4 | Payment and ID documents |

The ATQA tells you the UID length and the bit-frame type; its high nibble (`0x04`, `0x02`, `0x44`, …) distinguishes 4-byte from 7-byte UID tags, which matters when you write inventory rules.

For ISO/IEC 14443-B the tag returns an **ATQB** containing the PUPI and application data — there is no SAK equivalent.

For ISO/IEC 15693 the tag answers an **Inventory** command with its 8-byte UID; a **Get System Information** call returns the DSFID, AFI and IC reference, which is usually enough to name the chip family.

## Step 3 — Record what you found

Log, at minimum: band, UID, ATQA, SAK (or ATQB / DSFID+IC reference), and the reader model. UIDs are not globally unique across manufacturers, so the UID alone does not identify a tag — the frame does.

## What this does not do

Identification is not decryption. Reading the sector contents of a MIFARE Classic card, for example, needs its keys, and that is outside the scope of this toolkit — see the [FAQ](faq.md) and the project [legal notice](../LEGAL_NOTICE.md).

## Doing it with the toolkit

`rfidtoolkit identify` performs steps 2 and 3 against any supported reader and prints JSON, so results can go straight into an inventory or asset record:

```bash
rfidtoolkit identify --port COM5 --json
```

Supported readers and their status are listed in the [compatibility matrix](compatibility.md). If your device is missing, a report is welcome.