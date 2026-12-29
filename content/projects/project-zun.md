+++
title = "Project ZUN"
date = 2026-04-24
description = "A self-hosted AI image editor: FLUX models on one 16 GB GPU, a Rust server, and an Android app."
weight = 1
aliases = ["/projects/zun-flux-pipeline/"]

[extra]
status = "Stable"
active = true
stack = ["Python", "Rust", "Kotlin"]
repos = ["zun-android-app", "zun-rust-server"]
+++

**Project ZUN** edits photos from an instruction, on hardware you own. A
phone app sends the picture to a Rust server, which runs FLUX models on a
single consumer GPU (**RTX 4070 Ti Super, 16 GB**). A typical edit takes
**7 to 8 seconds** once the model is loaded.

It is designed for one user: no cloud, no accounts, no subscription.

## Status

Stable, and not under active feature development. The latest releases are
**v3.3.1** of the Android app and **v3.2.1** of the server.

## How it edits

| Track | What it does |
|---|---|
| **FLUX.3 klein** | Edits the whole image from a descriptive prompt. |
| **FLUX 2 klein** | Edits the whole image from a prompt, and supports custom LoRAs. |
| **FLUX.1 Fill** | Repaints a masked area and leaves the rest alone. Currently paused. |

## Repositories

### [zun-android-app](https://github.com/grand-omega/zun-android-app)

The Android client, published as **FluxEdit**.

- The gallery keeps working when the server is offline
- Biometric lock, with tokens encrypted by the Android Keystore
- Optional certificate pinning
- Batch generation and a before/after viewer

It needs **Android 16 or newer** and a 64-bit ARM phone, and is tested only on
the Galaxy Z Fold 7. Signed APKs are on the
[releases page](https://github.com/grand-omega/zun-android-app/releases).

**Stack:** Kotlin, Jetpack Compose.

### [zun-rust-server](https://github.com/grand-omega/zun-rust-server)

The API between the phone and ComfyUI: a job queue, storage for the results,
and bearer-token auth. It is meant to run on a home network or behind a reverse
proxy.

**Stack:** Rust, axum, SQLite.

The model workflows and LoRA training code live in a private repository.
