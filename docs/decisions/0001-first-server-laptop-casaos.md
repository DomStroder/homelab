# 0001: First server on a hand-me-down laptop with CasaOS

| Field | Value |
| --- | --- |
| Date | January to March 2026 |
| Status | Replaced by [0003](0003-mini-pc-proxmox.md) |

## Context

I wanted to block ads and tracking for the whole house with Pi-hole, and Pi-hole needs a machine that stays on. I had no server. I had an old Dell Precision 7530 laptop.

## Decision

Turn the laptop into a server: Ubuntu Server, with CasaOS on top to manage the apps. Pi-hole first, installed overnight while nobody was online, so nobody's internet went down while I worked. Then a Minecraft server through Crafty Controller, then Jellyfin for media.

## Options weighed

Not recorded for this first step. The record shows the choice only.

## Why

It cost nothing, it was on hand, and I wanted to learn it by doing it.

## What changed it

The laptop started failing: the system reported memory leaking, CasaOS would not load, the keyboard stopped responding, and SSH failed. I tried other SSH ports and logging in at the machine itself. Before buying any part I pulled the RAM and tested it. The stick was healthy; the system was misreporting memory. With the dying keyboard on top of that, I wanted a dedicated machine that is always on and built for the job. That became [0003](0003-mini-pc-proxmox.md). The laptop got a second life as a remote Windows machine.

## What it taught

- Test before replacing. The RAM was fine, so no money went into parts.
- Putting the RAM back taught me that a stick not fully seated can look like a dead machine. It goes in at an angle with even pressure until both clips click.
- Pi-hole blocks malware, bad ads and tracking at the DNS level. It does not block YouTube ads.
