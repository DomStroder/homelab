# 0002: Ubuntu Server as the first Linux install

| Field | Value |
| --- | --- |
| Date | Early March 2026 |
| Status | Evolved: the host now runs Proxmox, and the containers run Ubuntu or Debian |

## Context

I did not know Linux yet, and the first server ([0001](0001-first-server-laptop-casaos.md)) needed an operating system.

## Decision

Ubuntu Server on the laptop, installed by following guides and an AI chat step by step, typing every command myself.

## Options weighed

Not recorded for this step.

## Why

I was learning as I went, and I followed guides to do it.

## Where it stands now

- The host runs Proxmox VE, which is built on Debian 13.
- Inside, 6 containers run Ubuntu 24.04 and 6 run Debian (checked 2026-11-26).
