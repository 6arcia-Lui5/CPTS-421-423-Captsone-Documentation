# Sprint 5 Project Report Update

CptS 423 Software Design Project II | Fall 2026

Digital Humanities Data Mining and Visualization — Handheld Words artifact catalog

Jefferson Kline, Luis Garcia Rangel, Nicholas Vendeland

This November 1, 2026 addendum updates the October 5 project-report snapshot with Sprint 5 implementation and testing results. It follows the existing report's section labels. November 1 deployment and verification are dated follow-ups to the October 1–31 sprint. The original report remains preserved; this addendum is not a claim of final client acceptance.

## I. Introduction

The catalog supports private research on artifacts, photographs, and inscriptions. Sprint 5 added connected workflows for discovery, imports, editing, collections, moderation, and research history. Model services provide transcription drafts and date/region hints that researchers inspect before changing saved data. The priority remains a stable, usable research database with traceable source facts.

## II. Team Members and Bios

Luis Garcia Rangel authored October search, spreadsheet-import, and routing changes. Nicholas Vendeland developed and evaluated date/region models and corpus-processing tools. Jefferson Kline integrated these contributions with protected access, record editing, research workflows, transcription review, tests, and deployment follow-up. [The sprint report](sprint_5_report.md) links the retained contribution history. All three members are pursuing a BS in Computer Science with Fall 2026 graduation, confirmed by the team on November 1. Biographies describe their verified project focus.

## III. Project Requirements Specification

### III.2. Use Cases

![UML use-case diagram](evidence/use-case-diagram.svg)

*Figure 1. Main catalog use cases. Approved contributors use the research workflows; reviewers and administrators additionally decide submissions according to their permissions.*

**Table 1. UC-01 Enter the private application**

| Field | Specification |
| --- | --- |
| Actor and requirements | Approved user; FR-1, FR-2 |
| Precondition | The user's Clerk account is on the approved-account list. |
| Basic path | Open a protected page, sign in, and return to the requested destination. |
| Alternative path | Invalid credentials retain the login state; an authenticated unapproved account receives access denial. |
| Postcondition | Only the approved session can read catalog data. |

**Table 2. UC-02 Browse and view an artifact**

| Field | Specification |
| --- | --- |
| Actor and requirements | Approved user; FR-8, FR-9 |
| Precondition | A signed-in session can read the selected records. |
| Basic path | Search text, apply filters, page through results, open an artifact, and inspect its photographs, inscriptions, and source. |
| Alternative path | No matches produce an empty result; invalid filters produce actionable feedback. Unreadable records remain inaccessible. |
| Postcondition | Search does not modify the artifact; filters can survive reload through the URL. |

**Table 3. UC-03 Create or edit an artifact**

| Field | Specification |
| --- | --- |
| Actor and requirements | Contributor or permitted administrator; FR-2, FR-4, FR-6, FR-7 |
| Precondition | An approved contributor can create a record; editing requires ownership or the necessary administration permission. |
| Basic path | Enter known metadata, retain unknowns as a draft, add original-script inscriptions, save, and reload. |
| Alternative path | Invalid values are rejected. A stale revision returns a conflict. Model text remains unsaved until explicitly accepted and saved. |
| Postcondition | Authorized record and inscription changes persist together; substantive edits require editorial review. |

**Table 4. UC-04 Review a submission**

| Field | Specification |
| --- | --- |
| Actor and requirements | Reviewer or administrator; FR-2, FR-10, FR-11 |
| Precondition | The actor can review the current submitted revision. |
| Basic path | Inspect the record and source, document a decision, approve or request changes, then inspect the saved status/history. |
| Alternative path | Reviewers cannot approve their own records. Administrators must document reasons for own-record approval. Conflicting revisions require renewed inspection. |
| Postcondition | The editorial decision and audit information are saved; approval does not certify scholarly correctness. |

**Table 5. UC-05 Import and explore research data**

| Field | Specification |
| --- | --- |
| Actor and requirements | Approved contributor; FR-4, FR-5, FR-6, FR-8 |
| Precondition | A supported spreadsheet or permitted source record is available. |
| Basic path | Preview mappings/source facts, inspect errors and duplicates, select valid rows, import drafts, and organize readable records into a collection or export them. |
| Alternative path | Preview creates no artifacts. Invalid/duplicate rows are excluded. Manually entered equivalents can escape duplicate detection and require inspection. |
| Postcondition | Selected new records retain source identity and missing values; museum import does not automatically copy original image files or run transcription. |

### III.3. Functional Requirements

**Table 6. Updated requirement status**

