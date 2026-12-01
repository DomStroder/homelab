# 0003: Dedicated mini PC running Proxmox, started fresh

| Field | Value |
| --- | --- |
| Date | Ordered 2026-03-07; Proxmox running 2026-03-13; fully moved over 2026-03-16 |
| Status | Current |

## Context

The laptop server was failing ([0001](0001-first-server-laptop-casaos.md)) and could not keep up with what I was running on it. On paper the laptop was more powerful than the mini PC I was looking at, so I did not rush.

## Decision

A Minisforum NAB6 Lite mini PC (Intel i5-12600H, 12 cores and 16 threads, 1 TB NVMe) with an external hard drive for backups, running Proxmox VE. I did not copy the old setup over. I started fresh.

## Options weighed

- Keep the laptop, which was more powerful on paper.
- Copy the CasaOS setup onto new hardware.
- Start fresh on Proxmox. Chosen.

## Why

- The mini PC is low power but can do everything I needed and more.
- Proxmox splits it into containers, so I can use the mini PC to its full potential, with each job in its own container.
- A dedicated machine that stays on, instead of a laptop with a failing keyboard.

## Timeline

Ordered 2026-03-07, arrived 2026-03-10, first build 2026-03-11, Proxmox running 2026-03-13, everything moved over by 2026-03-16.
