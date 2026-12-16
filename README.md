<p align="center">
  <img src="https://raw.githubusercontent.com/i-am-unbekannt/orbital-cannon/refs/heads/main/img/logo.png" alt="OrbitalCannon" width="120">
</p>

<h1 align="center">OrbitalCannon</h1>

<p align="center">
  <strong>Docker-native RMM &amp; Security Platform</strong><br>
  Remote management, live inventory and operations — in one console.
</p>

<p align="center">
  <img alt="Status"  src="https://img.shields.io/badge/status-in%20development-e74c3c">
  <img alt="Release" src="https://img.shields.io/badge/release-coming%20soon-1f2430">
  <img alt="Stack"   src="https://img.shields.io/badge/stack-PHP%208.3%20·%20FastAPI%20·%20MariaDB-338ced">
</p>

---

## Still in development — coming soon

OrbitalCannon is under active development. We're polishing the last details,
hardening security and refining the interface before the tool goes public.

**OrbitalCannon is not yet available for public use.** Thank you for your
interest and your patience — the launch is getting closer.

> Feedback, ideas and suggestions are always welcome — feel free to open an
> [issue](../../issues).

---

## What to expect

A little preview of the extras OrbitalCannon brings to the table:

| | Highlight |
|---|---|
| **Dashboard / world map** | KPIs at a glance, GEO-IP markers on a live world map and clickable "Recent Connections". |
| **Live client inventory** | hardware, installed applications and metrics **updated live, second by second**: CPU, RAM and network traffic per interface. |
| **Live remote terminal** |  a full shell per client right in the browser, with a persistent session and live output. |
| **Network Observatory** |  live gateway traffic as a smooth trend chart, broken down per Docker service including mini sparklines. |
| **Groups & locations** |  organize clients into groups or sites and spot them by color across the overview. |
| **Operations console** |  load/stress testing in a HUD look: lock-on-target, countdown, one test at a time (enforced server-side). |
| **One-click client builds** |  ready-to-run agent packages per platform with an embedded, one-time token (native EXE build in progress). |
| **Tor hidden service** |  `.onion` reachability in one click; clients bring portable Tor along when needed. |
| **Roles, themes & modules** |  RBAC with multiple roles, modules you can switch off, and several dark/light themes (incl. the OSINT console). |

---

## Secure by design

Argon2id hashing · prepared statements throughout · CSRF protection on every POST ·
output escaping in the view and JS layers · input validation · IP rate limiting ·
hardened sessions · audit logs · secrets via ENV only · containers run as non-root.

---

## Tech stack

**PHP 8.3** (PSR-4, in-house core framework) · **FastAPI** gateway (Python) ·
**MariaDB** · **Redis** · **Nginx** — all **Docker-native**, up and running in
minutes via `setup.sh`.

---

### Sneak peeks
<p align="center">
  <img src="https://raw.githubusercontent.com/i-am-unbekannt/orbital-cannon/refs/heads/main/img/dash.png">
  <img src="https://raw.githubusercontent.com/i-am-unbekannt/orbital-cannon/refs/heads/main/img/att.png">
  <img src="https://raw.githubusercontent.com/i-am-unbekannt/orbital-cannon/refs/heads/main/img/att0.png">
</p>

---

## Status

| | |
|---|---|
| **Phase** | Active development |
| **Public release** | Coming soon |
| **Early access** | Not yet available |

---

<p align="center"><sub>OrbitalCannon · Remote Management &amp; Security · © 2026 — All rights reserved.</sub></p>
