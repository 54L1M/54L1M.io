# 54L1M panda logo

Main logo: the filled prompt panda (`❯ 54L1M█`) in Oshen night colours.
Colours: background #1e2d42 · fur #f1faee · ink #060810 · name #abdadc · cursor #ffb703

## Files
| File | Use |
|---|---|
| `logo.svg` / `logo-rounded.svg` / `logo-transparent.svg` | Full logo with name. Use at 48px and up. |
| `mark.svg` / `mark-rounded.svg` / `mark-transparent.svg` | No-text mark (amber cursor). Use below 48px. |
| `avatar-1024.png`, `avatar-512.png` | Profile pictures (circle-crop safe). |
| `avatar-grey-1024.png`, `avatar-grey-512.png`, `logo-grey*.svg`, `mark-grey*.svg` | Same logo on the grey #282828 background used by the blog cover images. |
| `logo-transparent-1024.png` | Logo without background, for dark backgrounds. |
| `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png` | Copies of what's in the blog's `static/`. |
| `mark-rounded-512.png`, `mark-rounded-180.png` | PNG versions of the mark. |
| `outline-cream-*`, `outline-amber-*` | One-colour outline version (stickers, watermarks, footer badge). Not for favicons. |
| `gruvbox-logo*.svg`, `gruvbox-mark*.svg`, `gruvbox-avatar-1024.png`, `gruvbox-avatar-512.png`, `gruvbox-logo-transparent-1024.png`, `gruvbox-mark-rounded-512.png` | The same logo in the muted palette of the blog covers, matching the panda on the about page banner. Background #282828 · fur #a89984 · ears #504945 · visor and nose #282828 · name #458588 · prompt and cursor #d79921. |
| `gruvbox-share-image-1200x630.png` | The blog's link-preview image (`static/img/share-image.png`): the gruvbox logo centred on #282828. |
| `concept-*.png`, `overview.png` | Design history and the final overview. |

Transparent files are for dark backgrounds: the cream fur disappears on light ones.

## Gitea
Copy these into `$GITEA_CUSTOM/public/assets/img/` with these names, then restart Gitea:

| Gitea name | Source file |
|---|---|
| `logo.svg` | `gruvbox-mark-rounded.svg` |
| `logo.png` | `gruvbox-mark-rounded-512.png` |
| `favicon.svg` | `gruvbox-mark-rounded.svg` |
| `favicon.png` | `gruvbox-mark-rounded-180.png` |
| `logo-full.svg` | `logo-grey-rounded.svg` |
| `apple-touch-icon.png` | `apple-touch-icon.png` |

## Blog
Already in `static/`, in the gruvbox version since December 2026 (`favicon.svg` is `gruvbox-mark-rounded.svg`, `apple-touch-icon.png` is `gruvbox-logo.svg` at 180px). The original-colour favicons are in the Git history. Optional: set `params.assets.favicon: "/favicon.svg"` in `hugo.yml`.