| Requirement | Current implementation and remaining acceptance |
| --- | --- |
| FR-1 Authentication | Clerk and approved-account access implemented. Public registration policy remains restricted for the private demonstration. |
| FR-2 Roles | Contributor ownership, trusted reviewers, and backend-configured administrators implemented. Anonymous guest catalog access remains disabled. |
| FR-3 Profiles | Clerk account/profile controls and own-record workflows are implemented; issue #37 is closed for the private-catalog scope. Final client policy and a fresh profile-save acceptance check are tracked in #51. |
| FR-4 Submission | Draft creation, editing, photographs, and transactional multiple-inscription saves implemented. |
| FR-5 Standardization | Import mapping and signed date fields are supported. A general semantic authority-based normalization pipeline is not established. Unknown source facts stay unknown. |
| FR-6 Validation | Field/date/file checks, preview errors, duplicate warnings, ownership, and revision guards implemented. Duplicate detection remains incomplete across manual and museum entry. |
| FR-7 Inscription formatting | Original scripts, multiple entries, translation, and readable-erasure input handling are supported. Full EpiDoc encoding/schema compliance remains unverified. |
| FR-8 Search | Metadata, original inscription, translation search, and structured filters implemented. |
| FR-9 Advanced exploration | Structured filtering and pagination implemented; similarity-based artifact exploration is not established. |
| FR-10 Peer review | Approve/request-changes and revision workflows implemented. A separate proposed-edit mechanism for every non-owner workflow is not established. |
| FR-11 Validation status | Research status (`draft`, `reviewed`, `uncertain`) and editorial moderation (`pending`, `approved`, `changes_requested`) are separate. These differ from the original Pending/Verified/Flagged vocabulary and need client agreement. |
| FR-12 Public read API | Catalog API remains private. Public read access and its final rate-limit contract remain unresolved. |

### III.4. Non-Functional Requirements

Authentication, ownership enforcement, revision history, modular structure, and repeatable builds have implementation/test evidence. The original two-second search, five-second submission, one-million-artifact scale, and 99% uptime targets are not established by the available measurements. A 10,000-record synthetic query-path experiment demonstrates bounded page payloads; it does not establish those production targets. Accessibility, client task success, and backup recovery require dedicated assessment.

## IV. Software Design

### IV.1. Architecture Design

![UML component overview](evidence/component-diagram.svg)

*Figure 2. November 1 hosted component dependencies. The frontend and API run on Vercel; model outputs return through the catalog workflow for explicit researcher review. Local development can use different model/OCR services.*

**Table 7. Subsystem descriptions, concepts, and services**

| Subsystem | Description | Concepts and algorithms | Services provided / required |
| --- | --- | --- | --- |
| Research interface | Displays catalog, editor, imports, collections, and review screens | URL-backed filters, pagination, draft state, explicit model-text acceptance | Provides research UI; requires Clerk and catalog API |
| Catalog API | Enforces access and coordinates saved workflows | Validation, scoped visibility, transactions, optimistic revision checks, staged imports | Provides authenticated JSON/image routes; requires identity, database, storage, optional inference |
| Identity | Maintains sessions and approved application access | Clerk sessions plus backend allowlist/role policy | Provides identity/session verification; requires configured accounts |
| Research persistence | Stores artifacts, inscriptions, collections, provenance, and history | PostgreSQL constraints/transactions, explicit migrations, revision snapshots | Provides durable metadata; requires database administration and separate recovery verification |
| Private photographs | Stores permitted original files and thumbnails outside the database | Authenticated delivery, file validation, storage accounting | Provides image bytes; hosted adapter requires private R2 configuration |
| Inference | Produces photo-reading drafts and date/region suggestions | Hosted vision-reader comparison; baseline text model for hosted dating/region | Provides suggestions; requires network services and researcher review |

### IV.2. Data Design

Artifacts have stable identifiers, ownership, source and museum metadata, optional signed dates, revision information, and separate editorial/research statuses. Inscription rows preserve original text, language, script, and optional translation. Collection membership organizes records independently of the artifact's existence. Image metadata records credits, licenses, source links, and storage identifiers; bytes reside in the image store. Imports retain source identity and preview state, while history supports inspection and controlled restoration. Database and image-store backups must be recovered together to restore uploaded photographs.

### IV.3. User Interface Design

The interface uses separate discovery, editing, import-preview, collection, and review workflows. The import preview makes missing fields and duplicate warnings inspectable before data is saved. Researcher review remains beside the source photograph, and the application requires explicit acceptance of generated text. The November 1 search fix removes duplicated filter forms after a search.

