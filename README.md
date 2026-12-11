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

## Note on unavailable “before” images

10 of the before/after pairs have no before image in this gallery:

- Note 1 — scholars1/scholars2 mids (4): the before exists only inside the
  v2 ZIP (`MIT_YAISH_HISTORY_PREVIEWS_CURRENT_108_v2.zip`); the ZIP was not
  extracted for this staging. Scholars2 full (1): no before ever existed —
  the full is new in F-1.
- Note 4 — scholars1 mids, light + dark (2): before exists only inside the
  v2 ZIP; the frame-region pixel proof in `before-after.html` is the
  evidence (light band diff mean 0.264/max 6, dark 0.760/max 8, 0.000%
  pixels > 12).
- Note 5 — browse-roles light top (1): before exists only inside the v2 ZIP
  (`MIT_YAISH_HISTORY_PREVIEWS_NEW_134_v2.zip`). Browse-figures light +
  dark (2): no before ever existed — the shots are new in F-1.

These pairs are shown with the after image only and the reason stated on
the page. Nothing was substituted: no different image was ever presented
as a “before”.
