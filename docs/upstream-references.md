---
title: "Upstream references — magic cards, O.MG and USBNinja documentation"
description: "Official upstream documentation for cloning cards (magic cards), O.MG Cable firmware and USBNinja Professional: where to read the source notes instead of a stale mirror."
---

# Upstream and related hardware references

These are the authoritative upstream sources for hardware we stock or support. We link
them instead of mirroring them: card notes, payload tooling and firmware build steps
change often, and the maintainers' repositories stay current.

## Magic cards (cloning cards) — Proxmark3 card notes

- Source: [RfidResearchGroup/proxmark3 — magic_cards_notes.md](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/magic_cards_notes.md)
- What it covers: the difference between the magic-card generations, which cards expose a
  writable UID / block 0, and how card behaviour maps onto Proxmark3 firmware revisions.
- Read it before buying cards: the generation printed on a listing is not always the
  generation you receive.
- Cards and fobs we stock: [Cloning cards and fobs](https://hackerwarehouse.me/cloning-cards/)

## O.MG — setup and firmware

- Source: [o.mg.lol — setup](https://o.mg.lol/setup/)
- What it covers: first-time provisioning of an O.MG cable, firmware update flow, and the
  configuration interface used to stage payloads.
- Upstream firmware repo: [O-MG on GitHub](https://github.com/O-MG/)
- Hardware: [O.MG Cable Elite](https://hackerwarehouse.me/product/o-mg-cable-elite/)

## USBNinja Professional — upstream repository

- Source: [USBNinjaRRG/USBNinjaProfessional](https://github.com/USBNinjaRRG/USBNinjaProfessional)
- What it covers: the payload toolchain, build steps and the hardware notes for the
  Professional line (cable, remote and antenna package).
- Hardware: [USBNinja category](https://hackerwarehouse.me/product-category/badusb/usb-ninja/)

## Scope and legal boundary

Every reference above is documentation for hardware you already own or are authorized to
test. Nothing here enables credential recovery, third-party card duplication or
access-control bypass. See [LEGAL_NOTICE.md](../LEGAL_NOTICE.md) before commercial use.

If a link here goes stale, open an issue in this repository rather than relying on a
cached copy.
