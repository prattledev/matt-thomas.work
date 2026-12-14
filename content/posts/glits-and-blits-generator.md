---
date: 2026-04-26T12:00:00Z
lastmod: 2026-12-14T12:00:00Z
draft: false
categories:
  - Broadcast Technology
  - Tools
tags:
  - Audio Engineering
  - Broadcast
  - Tools
  - Test Tones
title: "GLITS & BLITS Generator"
description: "A browser-based tool for generating broadcast-standard GLITS and BLITS test tone sequences as 24-bit WAV files - without needing a DAW, dedicated hardware or even a server."
cover:
  image: glitsandblits.png
  alt: "GLITS & BLITS Generator"
---

GLITS and BLITS are two broadcast-standard test tone sequences that most audio engineers have encountered but few have had a convenient way to generate from scratch.

**GLITS** - Graham's Line Identification Tone Sequence, named after its creator Graham Haines at the BBC - is the BBC/EBU stereo alignment standard. It runs as a 4-second cycle of 1 kHz tone at -18 dBFS on both channels, with timed interruptions on each channel in turn to identify left and right. It is the tone you hear at the top of a contribution feed or at the start of a tape, and it tells you the line is up, the levels are correct, and the channels are the right way round.

**BLITS** - Black & Lane's Identification Tones for Surround - is the EBU Tech 3304 equivalent for 5.1 surround. It runs sequential 600 ms identification bursts, one per speaker position, using specific frequencies assigned to each channel, across a full 13.4-second cycle. It is used to verify that a 5.1 path is correctly routed end to end and that nothing has been swapped or dropped in the chain.

Both are well-defined standards. Generating them correctly - at the right level, with the right timing, with proper WAVE_FORMAT_EXTENSIBLE headers at 24-bit/48 kHz - has historically required either a DAW session, dedicated signal generator hardware, or a file sourced from somewhere else and hoped to be correct.

So I built a tool to generate them directly in the browser.

**[GLITS & BLITS Generator](https://tones.matt-thomas.work)** is a simple web application that produces compliant GLITS and BLITS sequences as 24-bit PCM WAV files at 48 kHz. Select the sequence type, choose an alignment level of -18 dBFS (EBU R68) or -20 dBFS (SMPTE RP155), set the number of repetitions, and download. Everything else follows the specifications and is not configurable - the point is to generate a correct, standard file, not to build a general-purpose tone generator.

Below the controls, a sequence diagram shows one cycle of the selected tone, channel by channel: when each one is on, when it is interrupted, and - for BLITS - where the ident, stereo and phase-check sections begin. Bar height follows level, so the BLITS phase-check section, which sits 6 dB below alignment, is drawn at half height. Hovering over any block shows its channel, frequency, level and timing. It is a quick way to explain what you are listening to, or to check what you should be seeing on the meters.

## Update - December 2026

The first version used a Python backend (FastAPI, NumPy and libsndfile) running in Docker behind nginx, exposed through a Cloudflare Tunnel. That was a lot of infrastructure for a job that is really just maths, so I rebuilt it to run entirely in the browser:

- **No server.** The tones are generated and encoded as WAV files in JavaScript on your own machine. The site is now a handful of static files on GitHub Pages - no backend, no build step, no containers to keep running.
- **Same output.** Before removing the Python version, I checked the new JavaScript output against it - the audio data is byte-for-byte identical.
- **Correct headers.** Along the way I found that the original files were actually being written with a plain PCM header, not WAVE_FORMAT_EXTENSIBLE as I had claimed. The new version writes a proper extensible header with a channel mask, so BLITS files are recognised as 5.1 (L R C LFE Ls Rs) and GLITS as stereo, rather than as six or two anonymous channels.
- **Alignment level choice.** -18 dBFS (EBU R68) remains the default, with -20 dBFS (SMPTE RP155) for facilities and regions that line up there. The BLITS phase-check section always stays 6 dB below the chosen level, and the level is included in the filename.
- **Sequence diagram**, as described above.
- **No third-party requests.** The font is self-hosted and there is no tracking, so nothing leaves your browser.

The source is on [GitHub](https://github.com/prattledev/glits-and-blits-gen) and the project is MIT licensed.