![Actual import preview](evidence/import-preview.jpg)

*Figure 3. Existing local development walkthrough capture showing an import preview, duplicate warning, and source facts. It is application evidence, not a hosted client-acceptance session.*

### IV.4. Constraints and Tradeoffs

The hosted date/region service uses the baseline model because the hosted packaging excludes PyTorch. Historical deep-model evaluation cannot describe current hosted predictions. Hosted photo comparison has two vision readers and no dedicated OCR engine. Local on-device OCR and a separate local companion are different deployment paths; the packaged Mac companion is unfinished. External museum links can disappear, and uploaded originals require appropriate reuse rights and private storage. Unknown facts and uncertain readings remain visible instead of being filled by model inference.

## V. Test Case Specifications and Results

### V.1. Testing Overview

**Unit testing:** Backend validation, data handling, transcription contracts, and frontend helpers are covered by automated checks.

**Integration testing:** Historical authenticated browser workflows use real Clerk/Neon sessions and disposable data to exercise persisted record lifecycles and permission boundaries.

**System testing:** The available browser log covers search/export, editing, collections, imports, moderation, concurrent edits, and exact private-image bytes. Five photo-service checks were skipped in that run.

**Performance testing:** The October 30 synthetic scale experiment measures database query paths and payload size for a single client. It excludes full HTTP/authentication/rendering cost and concurrent production load.

**Acceptance testing:** Post-deployment client task observations and sign-off are pending. Automated success is not user acceptance.

### V.2. Environment Requirements

November 1 checks used application commit `7577294`, Node.js 24.22.1, and npm 11.19.1. A new clone installed frontend/backend dependencies and built both applications without copied environment files or credentials. Database/account provisioning and authenticated startup were outside that clean-install check.

### V.3. Test Results

**Table 8. Dated test evidence**

| Aspect tested | Expected result | Observed result | Status | Related requirements |
| --- | --- | --- | --- | --- |
| Backend automated suite | Tests pass; database test needs disposable schema | 128 passed; one PostgreSQL-dependent check skipped, November 1 | Passed / one skipped | FR-2, FR-4, FR-6, FR-10; NFR-7, NFR-12 |
| Frontend helpers | Validation and UI-data helpers pass | 48 passed, November 1 | Passed | FR-6, FR-8, FR-9; NFR-12 |
| Builds and lint | Both production builds and frontend lint complete | All passed, November 1; frontend bundle warnings remain | Passed with warnings | NFR-11, NFR-12 |
| Fresh installation | New checkout installs locked dependencies and builds | Both `npm ci` and builds passed; no credentials/config copied | Passed for install/build | NFR-11, NFR-12 |
| Browser workflows | Saved data, access boundaries, imports, and exports behave as expected | Historical log: 25 passed, five photo checks skipped | Historical passed / skipped | FR-1, FR-2, FR-4, FR-6, FR-8–11 |
| Hosted availability | Website/model respond; anonymous API reads denied | Website/model health 200; anonymous catalog API 401, November 1 | Passed for checked endpoints | FR-1, FR-2; NFR-5 |
| Query-path scale | New page delivery remains bounded as data grows | About 42 KB for 24 rows versus 17 MB for the historical 10,000-row unbounded result | Measured synthetic workload | NFR-1, NFR-3; targets unverified |
| Client task usability and acceptance | Client completes representative research tasks and records feedback | No dated post-deployment acceptance results located | Pending | NFR-10; client acceptance |
| Recovery, uptime, accessibility | Recovery succeeds; uptime and accessibility targets measured | Dedicated results unavailable | Unverified | NFR-4, NFR-10; recovery/handoff acceptance |

An initial concurrent backend run hit a 400 ms transcription-stub timeout; a serial rerun passed unchanged. This timing sensitivity remains recorded. Historical model metrics and photo experiments are described in the sprint report with their populations and limitations.

## VI. Projects and Tools Used

**Table 9. Languages and implementation tools**

| Language or tool | Project use |
| --- | --- |
| JavaScript / React / Vite | Browser application and development builds |
| TypeScript / Node.js / Express | Catalog API and validation |
| SQL / PostgreSQL / Drizzle | Research data, queries, migrations, and transactions |
| Python / FastAPI / model libraries | Date/region training, evaluation, and inference |
| Clerk | Sessions and identity integration |
| Vercel / Neon / Cloudflare R2 and Workers AI | Current hosted website/API, database, photographs, and photo-reading gateway |
| Node test runner / Playwright / ESLint | Automated checks, historical browser workflows, and lint |
| Git / GitHub | Contribution history, issues, pull requests, and project board |

