# Gallery image verification log

- Date (UTC): 2026-12-11 07:18:36 – 07:19:59
- Repository: `ahmeddev-hash/mit-yaish-history-previews`
- Pinned image commit: `165945edb92e99e5ad0e761e37dcf9298f4c17dd`
- Manifest fetched from: `main` tip `b4056814624d07d7d5c8789a68ef44b6a62b1d51`
  (https://raw.githubusercontent.com/ahmeddev-hash/mit-yaish-history-previews/main/manifest.json)
- Manifest SHA-256: `a0d77e8b0b3593c8f247422425eee3035ab48025c5052a4cce3158b4f42e21ee` (134,479 bytes; byte-identical to manifest at the main-tip commit: yes)
- Note: the manifest hash covers the manifest as of the main-tip commit above; if the manifest changes later, its hash changes.

## Result

- Checked: **276** images (109 current + 136 new + 31 before)
- Passed (HTTP 200 + SHA-256 match): **276**
- Failed: **0**
- Total downloaded: 204,278,035 bytes
- Files needing a retry: 0

## Method

Every entry in the live manifest (245 previews + 31 before images) was downloaded unauthenticated (no cookies, no sign-in) from its pinned raw URL, and the SHA-256 of the downloaded bytes was compared to the `sha256` recorded in the manifest. Max 8 concurrent downloads, up to 3 attempts per file (transient transport failures are retried before being counted as failures). Per-file detail is in `verification-log.csv`.

## Failures

None. Every image returned HTTP 200 and matched its manifest SHA-256.

## Release-candidate re-shots addendum (2026-12-11)

10 images (1 replaced + 9 added) downloaded unauthenticated from pinned commit `ae906daaf663a09b71928b0177a567583721f779` and SHA-256-verified against the manifest: **10/10 PASS**. Total verified images now 254 previews + 31 befores.
