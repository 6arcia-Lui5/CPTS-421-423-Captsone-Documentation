# Sprint 5 Report (October 1 to October 31, 2026)

Handheld Words artifact catalog | Jefferson Kline, Luis Garcia Rangel, Nicholas Vendeland

**GitHub repository:** [CPTS-421-423-Captsone-Documentation](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation)

**Application source:** [Artifact-Webapp-MVP](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP)

Sprint 5 developed the protected catalog into a research workflow for importing, finding, editing, organizing, and reviewing artifact records. Date/region suggestions and editable photo readings support researcher review. Scholarly accuracy and client acceptance remain open work.

**Reporting dates:** Development through October 31 is reported as Sprint 5. Final verification, pull-request merges, the README/video update, the search-form correction, and the hosted AI configuration dated November 1 are identified separately below.

## YouTube link of Sprint 5 Video (Make this video unlisted)

**November 4 delivery update:** The final recorded presentation with product demonstrations is available as [Sprint_5_Final_With_Demos.mp4](Sprint_5_Final_With_Demos.mp4), finalized November 3. It is 12:18.62 at 1920×1080 with H.264 video and AAC audio, within the assignment’s 15-minute maximum. **Unlisted Sprint 5 video:** [Watch the full presentation on YouTube](https://youtu.be/_YbQyquv4zk). Published and checked on November 4. Canvas submission is not claimed. The older [catalog how-to video](https://youtu.be/1ZpEK0dKiZY) remains supplementary workflow evidence.

## What's New (User Facing)

- **Search and discovery:** Researchers can search metadata, original inscriptions, and translations; combine museum, material, language, script, place, source, type, research-status, and date filters; page through results; and export selected or filtered records as CSV/JSON.
- **Research records:** Contributors can create incomplete drafts without inventing missing source facts, edit artifacts, and save multiple inscriptions with their original language, script, and optional translation.
- **Imports and collections:** CSV/Excel and selected Met/Cleveland museum records can be previewed before import. Researchers can organize readable artifacts into personal collections without deleting the underlying records.
- **Photographs and provenance:** Records support multiple photographs, captions, credits, licenses, primary-image selection, source information, and revision history. Private original-file storage and downloads are implemented; hosted R2 configuration was finalized after sprint close.
- **Editorial review:** Reviewers can approve submissions or request changes. Ownership and role checks limit access, and revision checks prevent stale edits from silently overwriting newer work. Editorial approval remains separate from scholarly certainty.
- **Assisted readings:** Photo-transcription drafts can be compared, corrected beside a photograph, and explicitly added to an inscription. Date/region checks suggest metadata for review without changing saved catalog values. Unreliable or conflicting readings still need a qualified researcher.

## Work Summary (Developer Facing)

The team integrated Luis's October search, spreadsheet-import, and routing work with Nicholas's date/region models and Jefferson's protected application, transactional inscription editing, research workflows, and transcription interfaces. The main integration challenge was keeping source text, ownership, and researcher decisions intact while adding external data and model services. Import previews preserve unknown values; inscription saves use transactions; moderation is enforced by the API; and conflicting edits return a recoverable error. Testing covers validation, API behavior, permissions, import/export handling, and browser workflows. Selected photo experiments also exposed false inserted letters and unreliable Greek readings, so model output remains an editable draft. The final verification on November 1 passed both application builds, frontend lint, 128 backend tests, and 48 frontend unit tests; the backend suite also skipped one PostgreSQL-dependent test. Historical browser testing recorded 25 passes and five photo-service skips. These checks establish functional behavior within their tested conditions, rather than client acceptance or general transcription accuracy.

### Objectives and results

| Sprint 5 objective | Result and remaining boundary |
| --- | --- |
| Complete and integrate application features | Search/import, artifact editing, collections, moderation, revisions, photographs, and ML review are implemented. Clerk profile controls are implemented. Similarity search and a packaged local companion remain separate work; final client account-policy acceptance is pending. |
| Conduct integration and system testing | Automated API/unit checks and historical authenticated browser workflows cover the main record lifecycle. Representative client usability, production load, and recovery validation remain outstanding. |
| Keep the system live | The hosted catalog is reachable. The latest hosted storage and AI configuration is a November 1 follow-up, not evidence of completion by October 31. |
| Evaluate ML toward the planned accuracy goal | The plan requested an accuracy report above 70% without defining the task or metric. The historical deep/averaged model records 57.43% region top-one and 81.11% top-three accuracy. These measures do not establish an agreed client accuracy target; its metric and evaluation population still need definition. |

### Team contributions

| Team member | Work supported by the commit history |
| --- | --- |
| Jefferson Kline | Integration, protected access, artifact/image fixes, transactional inscription editing, research catalog workflows, compared transcription, model-input validation, testing, and deployment/documentation follow-up. Representative commits: [25d38d1](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/commit/25d38d1), [0c423f0](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/commit/0c423f0), [8d88bd8](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/commit/8d88bd8). |
| Luis Garcia Rangel | Search and new record fields, spreadsheet import, and authentication/routing layout, committed October 5: [5494d48](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/commit/5494d48), [b385511](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/commit/b385511), [ab20d8f](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/commit/ab20d8f). |
| Nicholas Vendeland | Baseline/deep date-region models, corpus preparation and training, evaluation/flagging reports, and demonstration examples, committed October 7–8; [PR #10](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/pull/10). |

The [actual project board](https://github.com/users/6arcia-Lui5/projects/9/views/6) has been reconciled against the commit history and tests. The focused current-work view contains 16 items: 10 Done, one active delivery item, and five bounded follow-ups. Nine Done items represent October implementation; the hosted-service/documentation item is a November 1 follow-up. Issue creation and closure dates remain November 1; no historical story points are inferred.

![Reconciled project board](evidence/kanban-reconciled-2026-11-01.png)

*Figure 1. Actual Kanban after reconciliation on November 1. Search, private user management, training-data gathering, and the added implementation tasks are Done. The original project history remains available in its other views.*

### Testing and measurement

| Evidence | Result | Scope |
| --- | --- | --- |
| November 1 application verification | Backend build; frontend build and lint; 128 backend tests passed, one skipped; 48 frontend unit tests passed | Current local checkout `7577294`; not a fresh end-to-end browser run |
| November 1 fresh installation | Both locked dependency installations and production builds passed on Node 24.22.1/npm 11.19.1 | New clone without copied configuration/credentials; database provisioning and authenticated startup not tested |
| Historical browser workflow log | 25 passed; five photo-service checks skipped | Real Clerk/Neon sessions with a disposable schema; covers roles, record lifecycle, search, collections, imports, image privacy, and ML bridge |
| October 30 scale experiment | A 24-record first page is approximately 42 KB, versus approximately 17 MB for the historical unbounded 10,000-record result | Synthetic, single-client database query paths; different returned row counts and relation payloads; not production capacity or a comparable full-result timing claim |
| Historical date/region evaluation | Baseline: 50.84% region top-one and 68.4-year mean date error; deep/averaged: 57.43% and 61.5 years | Historical corpus report: 11,285 region-labelled and 8,948 date-eligible test records; not client artifacts or current hosted-model accuracy |
| Photo-reading experiments | False inserted letters and unverified conflicting Greek readings | Selected controls and museum examples; no representative client accuracy score |

The first concurrent November 1 backend test run hit a short transcription-stub timeout. A serial rerun passed without source changes. One successful rerun does not establish that timing sensitivity is resolved. [Dated execution evidence](Testing_Evidence.md) includes the checked results and their limits.

### Deployment and client feedback

The [hosted catalog](https://artifact-webapp-demo.vercel.app) uses Vercel for the frontend/API and Neon PostgreSQL. The November 1 [hosted setup](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/docs/hosted-demo.md) adds private Cloudflare R2 photographs, a Cloudflare Workers AI gateway, and a separately hosted date/region service. The hosted date/region service runs the baseline model. Hosted photo comparison uses two vision readers; no dedicated OCR engine is hosted. The local walkthrough's deep/averaged model and local OCR measurements must not be presented as hosted results. November 1 read-only checks returned HTTP 200 from the website and model health endpoint, while anonymous catalog API requests returned 401.

In [October 7 feedback on Sprint 4](https://wsu.instructure.com/courses/1894794/assignments/11532044), the instructor called for greater feature completion, ML demonstrations using real artifacts, better client access, and stronger coordination. Sprint 5 responds with the integrated catalog, trained models, and museum-photograph demonstrations. A reachable login page does not confirm that the client has successfully accessed the database.

The retained November 3 review of client correspondence records requests for term variants and multilingual museum discovery (September 4), revised artifact/inscription fields (September 30), naming and access clarification (October 12), and dataset/coin-classification questions (October 14). Luis supplied access information October 12. Jefferson answered the bot question October 18, and Hallie acknowledged it October 19. These exchanges document client priorities and replies, not acceptance of the deployed system.

Scheduling correspondence confirms a September 30 meeting arrangement for 8 am and no October 7 meeting. An October 14 arrival message and October 26 scheduling query are communication evidence, not meeting minutes. The November 3 update proposed a Wednesday cadence; its acceptance was not established in the review. Two genuine October MoMs and dated post-deployment client task results remain unverified.

### Responsible use of generative AI

Codex assisted implementation, test work, evidence review, and preparation of this report and recording materials. The application also uses model-generated transcription drafts. The team checks code through builds, tests, and workflow review, and retains explicit researcher correction and save steps for generated text. Selected readings added letters or disagreed on Greek text, demonstrating why fluent output is insufficient evidence. Historical test metrics, local measurements, and hosted behavior are reported separately. No measured productivity gain is claimed. The team remains responsible for the accepted code, research data, and submitted report.

## Unfinished Work

The main remaining work is client validation and dependable research use: recover and publish genuine October client MoMs if those meetings occurred, obtain actual deployment feedback, run a representative researcher-labelled evaluation, resolve provenance/findspot versus production-place targets, and assess laptop performance, concurrent hosted use, and backup recovery. Museum-import duplicates can still miss records entered manually. The plan's accuracy target needs an agreed metric and suitable evaluation; the local companion/Mac launcher remains unfinished. The board now links implementation checklists, milestones, contributors, and commit/PR evidence. Remaining work has separate follow-up issues. Original team story-point estimates were not available and have not been fabricated.

## Completed Issues/User Stories

The following implementation issues are closed with checked criteria, contributors, milestones, and commit/test evidence. Development occurred during October; reconciliation and closure were recorded on November 1. Client acceptance is tracked separately.

- [#37 — Private account, role, and profile implementation](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/37).
- [#38 — Artifact search and structured discovery](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/38).
- [#42 — Public training-data gathering and model evidence](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/42).
- [#44 — Artifact editing and transactional inscription saves](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/44).
- [#45 — Previewed spreadsheet and museum imports](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/45).
- [#46 — Collections, provenance, and revision history](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/46).
- [#47 — Private multi-photograph storage and original downloads](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/47).
- [#48 — Editorial moderation and concurrent-edit protection](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/48).
- [#49 — Date/region review and compared photo transcription](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/49).

[Issue #50 — Hosted services, README, and walkthrough](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/50) is also Done, explicitly dated as November 1 follow-up. [PR #10](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/pull/10), [PR #11](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/pull/11), and [PR #12](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/pull/12) merged on November 1; PR #12 targets `integration/mvp-ml`. Historical May closures are not counted as October work.

## Incomplete Issues/User Stories

These are distinct acceptance, defect, or delivery tasks; they do not undo completed implementation:

- [#51 — Client research-task acceptance and final account policy](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/51): tracked in Sprint 6 with explicit remaining criteria.
- [#52 — Agreed client-domain ML metric and representative evaluation](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/52): tracked in Sprint 6 with explicit remaining criteria.
- [#53 — Manual-entry versus museum-import duplicate detection](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/53): tracked in Sprint 6 with explicit remaining criteria.
- [#54 — Hosted recovery, operating limits, and service handoff](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/54): tracked in Sprint 6 with explicit remaining criteria.
- [#55 — Packaged researcher local companion](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/55): tracked in Sprint 6 with explicit remaining criteria.

[Issue #56 — Report, presentation, and full video delivery](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/56) tracks the current submission work. The final recorded MP4 is delivered. The unlisted YouTube video is published and linked above. Canvas preparation/submission remains outstanding.

## Code Files for Review

- [research/router.ts](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/backend/src/research/router.ts): search, import, collections, image, and revision API integration.
- [research/moderation.ts](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/backend/src/research/moderation.ts): editorial decisions and permissions.
- [research/imports.ts](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/backend/src/research/imports.ts): staged import handling and source preservation.
- [transcriptionRoutes.ts](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/backend/src/routes/transcriptionRoutes.ts): transcription requests and upstream error handling.
- [EditRecordPage.jsx](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/frontend/src/pages/EditRecordPage.jsx): researcher corrections and saving inscription data.
- [ml/predictor.py](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/ml/predictor.py): model inputs, date/region suggestions, and review flags.

## Retrospective Summary

**Here's what went well:**

- Preserving contributor history made the combined application and ML work traceable to all three team members.
- Validation and explicit review steps protected original text and unknown metadata while adding imports and model assistance.
- Tests exercised permission boundaries, complete saved workflows, and failure recovery; five photo-service checks were recorded separately as skipped.

**Here's what we'd like to improve:**

- Maintain the reconciled issue/checklist evidence as implementation progresses, rather than waiting until submission.
- Record client meetings, tasks, and deployment feedback when they occur.
- Evaluate model output on the client's material and deploy the intended configuration before the sprint deadline.

**Here are changes we plan to implement in the next sprint:**

- Conduct researcher-led acceptance sessions and record task completion, observed errors, and resulting priorities.
- Evaluate visible-letter transcription and date/region suggestions against suitable verified references, separated by language and period.
- Resolve duplicate detection, user-management acceptance, hosting reliability, backup recovery, and local companion delivery.

## November 1 Submission Updates

After the October 31 cutoff, the team merged PRs #10–12, corrected duplicate search forms, updated the README and how-to link, and finalized hosted AI/storage configuration. These improve the submitted system but are not backdated Sprint 5 completions. The [presentation](Sprint_5_Presentation.pptx), [integrated project report PDF](Project_Report_Sprint_5.pdf), and [final recorded demo](Sprint_5_Final_With_Demos.mp4) accompany this report. The final recorded MP4 was added in the November 4 delivery update; the unlisted YouTube link is now included above; dated client evidence remains outstanding. The board has been updated and independently read back.
