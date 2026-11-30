# 54L1M panda logo

Main logo: the filled prompt panda (`❯ 54L1M█`) in Oshen night colours.
Colours: background #1e2d42 · fur #f1faee · ink #060810 · name #abdadc · cursor #ffb703

## Files
| File | Use |
|---|---|
| `logo.svg` / `logo-rounded.svg` / `logo-transparent.svg` | Full logo with name. Use at 48px and up. |
| `mark.svg` / `mark-rounded.svg` / `mark-transparent.svg` | No-text mark (amber cursor). Use below 48px. |
| `avatar-1024.png`, `avatar-512.png` | Profile pictures (circle-crop safe). |
| `logo-transparent-1024.png` | Logo without background, for dark backgrounds. |
| `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png` | Copies of what's in the blog's `static/`. |
| `mark-rounded-512.png`, `mark-rounded-180.png` | PNG versions of the mark. |
| `outline-cream-*`, `outline-amber-*` | One-colour outline version (stickers, watermarks, footer badge). Not for favicons. |
| `concept-*.png`, `overview.png` | Design history and the final overview. |

Transparent files are for dark backgrounds: the cream fur disappears on light ones.

## Gitea
Copy these into `$GITEA_CUSTOM/public/assets/img/` with these names, then restart Gitea:

| Gitea name | Source file |
|---|---|
| `logo.svg` | `mark-rounded.svg` |
| `logo.png` | `mark-rounded-512.png` |
| `favicon.svg` | `mark-rounded.svg` |
| `favicon.png` | `mark-rounded-180.png` |
| `apple-touch-icon.png` | `apple-touch-icon.png` |

## Blog
Already in `static/`. Optional: set `params.assets.favicon: "/favicon.svg"` in `hugo.yml`.
