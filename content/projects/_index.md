---
title: Projects
description: Open-source tools and resources for broadcast and AoIP engineers.
---

## RAVENNA Bandwidth Calculator

A clean, browser-based bandwidth calculator for Ravenna/AES67 audio streams. Built to replace a clunky spreadsheet used when planning temporary WAN services for major sports events - where fibre is expensive and over-provisioning costs money.

![RAVENNA Bandwidth Calculator](/assets/ravcalc.png "RAVENNA Bandwidth Calculator")

**[ravcalc.matt-thomas.work](https://ravcalc.matt-thomas.work)** &nbsp;·&nbsp; [Source on GitHub](https://github.com/prattledev/RAVENNA-Bandwidth-Calculator)

---

## Comrex Fleet Dashboard

A lightweight Node.js dashboard for monitoring a fleet of Comrex broadcast audio codecs. Polls the Comrex Switchboard API and presents registration status, connection state, firmware version, and IP address for every unit in a single auto-refreshing view. Useful for pre-show checks and live operational monitoring across multi-site deployments.

![Comrex Fleet Dashboard](/assets/comrex_dashboard.png "Comrex Fleet Dashboard")

[Source on GitHub](https://github.com/prattledev/comrex-dashboard)

---

## GLITS & BLITS Generator

A browser-based generator for broadcast-standard test tone sequences. Produces GLITS (the BBC/EBU stereo alignment cycle) and BLITS (the EBU 5.1 surround channel identification sequence) as 24-bit PCM WAV files at 48 kHz, with WAVE_FORMAT_EXTENSIBLE headers and stereo/5.1 channel masks. Choose -18 dBFS (EBU R68) or -20 dBFS (SMPTE RP155) alignment level, and a per-channel sequence diagram shows exactly what each tone does. Built for audio engineers who need compliant alignment tones without relying on a DAW or dedicated hardware. Runs entirely client-side in vanilla JavaScript - no backend, hosted as a static site.

![GLITS & BLITS Generator](/assets/glitsandblits.png "GLITS & BLITS Generator")

**[tones.matt-thomas.work](https://tones.matt-thomas.work)** &nbsp;·&nbsp; [Source on GitHub](https://github.com/prattledev/glits-and-blits-gen)

---

*More tools in progress.*
