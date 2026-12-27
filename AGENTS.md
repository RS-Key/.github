<!-- SPDX-License-Identifier: AGPL-3.0-only -->
<!-- Copyright (C) 2026 RS-Key contributors -->

# Working on the RS-Key organization profile

GitHub displays [profile/README.md](profile/README.md) on the organization
page. The [root README](README.md) explains how to update it. Keep build
notes and contributor instructions out of the public profile.

## Working discipline

- **Define the observable result.** Find the source of the claim, link or
  visual before editing. Resolve any ambiguity about what is released and
  what the reader can actually use.
- **Keep the diff surgical.** Check the working tree. Preserve unrelated
  changes. Update the source and only the outputs affected by the change.
- **Prove the fix.** Reproduce the broken link, incorrect text or layout
  first. Repeat the same check after editing. Inspect the rendered page
  and follow the affected link. For a new automated check, show that it
  catches the original defect.
- **Report evidence.** Name the pages, viewports, themes and checks you ran.
  Flag unverified behavior. Keep the work local unless the maintainer
  explicitly asks for a commit, push or publication.

## Content and assets

- **KISS and YAGNI.** Give the reader a short path from the supported board
  to setup and source. Use Markdown and the existing picture markup. Add a
  section only when it answers a distinct question or offers a useful link.
- **DRY.** Link to the maintained installation guide, compatibility table or
  release page. Avoid copying version lists and command sequences into the
  profile. Check availability before linking a repository or a feature.
- Use released product names and describe what a screenshot demonstrates.
  Confirm the correct board, screen and button labels. Use synthetic data.
  Keep private drafts, machine paths, account details and device IDs out.
- Keep the reusable banner source in [design/banner.html](design/banner.html).
  Follow the [capture instructions](README.md#update-the-profile). Keep
  light and dark WebP variants together in [profile/assets/](profile/assets/).
  Retain the dark source, fallback image and descriptive alternative text.

## Check the profile

1. Inspect the GitHub Markdown layout at phone and desktop widths in both
   themes. Check image order, readable text and the fallback image.
2. Match each hosted asset path to a local file, including case. For a new
   asset, verify it is included in the proposed change. A local preview
   cannot confirm that a new public URL is already available.
3. Check every changed destination and its heading. Keep paths usable from
   the organization page. Never publish a change just to preview it.
