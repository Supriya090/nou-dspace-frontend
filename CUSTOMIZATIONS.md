# Customizations vs. upstream `dspace-9.2`

Every file changed on `local-customizations` relative to the unmodified `dspace-9.2` tag, and why.
Anyone upgrading to a newer DSpace release will need to re-apply each of these by hand against the
new version — this is not a patch file you can blindly `git apply`, since upstream will have moved
on in the same files.

Regenerate this list yourself at any time with:
```bash
git diff --name-status dspace-9.2..local-customizations -- . ':!src/assets/pdfjs'
```
(`src/assets/pdfjs` is excluded above and covered separately below, since it's ~400 vendored files
rather than a hand-edit.)

## Config / build

| File | Why it changed |
|---|---|
| `.gitignore` | Added an exception (`!/src/assets/pdfjs/web/*.css`) so the vendored pdf.js viewer's stylesheet is actually tracked — the pre-existing blanket `*.css` rule was silently excluding it. |
| `angular.json` | Added an asset-copy rule so everything under `src/assets/pdfjs` gets copied into the build output at `/assets/pdfjs`, so the vendored viewer is actually served. |
| `config/config.yml` | Set `ui.host`/`rest.host` for this deployment. **As of this writing, `rest.host` still points at a dead Cloudflare Tunnel hostname — see the backend repo's `HANDOVER.md` for the required fix before deploying.** |

## Branding

| File | Why it changed |
|---|---|
| `src/assets/images/nou-logo.png` | New NOU logo asset. |
| `src/app/header/header.component.html` | Swapped the DSpace logo for the NOU logo. |
| `src/themes/dspace/app/header/header.component.html` | Same logo swap, in the active theme's header override. |
| `src/app/login-page/login-page.component.html` | Same logo swap, on the login page. |
| `src/app/logout-page/logout-page.component.html` | Same logo swap, on the logout page. |
| `src/themes/dspace/styles/_theme_sass_variable_overrides.scss` | Replaced the default DSpace color palette (grays/greens) with NOU's brand colors (cyan-blue primary, red secondary/accent), derived from the logo. |

## Homepage and label text

| File | Why it changed |
|---|---|
| `src/app/home-page/home-news/home-news.component.html` | Replaced the generic "DSpace 9" marketing copy and demo-account credentials list with NOU-specific description text. |
| `src/themes/dspace/app/home-page/home-news/home-news.component.html` | Same homepage text replacement, in the active theme's override of the same component. |
| `src/assets/i18n/en.json5` | Relabeled several generic DSpace strings ("All of DSpace", "Communities in DSpace", "Subcommunities and Collections", etc.) to NOU-specific wording ("Browse Theses", "Browse Repository", "Browse Faculties"), and changed the repository title strings to "Nepal Open University Thesis Repository". |

## View-only PDF viewer wiring

| File | Why it changed |
|---|---|
| `src/app/item-page/full/field-components/file-section/full-file-section.component.ts` | Added `getViewerUrl()`, which builds a link to the vendored pdf.js viewer (`/assets/pdfjs/web/viewer.html?file=<bitstream content URL>`) instead of a direct download link. |
| `src/app/item-page/full/field-components/file-section/full-file-section.component.html` | Replaced the `ds-file-download-link` download button with a "View" link (opens in a new tab) pointing at `getViewerUrl()`. Widened the metadata column to fill the space the download button used to occupy. |
| `src/app/item-page/simple/field-components/file-section/file-section.component.ts` | Same `getViewerUrl()` method, for the simple item view. |
| `src/app/item-page/simple/field-components/file-section/file-section.component.html` | Same download-link-to-view-link swap as the full item view, plus reworked the file list to render from the paginated bitstreams stream directly (with its own view-more/collapse controls) instead of the stock inline list. |

**Reminder (see backend `HANDOVER.md` for full detail):** the "View" link only stops casual users
clicking a download button. It does not block the bitstream's underlying content URL, which is
still directly fetchable by anyone who has it.

## Vendored pdf.js viewer (`src/assets/pdfjs/`)

The entire `src/assets/pdfjs/` directory (~400 files) is a vendored copy of Mozilla's pdf.js viewer,
version 6.0.227, used to render bitstreams in-browser instead of linking to a raw download. Most of
it is unmodified upstream pdf.js. Three specific hand-edits were made inside `web/viewer.mjs`, and
are supported by `web/viewer.css`:

* Printing is disabled.
* Copying the PDF's text is disabled.
* Downloading from within the viewer is disabled.

Together these make bitstreams open in a view-only mode. **These are hand-edits, not a
configuration flag** — see the backend repo's `HANDOVER.md` warning about this before anyone
updates or re-downloads pdf.js into this folder. If pdf.js is upgraded, whoever does it must find
and re-apply these three behaviors in the new `viewer.mjs`, and verify the result — a fresh copy of
pdf.js will silently restore full print/copy/download with no error.
