<!-- SPDX-License-Identifier: AGPL-3.0-only -->
<!-- Copyright (C) 2026 RS-Key contributors -->

<p align="center">
  <a href="https://rskey.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RS-Key/.github/main/profile/assets/cover-dark.webp">
      <img src="https://raw.githubusercontent.com/RS-Key/.github/main/profile/assets/cover-light.webp" width="100%" alt="RS-Key. Open-source firmware for USB security keys. A Waveshare RP2350-One and a touchscreen key showing a GitHub sign-in.">
    </picture>
  </a>
</p>

**[RS-Key](https://github.com/RS-Key/RS-Key)** turns an RP2350 or RP2354 board into a USB security key.
The firmware is written in Rust and supports passkeys, SSH, Git signing, one-time codes, OpenPGP and PIV.

Press **BOOT** on a [Waveshare RP2350-One](https://docs.rskey.dev/hardware.html) to approve a sign-in.
On the [touchscreen model](https://docs.rskey.dev/guides/display.html), you can review the site and account, enter your PIN and confirm on the key itself.

**[Try the demo](https://demo.rskey.dev/)** · [Flash firmware](https://flash.rskey.dev/) · [Quick start](https://docs.rskey.dev/quickstart.html) · [Blog](https://blog.rskey.dev/)

> **Use a test account first.** RS-Key is experimental and has had no independent security audit.
> Neither chip has a dedicated secure element. Read the [threat model](https://docs.rskey.dev/threat-model.html) and [limitations](https://docs.rskey.dev/limitations.html) before storing real credentials.

## Test without hardware

**[WebAuthn Playground](https://demo.rskey.dev/)** runs the firmware in your browser.
Click the virtual board, create a test passkey and sign in. Open **Inspector** to see what the key signed and which checks passed.

**[RS-Key Emulator](https://rskey.dev/#emulator)** (desktop preview) gives your app a virtual USB key on Linux, macOS or Windows.
Use the [Python](https://github.com/RS-Key/python-rs-key-sdk) or [TypeScript](https://github.com/RS-Key/typescript-rs-key-sdk) SDK to deny a sign-in and approve the next attempt.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RS-Key/.github/main/profile/assets/playground-dark.webp">
    <img src="https://raw.githubusercontent.com/RS-Key/.github/main/profile/assets/playground-light.webp" width="410" alt="WebAuthn Playground showing Signature verified after Alice signs in with the virtual key.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RS-Key/.github/main/profile/assets/emulator-dark.webp">
    <img src="https://raw.githubusercontent.com/RS-Key/.github/main/profile/assets/emulator-light.webp" width="410" alt="RS-Key Emulator development build in Focus view. The virtual RP2350-One is waiting for a button press, with Press BOOT and Deny available.">
  </picture>
</p>

## Source code

- **Firmware** · [RS-Key](https://github.com/RS-Key/RS-Key) · [Releases](https://github.com/RS-Key/RS-Key/releases/latest)
- **Tools** · [CLI](https://github.com/RS-Key/rsk-cli) · [Terminal dashboard](https://github.com/RS-Key/rsk-tui) · [RP2350 emulation core](https://github.com/RS-Key/picoem)
- **Web** · [Playground](https://github.com/RS-Key/demo) · [Flasher](https://github.com/RS-Key/flasher) · [Website and 3D models](https://github.com/RS-Key/landing)

[Documentation](https://docs.rskey.dev/) · [Contributing](https://github.com/RS-Key/RS-Key/blob/main/CONTRIBUTING.md) · [Trust Center](https://rskey.dev/trust/) · [Report a vulnerability privately](https://github.com/RS-Key/RS-Key/security/advisories/new)
