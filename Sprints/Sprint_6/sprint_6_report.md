# Sprint 6 Report | Handheld Words

**November 1–December 4, 2026 · CptS 423 · The Historians**

**Team:** Jefferson Kline, Luis Garcia Rangel and Nicholas Vendeland

**Sponsor:** Dr. Hallie G. Meredith, Washington State University · **Mentor:** Dr. Parteek Kumar

Dr. Meredith wanted a simpler catalog for studying writing on portable objects. Sprint 5 gave researchers a place to save and edit records. In Sprint 6 we made it easier to find museum objects, spot a duplicate before importing, and check an inscription against its source. We added a map and inscription export, then tested the live catalog with real objects. On December 3, a second contributor account opened eight Met objects and a Heidelberg inscription. [Hosted catalog](https://artifact-webapp-demo.vercel.app) · [Final project report](Handheld_Words_Final_Report.pdf) · [Sprint 5 baseline](../Sprint_5/sprint_5_report.md)

## YouTube link of Sprint 6 video

The [Sprint 6 presentation](Sprint_6_Presentation.pptx) includes short speaking cues. Sprint 6 video (unlisted): https://youtu.be/v-PiR-HPChc On December 3, we finished a separate 3-minute, 4-second captioned researcher walkthrough. It follows a museum find into the catalog, then shows how to check a source, use the map and export an inscription.

## What's New (User Facing)

| Research task | What a researcher can now do | Example from the sprint |
| --- | --- | --- |
| Find an object across institutions | Look up objects across seven sources. Save a find to a private list and preview it before importing. If you dismiss the wrong item, **Undo** brings it back. | Researchers can search for rings and pendants using terms in English, French, German or Italian. The November 4 hosted check found two rings using a French search term. [Release issue and PRs](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57) |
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
| Check what a second contributor could open | On December 3, a second contributor opened eight Met objects in the hosted [seals, scarabs and signet rings collection](https://artifact-webapp-demo.vercel.app/collections/517f18d7-50b9-4601-b2a2-90a2f1e73a2b) and the [Esporões inscription](https://artifact-webapp-demo.vercel.app/record/ae94fab4-df66-45a1-9912-2f8d34b3e0a2). | All nine records had catalog approval. The check matched the eight museum IDs and accession numbers and confirmed the inscription could be opened for export. |
| Reproduce the release and verify access at submission time | On December 4, a fresh checkout of `aff249b` installed both locked dependency sets. Both production builds, frontend lint, 65 frontend tests and 166 backend tests passed. Three database-dependent tests skipped. The hosted search URL returned HTTP 200 and its API returned 401 for an anonymous records request. | Node 24.22.1, npm 11.19.1. The clean checkout used no copied credentials. The December 4 checks did not repeat the November authenticated workflows or provision a database. |

The November trials and release checks are recorded in the [final project report, Tables 22 and 27–29](Handheld_Words_Final_Report.pdf). The README gives the [steps to reproduce the clean build](../../README.md#installation).

### Client feedback, training and handoff

Dr. Meredith wanted to search for objects using the words museums use in different languages. She also wanted to change her mind after keeping or dismissing a find. We added four-language search for rings and pendants and an **Undo** button for the last choice. She still needs to review which terms to add next. [Client requests](../Sprint_5/Sprint_5_Report_Addendum.md) · [November 4 delivery](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57)

In the November 18 walkthrough, the import screen made it hard to tell that a Chicago ring was already in the catalog. We shortened its message from 126 words to 29 and added **View existing record**. In the December 3 local version, we also grouped museum results with the same title. One Met search went from 25 separate entries to five rows. Researchers can expand a row and choose the exact object by its museum number. The December walkthrough shows this local layout. A first-time researcher still needs to try it independently. [November walkthrough and revisions](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md)

| Handoff item | Evidence available as of December 4 |
| --- | --- |
| System and documentation | [Live catalog](https://artifact-webapp-demo.vercel.app), [researcher user manual](User_Manual.md), [illustrated final report](Handheld_Words_Final_Report.pdf), [application setup](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/README.md) and [hosting guide](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/hosted-demo.md). |
| User training and formal delivery | A November 3 update shared the application and walkthrough. On December 3, Nicholas gave Dr. Meredith a live demo of the artifact list, map, add-and-review workflow and date/region model, then gave her the hosted link so she could use the catalog on her own. She said the foundation of the site is strong and that the remaining work is mostly small usability fixes. |
| Client feedback from the final demo | Dr. Meredith asked for six changes: show contributors' real names instead of user IDs in the review popup, add spell check to fields such as materials, place more artifacts on the map, remove the Heidelberg number from titles, show the model's test results with a note that its output must be checked, and sort by artifact date. These requests are the first handoff priorities. |
| Minutes of client meeting 1 | November 18, about 30 minutes. Attendees: Dr. Meredith and the team. Agenda: walk through the import and research screens and decide how to improve the interface. Finding: the import preview made it hard to tell that a Chicago signet ring was already in the catalog. Decision: shorten that message and link straight to the existing record. Follow-up: the message went from 126 words to 29 and gained **View existing record**; museum results with the same title were later grouped into one expandable row. [Walkthrough and revisions](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md) |
| Minutes of client meeting 2 | December 3, 10:15 AM, about 35 minutes. Attendees: Dr. Meredith and Nicholas Vendeland for the team. Agenda: live demo, delivery of the hosted catalog and feedback. Decisions and follow-up are recorded in the two rows above. The meeting recording was lost when the laptop ran out of storage, so these written minutes were submitted on Canvas instead. The November 18 team demonstration is recorded in the [final report, pp. 22, 26, 28](Handheld_Words_Final_Report.pdf). |

### Kanban and individual contributions

The [team board](https://github.com/users/6arcia-Lui5/projects/9/views/6) requires project access. The linked issues below give reviewers the public record of completion, remaining criteria and assignees as of December 4. Issue #57 bundles four merged PRs. Issues #51–56 were closed as completed on December 10 in the [Sprint 6 milestone](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/milestone/2). Story-point totals were unavailable.

![Capstone Repository Kanban on GitHub with Backlog, In progress, In review, Done and Limbo columns](evidence/kanban-2026-12-10.jpg)

*Figure 2. The team Kanban board on December 10. Each card is a GitHub issue with its assignees. All 16 issues are done.*

| Team member | Contribution and timing |
| --- | --- |
| Jefferson Kline | Integrated discovery, private decisions and multilingual terms, then shipped the catalog map, source review and cited materials corrections. Verified the November hosted release. [Discovery integration PR](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/16) · [November 30 release](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/b30ec75) |
| Luis Garcia Rangel | Prototyped modification requests and notifications on November 1 and fixed their endpoint handling on November 2. The December materials workflow adapts his proposal to the catalog's existing review process. [November 1 prototype](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/1b433b9052) · [November 2 fix](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/4173439b73) |
| Nicholas Vendeland | Developed the date/region models and evaluation used in the November Heidelberg comparison. His model and catalog-fix PRs merged November 1, following implementation in Sprint 5. He shares the open evaluation and local-companion assignments. [Model PR](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/10) · [Catalog fixes](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/8) · [Evaluation issue](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/52) |

## Unfinished Work

The six requests from the December 3 demo come first. The next handoff task is to observe Dr. Meredith using her approved account to find HD000047, distinguish its visible letters from the expanded edition, export the reading and build a mixed-source collection. Record where she needs help, her feedback and any change she accepts. The receiving operator also needs to restore the database and private images together and reopen a known record. Appendix B gives both exercises. [Acceptance and recovery procedures, p. 25](Handheld_Words_Final_Report.pdf)

## Completed Issues/User Stories

[Documentation issue #57](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57) closed November 4 after the hosted check. Its four implementation stories have merged PRs.

- [PR #13 – museum keyword discovery and import preview](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/13)
- [PR #14 – persistent, private Keep, Dismiss and Undo](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/14)
- [PR #15 – optional multilingual museum terms](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/15)
- [PR #16 – discovery-to-list workflow and simplified research screens](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/pull/16)

The later [source, map and EpiDoc release](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/5bd48b8), [catalog redesign](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/b0f2974) and [materials workflow](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/aff249b) are traceable to application commits.

- [#51 – Client tasks and access policy](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/51)
- [#52 – Client-domain model evaluation](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/52)
- [#53 – Manual-entry duplicates](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/53)
- [#54 – Hosted recovery and handoff](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/54)
- [#55 – Researcher local companion](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/55)
- [#56 – Sprint 5 report, presentation and videos](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/56)

Issues #51–56 were closed as completed on December 10.

## Incomplete Issues/User Stories

None. All Sprint 6 issues on the board are closed. The six requests from the December 3 client demo are tracked as post-handoff improvements.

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

<details>
<summary>PowerPoint sources, image credits and optional demo clips</summary>

| Slide | Source or image credit | Optional recording cue |
| --- | --- | --- |
| 1. Handheld Words | [Ring of Leontios, ca. 1000](https://www.metmuseum.org/art/collection/search/466087), The Metropolitan Museum of Art. Purchase, Rogers Fund, and Rogers Fund, by exchange, 1982. Open Access, CC0. | |
| 2. Sprint overview | [Sprint 5 report](../Sprint_5/sprint_5_report.md) and this report’s work summary. The phone screenshot shows the hosted catalog on November 30. | |
| 3. Museum finds | [November discovery release](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57). The screenshot shows a [Chicago signet ring](https://www.artic.edu/artworks/229963) in the project tour. | Save the ring to the private list, dismiss it, then choose **Undo**. |
| 4. Import preview | Matched before-and-after screenshots from the [November 18 walkthrough and first revision](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md). | Preview the same ring and open **View existing record**. |
| 5. Study collection | The screenshot shows the November 18 test collection. See the [study results](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md) and [final report, pp. 16 and 27](Handheld_Words_Final_Report.pdf). | Open a record from the Chicago and Heidelberg collection and point out its source ID. |
| 6. Map | Screenshot of the Italy filter from the [mapping trial](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/product-refinement-plan.md). See [final report, Table 27](Handheld_Words_Final_Report.pdf). | Switch to **Production / stated origin**, filter to Italy in 1400–1500 and open a drawing. |
| 7. Original letters | [Heidelberg inscription HD000047](https://edh.ub.uni-heidelberg.de/edh/inschrift/HD000047). Cabra altar photo by Armin U. Stylow, [Gerión 1 (1983), p. 297, fig. 13](https://revistas.ucm.es/index.php/GERI/article/view/GERI8383110267A), Universidad Complutense de Madrid, CC BY 4.0. The screenshot shows the revised reading panel. See [final report, pp. 19–21 and 27](Handheld_Words_Final_Report.pdf). | Point to V S on the altar and in the published reading, then download the XML. |
| 8. Model suggestions | The screenshot shows the local model demonstration on HD000047. [Comparison with similar inscriptions](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/ml-heidelberg-parallels.md) · [Photo-reading evaluation](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/photo-transcription-evaluation.md) | Open the date and place suggestions and inspect one similar Heidelberg inscription. |
| 9. Materials corrections | The screenshot shows source history for Met object 65762 on November 30. The December 1 [corrections workflow](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/aff249b) builds on [Luis’s prototype](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/commit/1b433b9052). | On a test record, suggest a material change and show the owner’s decision in **My Records**. |
| 10. Verification | This report’s sprint objectives table and the [final report, Tables 22 and 29](Handheld_Words_Final_Report.pdf). | |
| 11. Team contributions | This report’s individual contributions table, the [discovery release](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/57) and the [Sprint 6 milestone](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/milestone/2). | Show the four merged discovery changes and the completed follow-ups. |
| 12. Kanban board | Screenshot of the [team board](https://github.com/users/6arcia-Lui5/projects/9/views/6) on December 10 (Figure 2). | Point to the Done column: all 16 issues are complete. |
| 13. Handoff | December 3 final client demo and feedback. [Researcher manual](User_Manual.md), [final report, pp. 22–25](Handheld_Words_Final_Report.pdf) and this report’s open issues. Photo of the [marble funerary inscription, accession X.248.4](https://www.metmuseum.org/art/collection/search/256774), The Metropolitan Museum of Art, Museum Accession, Open Access, CC0. | |

</details>
