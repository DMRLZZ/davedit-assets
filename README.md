# Davedit Assets

Public, commercial-safe font and asset packs for **Davedit**.

Davedit reads `manifest.json` from this repository (`main`) and downloads individual pack archives verified locally via **BLAKE3** checksums into `%APPDATA%\Davedit\packs\fonts\`.

## Available Font Packs (`v1.0.0`)

| Pack | Families | Files | License |
| --- | --- | --- | --- |
| `viral-display` | Bebas Neue, Anton, Oswald, Syne, Archivo Black, Bricolage Grotesque, Rubik | 7 | SIL OFL 1.1 |
| `clean-sans` | Space Grotesk, Plus Jakarta Sans, Outfit, Manrope, Inter, DM Sans, Sora | 7 | SIL OFL 1.1 |
| `editorial-serif` | Instrument Serif, Fraunces, Lora, Cormorant Garamond, DM Serif Display, Newsreader | 6 | SIL OFL 1.1 |
| `mono-tech` | JetBrains Mono, IBM Plex Mono, Space Mono, Fira Code, Azeret Mono | 7 | SIL OFL 1.1 |
| `condensed-shorts` | Barlow Condensed, Antonio, Fjalla One, League Gothic, Teko, Big Shoulders Display | 7 | SIL OFL 1.1 |
| `script-hand` | Caveat, Pacifico, Dancing Script, Shadows Into Light | 4 | SIL OFL 1.1 |

## Verification

Checksums for release archives are published in `SHA256SUMS` on GitHub Releases and in `manifest.json` (`blake3`) for in-app verification.
