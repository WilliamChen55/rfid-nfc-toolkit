---
title: "Python RFID/NFC tag identification toolkit"
description: "Open-source Python toolkit for reading and identifying RFID/NFC tags on Proxmark3, Proxmark5, Flipper Zero, iCopy-XS and Chameleon Ultra: ATQA/SAK decoding, ISO 15693 inventory, JSON output."
---

# RFID/NFC Toolkit — documentation

**Hardware: [hackerwarehouse.me](https://hackerwarehouse.me)**

A Python toolkit for reading, identifying and analyzing RFID/NFC tags on hardware you own or are authorized to test.

- [Getting started](getting-started.md)
- [How to identify an unknown tag](identify-unknown-tag.md)
- [Products and recommended setups](products.md)
- [Protocol notes](protocols.md)
- [Compatibility matrix](compatibility.md)
- [FAQ](faq.md)
- [Upstream hardware references](upstream-references.md)
- [Legal notice](../LEGAL_NOTICE.md)

## What it does

- Enumerates attached readers over serial / PC-SC
- Identifies tags from ATQA, SAK, ATQB and ISO 15693 system information
- Provides CRC-A, CRC-B and UID formatting utilities
- Emits JSON for inventory and asset-management pipelines

## What it does not do

- Key or credential recovery
- Card duplication or emulation of third-party credentials
- Access-control bypass

See [LEGAL_NOTICE.md](../LEGAL_NOTICE.md) before deploying in a commercial environment.
