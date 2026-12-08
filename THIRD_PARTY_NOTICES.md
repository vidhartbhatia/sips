# Third-party notices

The root [`LICENSE`](LICENSE) (MIT, The Sips authors) covers Sips' own source code, including
the agent skills in `.agents/skills/` (`cross-model-review`, `publish-post`, `sips-design-loop`,
`sips-onboarding`).

## Fonts

The share-image routes (`lib/og.tsx`) draw text with static font files in
[`assets/fonts/`](assets/fonts/), downloaded from Google Fonts. Each is licensed under the
[SIL Open Font License 1.1](https://openfontlicense.org) by its authors: Caveat (The Caveat
Project Authors), Instrument Serif (The Instrument Serif Project Authors), IBM Plex Mono (IBM
Corp.) and Plus Jakarta Sans (The Plus Jakarta Sans Project Authors). The site itself loads the
same families through `next/font/google`. The license text and each family's copyright notice
ship with the files in [`assets/fonts/OFL.txt`](assets/fonts/OFL.txt).
