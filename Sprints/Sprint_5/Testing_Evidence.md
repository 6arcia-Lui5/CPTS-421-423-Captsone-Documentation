# Sprint 5 Testing Evidence

Verified November 1, 2026, at application revision `757729483678f02e7fad1886ab6202d80232116a`. Checks did not change application source or shared catalog data.

| Check | Result | Execution record |
| --- | --- | --- |
| Backend build | Passed | [Build log](evidence/verification/backend-build.log) |
| Backend serial tests | 128 passed, one PostgreSQL-dependent test skipped | [Test log](evidence/verification/backend-tests-serial.log) |
| Frontend unit tests | 48 passed | [Test log](evidence/verification/frontend-tests.log) |
| Frontend lint | Passed | [Lint log](evidence/verification/frontend-lint.log) |
| Frontend production build | Passed; bundle-size and ineffective dynamic-split warnings remain | [Build log](evidence/verification/frontend-build.log) |
| Hosted reachability and anonymous access | Website HTTP 200; anonymous API HTTP 401 | [HTTP results](evidence/verification/public-http.json) |
| Hosted model health and one synthetic inference | HTTP 200; active baseline | [Health](evidence/verification/ml-health.json), [inference](evidence/verification/ml-readonly-check.json) |
| Fresh checkout dependency installation and builds | Both locked installs and both builds passed on Node 24.22.1/npm11.19.1 | [Backend install](evidence/verification/install-backend-ci.log), [frontend install](evidence/verification/install-frontend-ci.log), [backend build](evidence/verification/install-backend-build.log), [frontend build](evidence/verification/install-frontend-build.log) |

The initial concurrent backend run had one short transcription-stub timeout. The [initial log](evidence/verification/backend-tests.log) is retained; the sequential rerun passed unchanged. This is timing sensitivity, not evidence that every execution passed.

Fresh setup used a new local no-hardlinks clone at the pinned revision, with no copied environment files, credentials, accounts, existing dependencies, or database contents. It establishes clean dependency installation and compilation. GitHub network access, fresh database/account provisioning, authenticated startup, and storage/model provisioning were not tested by that check. npm printed dependency-advisory summaries; dependencies were not changed or separately assessed for exploitability.

## Historical evidence

The existing authenticated browser log reports **25 passed and five photo-service checks skipped**, using a disposable database schema that was removed. It covers create/edit/save/reload, ownership denial, moderation/privacy, stale edits, inscription search/export, collections, import previews/duplicate skipping, and exact private-image bytes. It is a historical local run, not new hosted client testing. The matching [PR12 evidence](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/pull/12) also describes a separate 17-check PostgreSQL suite that was not rerun here.

The October 30 synthetic scale record compares the historical unbounded 10,000-row result (**17,025,283 JSON bytes**) with a **24-row page plus count, 42,026 bytes**. The returned row counts and relations differ. Three network-inclusive database query-path samples exclude authentication, HTTP, rendering, transaction setup/commit, and concurrency. This supports bounded page delivery, not production capacity or an equivalent full-result speed claim.

Historical `ml/reports/comparison.json` records 11,285 region-labelled and 8,948 date-eligible test examples. Baseline region top-one is 50.84%, with 68.4-year mean date error; deep/averaged region top-one is 57.43%, with 61.5-year mean date error. Those saved corpus results are not a new client evaluation. Hosted inference currently uses baseline only; the local walkthrough used the stronger configuration. Photo-reading controls and selected museum examples do not establish representative accuracy.

## Full-video workflow verification

The final 11:50 videos include ten newly recorded application segments. Independent saved-state checks verified the edited draft at revision 2, retained approval/change-request notes, a collection with two members, preservation of the original inscription, and an explicitly added corrected reading. Recording page errors were zero. Recording writes used a new disposable schema; after readback, that schema and its task services were removed, while the source five-record museum fixture remained unchanged. This verification is separate from the historical 25-pass browser suite and is not added to its test count.

Both final 1080p/30 fps videos fully decoded without errors. All 23 scene samples and the photo/report subviews were inspected. The captioned version uses a separate subtitle band so controls remain visible. [Video verification receipt](evidence/video-verification.json).

## Remaining validation

A later November 1 read-only browser check used an already approved session to open the hosted seven-record catalog and an artifact detail. It confirmed authenticated browsing and the displayed R2 configuration. It also exposed legacy source-field/image-link values that require reconciliation against the original workbook. This preexisting limitation was documented in the [October 13 README](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/25d38d1/README.md); current import validation rejects such invalid new image URLs but does not rewrite existing research rows. The source audit is tracked under #54. No shared record was changed by this check.

Client access and task acceptance, authenticated current hosted write/image workflows, representative transcription/date-region accuracy, production load/uptime, recovery, and formal accessibility assessment remain outstanding. A successful health/inference response establishes availability for the checked request, not research accuracy or sustained reliability.