Implementation/setup references: [application README](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/README.md), [research API](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/backend/RESEARCH_API.md), and [hosted setup](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/docs/hosted-demo.md). This addendum does not make comparative tool-performance claims.

## VII. Description of Final Prototype

### System Overview

The prototype is a protected research catalog with connected record, import, collection, moderation, image, and inference workflows. Its current development features exceed the October 5 snapshot; researcher acceptance remains outstanding.

### User Guide and Major Use Cases

Sign in with an approved account. Search or filter the catalog and open an artifact to inspect its source and photographs. Create or edit a draft using known facts and original-script inscriptions. Preview imports before saving selected rows. Organize readable records in a collection and export permitted results. For photo reading, review the draft beside the photograph, correct it, explicitly add it, and save. Reviewers inspect source information before approving or requesting changes. These paths correspond to Tables 1–5.

### Prototype Screenshots

Figure 3 shows a real import workflow; the [PowerPoint](Sprint_5_Presentation.pptx) includes additional readable development captures for collections, moderation, and transcription. The [catalog how-to](https://youtu.be/1ZpEK0dKiZY) is workflow evidence, not the complete Sprint 5 presentation. Existing captures are labelled by their development environment.

### Client Feedback and Acceptance

October 7 instructor feedback requested greater completion, real-artifact ML demonstrations, access, and coordination. The integrated features and museum-photo demonstrations respond to those requests. Actual client access and task feedback still need verification. Two authentic October MoMs have not been located; later meetings must keep their actual dates.

The retained November 3 review of client correspondence records requests for term variants and multilingual museum discovery (September 4), revised artifact/inscription fields (September 30), naming and access clarification (October 12), and dataset/coin-classification questions (October 14). Luis supplied access information October 12. Jefferson answered the bot question October 18, and Hallie acknowledged it October 19. These exchanges document client priorities and replies, not acceptance of the deployed system.

Scheduling correspondence confirms a September 30 meeting arrangement for 8 am and no October 7 meeting. An October 14 arrival message and October 26 scheduling query are communication evidence, not meeting minutes. The November 3 update proposed a Wednesday cadence; its acceptance was not established in the review. Two genuine October MoMs and dated post-deployment client task results remain unverified.

## VIII. Social Responsibility and Broader Impacts

Preserve source identity, original scripts, uncertainty, credits, and reuse conditions. Generated readings can add or confuse letters, so researcher correction and explicit saving remain necessary. Editorial approval must not be represented as scholarly proof. Client data and photographs require appropriate access and separate, verified backups.

## IX. Product Delivery Status

The website and hosted baseline model responded to November 1 checks. [Hosted configuration and transfer instructions](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/docs/hosted-demo.md) describe the current services. Client-owned service transfer, demonstrated recovery, sustained operation, and client sign-off are not established. Current availability does not establish 99% uptime.

## X. Conclusions and Future Work

Sprint 5 connected the catalog and models into reviewable research workflows. Next work should prioritize client access/acceptance, suitable labelled evaluation, manual/museum duplicate detection, recovery, hosted reliability, final account-policy/profile-save acceptance (#51), and local companion delivery. Define the plan's unspecified greater-than-70% accuracy metric with the client before claiming target achievement.

## XIV–XVI. Appendix Updates

**Appendix A:** The integrated report uses the confirmed BS in Computer Science and Fall 2026 graduation information. Preserve verified project-focus biographies; a genuine team photograph and any additional personal interests can be supplied when available.

**Appendix B:** Table 8 separates expected and observed results, status, and requirements. Detailed dated execution summaries accompany this submission. Original historical test evidence must retain its original date/environment.

**Appendix C:** Figure 4 records the actual reconciled board on November 1. The current-work view has 10 Done items (nine October implementation tasks and one November 1 hosted-services follow-up), one active delivery item, and five Sprint 6 follow-ups. Existing issues #37, #38, and #42 now correctly record completed private user-management, search, and public training-data work. New issues #44–#50 preserve the missing implementation evidence. #51–#55 track specific remaining validation/defect/delivery work; #56 tracks current report/video delivery. Each has contributor assignments, criteria, and milestones. No historical estimates were invented.

![Reconciled GitHub Kanban](evidence/kanban-reconciled-2026-11-01.png)

*Figure 4. Actual current-work view on the same GitHub project, captured after November 1 reconciliation. Other project views preserve historical work.*

The separate [submission readiness note](Submission_Readiness.md) records remaining October 13 editorial feedback, and distinguishes delivered materials from the remaining narrated publication and client evidence.
