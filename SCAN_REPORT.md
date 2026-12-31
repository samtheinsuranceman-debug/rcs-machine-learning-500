# SCAN REPORT — rcs-machine-learning-500, batch-2026-12-31

Order (Drew, 11:21 PM ET Wed 2026-12-30, via SamChon): 500 machine-learning programs,
separate from the 2026-12-30 emotion/behavior batch (565) and the 13 eye-reading programs.

## Engine
- ClamAV 1.4.3 (upstream recommends 1.4.7 — NOT upgraded; commander's approval required)
- DB: main.cvd 63 + daily.cld 28226 (2026-12-31, freshclam-refreshed before the batch) + bytecode.cvd 339; ~3.63M signatures
- Validated with EICAR test file BEFORE the batch: Eicar-Test-Signature FOUND (engine live). Test file deleted after.

## Verdicts
- Programs uploaded (release assets, batch-2026-12-31): 503
- Scanned clean: 503 (ClamAV scanned BEFORE upload; every upload is a scan-clean tarball)
- Flagged / quarantined (NOT uploaded): 1
  - HenryNdubuaku/intelligent-systems-compendium — Win.Dropper.CarnavalHeist-10029449-0 (sha256 f4b6bd7d1abfc57d3ce8d9e0966512a3fce2e6b95d98fd298d883d5d56c79d9b); held in local quarantine
- Scan-before-upload verified by round-trip sha256 of 6 random assets: all OK
- Release asset count == manifest row count == 503; asset names == manifest names

## Batch details
- Downloaded: 6.64 GB total (6.64 GB uploaded as tarballs); per-tarball cap 110 MB; batches of 12 scanned as one clamscan pass; local copy deleted after each upload
- Domains: {"audio": 4, "general": 108, "rl": 15, "tabular": 9, "text": 201, "vision": 166}
- Licenses (SPDX): {"AGPL-3.0": 11, "Apache-2.0": 155, "BSD-2-Clause": 1, "BSD-3-Clause": 10, "BSL-1.0": 1, "CC-BY-SA-4.0": 3, "CC0-1.0": 3, "GPL-3.0": 21, "LGPL-2.1": 2, "LGPL-3.0": 3, "MIT": 184, "MPL-2.0": 1, "NOASSERTION": 69, "None": 36, "Unlicense": 3} — 'None' = no license file: research OK, resale NOT cleared

## Not reached
- Download failures (2): {"halfrost/Halfrost-Field": "tarball exceeds cap", "imgly/background-removal-js": "tarball exceeds cap"}
- Leftover in-flight downloads scanned after loop exit (not uploaded; target already met): {"arXivTimes__arXivTimes.tar.gz": "clean", "hwalsuklee__tensorflow-generative-model-collections.tar.gz": "clean", "nanaism__yomiyasu.tar.gz": "clean", "open-mmlab__mmpretrain.tar.gz": "clean"}
- All clean; local copies deleted.
- 127 resource-list repos ("awesome-*" etc.) found but excluded — paper lists don't count toward the 500.
- $0 spend. Nothing executed. No private RCS code, no client data.
