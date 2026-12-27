<!-- SPDX-License-Identifier: AGPL-3.0-only -->
<!-- Copyright (C) 2026 RS-Key contributors -->

# RS-Key on GitHub

[RS-Key](https://rskey.dev/) is open-source Rust firmware for USB security keys.
The [organization profile](profile/README.md) introduces the firmware and links
to the boards, developer tools and source repositories.

## Update the profile

Edit `profile/README.md`. Keep the published images in [profile/assets](profile/assets/)
so the profile works on its own. Each picture has a light image and a dark variant.

- **Cover.** Check out [landing](https://github.com/RS-Key/landing) as
  `../rskey-landing`. Open [the banner](design/banner.html) in Chrome. It uses
  the brand book tokens, fonts and board renders from that checkout.
  Capture the `header` at 1080 × 324 CSS pixels and 2× scale in both color schemes.
- **Playground.** Use a fresh browser session and a test name. In the
  [Playground](https://demo.rskey.dev/), open the virtual board, register
  a passkey and authenticate. Close the board after **Signature verified**
  appears and capture the result in each theme.
- **Emulator.** The two Focus screenshots come from
  `public/assets/emulator-button-{light,dark}.webp` in the landing repository.
  Check that the request and available actions still match the text.

Export each pair as WebP. Check the image descriptions, links and layout in
both themes at phone and desktop widths before publishing.

## Pre-commit checks

Install [Betterleaks 2.0.3](https://github.com/betterleaks/betterleaks/releases/tag/v2.0.3)
on your PATH and enable the [hook](.githooks/pre-commit) once per clone.

```sh
git config --local core.hooksPath .githooks
git hook run pre-commit
```

The hook scans the staged snapshot for secrets, redacts findings and
checks the diff for whitespace errors. Unstaged edits stay out of the checks.

Python 3 checks the image sources in `profile/README.md` against the
staged files in `profile/assets/`, including filename case. No network
access is needed.
