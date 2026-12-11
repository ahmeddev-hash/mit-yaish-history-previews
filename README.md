# MIT YAISH — History Visual Review Gallery

Independent visual review gallery for the MIT YAISH history final closure.
**245 images, no exceptions**: 109 current-design previews (`current/`) and
136 new previews (`new/`), at full original resolution. No image or design
was changed to build this gallery.

- **Gallery:** https://ahmeddev-hash.github.io/mit-yaish-history-previews/
- **Manifest:** [manifest.json](manifest.json) — one entry per image: file,
  set (`current` | `new`), article slug, Arabic article title, theme, size,
  position, and direct raw URL.
- **Before / After:** [before-after.html](before-after.html) — side-by-side
  comparisons for the 5 fixed visual notes.

## What this reflects

MIT YAISH commit **808363f** on branch **arch/unification-release-prep**
(625 commits). Source app repo: `ahmeddev-hash/mit-yaish`. The 5 notes:

1. Scholars article title no longer repeated inside the text (display-time
   only; stored blocks untouched).
2. Zoom badge anchored inside the displayed photo.
3. Back arrow appears — harness-only fix, no product change.
4. Heritage portrait frame exactly as approved — code untouched, before and
   after pixel-identical in the frame region.
5. «صورة توضيحية» (illustrative image) chip on category-illustration
   thumbnails.

## Pinned image links

All direct image links in `manifest.json`, `index.html` and
`before-after.html` are pinned to gallery-repo commit
**`165945edb92e99e5ad0e761e37dcf9298f4c17dd`** (the commit that holds all
245 previews + all 31 before images), not to the mutable `main` branch.
The gallery page itself is served from `main` via GitHub Pages. Each
manifest entry also carries the image's SHA-256, so a reviewer can verify
the downloaded file is byte-identical to the reviewed one.

## Note on “before” images

31 of the 34 before/after pairs now have a before image. The 7 that were
missing were extracted on 2026-12-11 (owner-approved) from the v2 preview
ZIPs and verified byte-identical to their ZIP entries (size + CRC32 +
byte compare) — 4 scholars mids for Note 1, 2 scholars1 mids for Note 4,
1 browse-roles top for Note 5. Only 3 pairs never had a before image and
are honestly marked as such: scholars2 full (new in F-1) and
browse-figures light + dark (new in F-1). Nothing was substituted: no
different image was ever presented as a “before”.
