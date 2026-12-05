# Sprint 6 Report | Handheld Words

**November 1–December 4, 2026 · CptS 423 · The Historians**

**Team:** Jefferson Kline, Luis Garcia Rangel and Nicholas Vendeland

**Sponsor:** Dr. Hallie G. Meredith, Washington State University · **Mentor:** Dr. Parteek Kumar

Dr. Meredith studies writing on portable objects. To compare two inscriptions, she needs to see what each object actually says, where a museum found it, and which letters a later editor supplied. Sprint 5 gave her a private catalog for storing and reviewing records. In Sprint 6 we connected that catalog to seven external sources, added geographic comparison and inscription export, and verified that a researcher could reopen four newly imported drafts on the deployed system. [Hosted catalog](https://artifact-webapp-demo.vercel.app) · [Final project report](Handheld_Words_Final_Report.pdf) · [Sprint 5 baseline](../Sprint_5/sprint_5_report.md)

## YouTube link of Sprint 6 video

The [Sprint 6 presentation](Sprint_6_Presentation.pptx) includes speaker notes and suggested workflow clips. The team will add the unlisted demo link when the recording is ready.

## What's New (User Facing)

| Research task | What a researcher can now do | Example from the sprint |
| --- | --- | --- |
| Find an object across institutions | Search museum collections, save a discovery privately, choose Keep or Dismiss, and undo the last decision. Preview selected objects before adding drafts. The seven sources include I.Sicily, which supports lookup by inscription ID. | In the November 4 hosted check, the French search *bague* found two rings with the optional museum vocabulary enabled. The pilot covers rings and pendants in four languages. [Release issue and PRs](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57) |
| Study objects by place and time | Switch the map between **Findspot** and **Production / stated origin**. The list follows the selected region and period. Ambiguous locations remain visible as unmapped. | The same 16-object trial placed six by findspot and four by production or stated origin. An Italy query for 1400–1500 returned two Pisanello drawings dated 1438. [Study results](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md) |
| Check and exchange an inscription | Read the original lettering beside the published edition, inspect the source, and download the saved reading as EpiDoc XML. The date/region panel also offers comparable Heidelberg inscriptions for inspection. | For the Cabra altar, HD000047, the export retained the stored diplomatic reading, rights URI and edition link. Full editorial markup round trips remain open. [Final report, pp. 19–21, 27](Handheld_Words_Final_Report.pdf) |
| Correct a catalog entry | The December 1 application revision lets a contributor propose a change to another owner's approved materials field and cite the source. Acceptance credits the contributor and returns the record to editorial review. | The owner's decision and the contributor's status are visible in **My Records**. This feature is verified in the release source. [Implementation and workflow test](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/aff249b) |

![Catalog entry for Met object 65762 showing pending catalog approval, a scholarly draft, the museum source link and Compare with current source](evidence/review-and-source-history.png)

*Figure 1. On the November 30 release, the Met textile fragment shows the distinction that matters for research. A contributor can trace the source and check its current description while the catalog entry awaits approval and its interpretation remains a draft.*

## Work Summary (Developer Facing)

We kept the provider and object ID with every imported draft so we could follow the same object from discovery through storage, source comparison and export. The main integration problem was deciding what a source field meant. A museum's place of origin and an inscription's findspot answer different questions, and an expanded edition can contain letters absent from the object. We kept those fields separate, tested the map against the same cached records before and after the change, and compared exported readings with saved text. Before promoting the November 30 release, we also checked existing catalog summaries for changes and reopened each new draft after a fresh sign-in. [Design and test results, pp. 10–18, 27–28](Handheld_Words_Final_Report.pdf)

### Sprint objectives and verification

| Objective | Observed result | Scope of the evidence |
| --- | --- | --- |
| Bring records from different sources into one study collection | On November 18, eight Chicago objects and six Heidelberg inscriptions entered one collection. A second preview recognized their source IDs. | Isolated study catalog. Six Heidelberg drafts carried both the original reading and a published edition. |
| Improve map coverage while preserving uncertain places | On November 25, the same 161 cached source records yielded 39 mapped records before the change and 113 after it. All 74 new placements were checked against their source country. | Seven-source sample. A record counted once if either location role could be placed. Results do not estimate coverage across entire museums. |
| Help researchers investigate a regional prediction | Adding Heidelberg parallels moved the neural model's correct first choices from 612 to 682 of 1,023 on one test set and from 548 down to 527 of 937 on another. Researchers can inspect the parallels alongside the primary estimate. | Paired comparisons used the same inscriptions within each test set. The results measure regional ranking on predominantly Latin Heidelberg data. [Evaluation and limitations](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/ml-heidelberg-parallels.md) |
| Deploy the catalog without losing existing work | On November 30, the importing account went from 14 visible records to 18. The four new IDs each appeared once after a fresh sign-in. Hash comparisons matched all 14 prior record summaries before import, after import and after deployment. | Hosted Vercel catalog and API. The additions were drafts from the Met, Chicago and Heidelberg. The summary comparison covers the fields returned for that account. |
| Exercise the complete research workflow | November 30 release checks passed eight targeted browser workflows and three opt-in database suites on disposable data. Eleven routes fit a 390-pixel phone viewport. | Tests covered import, duplicate handling, editing, editorial review, private photos, collections and export. Researcher task completion and satisfaction still need direct observation. |
| Reproduce the release and verify access at submission time | On December 4, a fresh checkout of `aff249b` installed both locked dependency sets. Both production builds, frontend lint, 65 frontend tests and 166 backend tests passed. Three database-dependent tests skipped. The hosted search URL returned HTTP 200 and its API returned 401 for an anonymous records request. | Node 24.22.1, npm 11.19.1. The clean checkout used no copied credentials. The December 4 checks did not repeat the November authenticated workflows or provision a database. |

The November trials and release checks are recorded in the [final project report, Tables 22 and 27–29](Handheld_Words_Final_Report.pdf). The README gives the [steps to reproduce the clean build](../../README.md#installation).

### Client feedback, training and handoff

Dr. Meredith asked for museum terminology in the source language and a way to accept, reject and undo a research decision. The November 4 release added museum-sourced terms for rings and pendants in English, French, German and Italian, plus a private decision list with one-step undo. Broader specialist vocabulary still needs her review. A separate November 18 walkthrough exposed a confusing duplicate-import preview. After revision, the same ring preview fell from 126 visible words to 29 and offered **View existing record**. That measurement describes the interface change. We still need a researcher to try the revised task independently. [Client requests](../Sprint_5/Sprint_5_Report_Addendum.md) · [November 4 delivery](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57) · [Walkthrough findings and revisions](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md)

| Handoff item | Evidence available as of December 4 |
| --- | --- |
| System and documentation | [Live catalog](https://artifact-webapp-demo.vercel.app), [researcher user manual](User_Manual.md), [illustrated final report](Handheld_Words_Final_Report.pdf), [application setup](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/README.md) and [hosting guide](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/hosted-demo.md). |
| User training and formal delivery | A November 3 update shared the application and walkthrough. The November 30 final report records a November 18 team demonstration and schedules the client demo for December 3. Attendance, training outcomes, receipt of the final materials and formal acceptance are unconfirmed in those records. |
| Minutes of client meetings | The rubric requests minutes from two client meetings during this sprint. The available record establishes the November 18 demonstration and the planned December 3 date. Dated minutes identifying attendees, decisions and follow-up actions are still needed. [Final report, pp. 22, 26, 28](Handheld_Words_Final_Report.pdf) |

### Kanban and individual contributions

The [team board](https://github.com/users/6arcia-Lui5/projects/9/views/6) requires project access. The linked issues below give reviewers the public record of completion, remaining criteria and assignees as of December 4. Issue #57 bundles four merged PRs. Issues #51–55 remain open in the [Sprint 6 milestone](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/milestone/2). Story-point totals were unavailable.

| Team member | Contribution and timing |
| --- | --- |
| Jefferson Kline | Integrated discovery, private decisions and multilingual terms, then shipped the catalog map, source review and cited materials corrections. Verified the November hosted release. [Discovery integration PR](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/16) · [November 30 release](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/b30ec75) |
| Luis Garcia Rangel | Prototyped modification requests and notifications on November 1 and fixed their endpoint handling on November 2. The December materials workflow adapts his proposal to the catalog's existing review process. [November 1 prototype](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/1b433b9052) · [November 2 fix](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/4173439b73) |
| Nicholas Vendeland | Developed the date/region models and evaluation used in the November Heidelberg comparison. His model and catalog-fix PRs merged November 1, following implementation in Sprint 5. He shares the open evaluation and local-companion assignments. [Model PR](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/10) · [Catalog fixes](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/8) · [Evaluation issue](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/52) |

## Unfinished Work

The first handoff task is to observe Dr. Meredith using her approved account to find HD000047, distinguish its visible letters from the expanded edition, export the reading and build a mixed-source collection. Record where she needs help, her feedback and any change she accepts. The receiving operator also needs to restore the database and private images together and reopen a known record. Appendix B gives both exercises. [Acceptance and recovery procedures, p. 25](Handheld_Words_Final_Report.pdf)

## Completed Issues/User Stories

[Documentation issue #57](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57) closed November 4 after the hosted check. Its four implementation stories have merged PRs.

- [PR #13 – museum keyword discovery and import preview](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/13)
- [PR #14 – persistent, private Keep, Dismiss and Undo](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/14)
- [PR #15 – optional multilingual museum terms](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/15)
- [PR #16 – discovery-to-list workflow and simplified research screens](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/16)

The later [source, map and EpiDoc release](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/5bd48b8), [catalog redesign](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/b0f2974) and [materials workflow](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/aff249b) are traceable to application commits.

## Incomplete Issues/User Stories

| Open issue | Assigned team members | Progress and remaining acceptance criterion |
| --- | --- | --- |
| [#51 – Client tasks and access policy](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/51) | Luis, Nicholas, Jefferson | Approved-account access works in release checks. Record the client's task results and agreed account policy. |
| [#52 – Client-domain model evaluation](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/52) | Nicholas, Jefferson | Two Heidelberg test ranges were evaluated. An agreed metric and expert-labelled sample from the client's material are still missing. |
| [#53 – Manual-entry duplicates](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/53) | Luis, Jefferson | Repeated source IDs are detected. A manually entered equivalent can lack that ID and needs a reviewed matching rule. |
| [#54 – Hosted recovery and handoff](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/54) | Jefferson | Hosted drafts survived re-login. Client-owned recovery, service ownership, operating limits and reconciliation of legacy rows against the original workbook remain open. |
| [#55 – Researcher local companion](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/55) | Nicholas, Jefferson | Local model services run in development. A packaged launcher and timing on the target laptop remain unverified. |

## Code Files for Review

| File at the December 1 application revision | What to inspect |
| --- | --- |
| [backend/src/research/sources.ts](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/backend/src/research/sources.ts) | How providers supply identifiers, source metadata and place information to an import preview. |
| [frontend/lib/epidoc.js](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/frontend/lib/epidoc.js) | How the exporter preserves line breaks, escapes text and credits the source. |
| [ml/edh_parallels.py](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/ml/edh_parallels.py) | How comparable inscriptions are selected and identical readings excluded. |
| [backend/src/research/materialCorrections.ts](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/backend/src/research/materialCorrections.ts) | Who can propose or decide a correction, how stale suggestions are handled and how the accepted contributor receives credit. |

## Retrospective Summary

**What went well.** Reusing the same records made improvements measurable. We could identify exactly which 74 map placements changed and verify each against a source. Reopening imports by source ID caught a different class of error than checking the on-screen success message. Both checks are repeatable on the next release.

**What we would improve.** Researcher observation should accompany interface measurements. A shorter duplicate message is promising, but the meaningful test is whether a new user can predict that confirming a duplicate creates zero records. We also need dated client decisions and training outcomes stored alongside each release.

**Responsible use of generative AI.** Codex helped trace feature claims to merged PRs, run the December 4 checks and draft this report and manual. The test output let us report the three database skips explicitly. For photo transcription, a vision model can insert plausible letters into damaged Greek. The interface keeps its draft beside the photograph so a researcher can inspect each character, correct the reading or discard it. Applying a suggestion and saving the artifact are explicit actions. The team is accountable for the submitted code and report, and researchers decide which readings enter the catalog. [Photo-reading experiments](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/photo-transcription-evaluation.md)

**After Sprint 6.** The client session and an operator-led restore come first. Use their results to prioritize the remaining issues, then extend the vocabulary and evaluate difficult Greek examples with a researcher. We thank Dr. Meredith for the research questions and source materials, and Dr. Kumar for guiding the project.
