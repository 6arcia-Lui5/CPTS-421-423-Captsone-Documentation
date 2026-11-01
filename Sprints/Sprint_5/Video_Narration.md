# Sprint 5 Video Narration

Two silent background-video versions follow this timeline. Total duration is about 00:11:50. Record your voice while following the time cues; leave short pauses for the actions. The clean version contains the presentation and real application footage with no added captions, cursor drawings, cards or toasts. The captioned version places this narration in a separate subtitle band below the image, keeping the full slide or application visible. Natural text inside the actual application and slides remains in both versions.

The application footage was recorded November 1 in a newly created disposable database schema. Sign-in housekeeping was not recorded. The public museum examples and explicitly labelled recording fixtures are demonstration data, not client acceptance evidence. Local photo readers and the hosted baseline metadata service are identified at their segments.

| Start | End | Screen |
| --- | --- | --- |
| 00:00:00 | 00:00:34 | Slide 1 |
| 00:00:34 | 00:01:06 | Slide 2 |
| 00:01:06 | 00:01:46 | Slide 3 |
| 00:01:46 | 00:01:54 | Slide 4 |
| 00:01:54 | 00:02:28 | search — moving application |
| 00:02:28 | 00:02:59 | import — moving application |
| 00:02:59 | 00:03:07 | Slide 5 |
| 00:03:07 | 00:03:47 | edit — moving application |
| 00:03:47 | 00:04:25 | collections — moving application |
| 00:04:25 | 00:04:39 | collection-results — moving application |
| 00:04:39 | 00:04:46 | Slide 6 |
| 00:04:46 | 00:05:30 | review — moving application |
| 00:05:30 | 00:05:44 | saved-decisions — moving application |
| 00:05:44 | 00:05:58 | history — moving application |
| 00:05:58 | 00:06:46 | Slide 7 |
| 00:06:46 | 00:08:04 | transcription — moving application |
| 00:08:04 | 00:08:25 | metadata — moving application |
| 00:08:25 | 00:09:00 | Slide 8 |
| 00:09:00 | 00:09:44 | Slide 9 |
| 00:09:44 | 00:10:24 | Slide 10, then actual report contents, component diagram and test table |
| 00:10:24 | 00:10:58 | Slide 11 |
| 00:10:58 | 00:11:28 | Slide 12 |
| 00:11:28 | 00:11:50 | Slide 13 |

## 00:00:00 Handheld Words

We are building Handheld Words, a private catalog for researching artifacts and the inscriptions on them. Our users need to preserve the original text, photographs and source information while organizing research and reviewing changes. This is our Sprint 5 update for October first through October thirty-first. We will show the working catalog, explain what each person contributed, and separate completed development from the validation still needed.

## 00:00:34 Sprint objectives

Sprint 4 established protected access, but the catalog still needed usable data and finished research workflows. In Sprint 5 we aimed to finish those workflows, connect them into a deployed system, and test the complete experience. The original plan also mentioned an accuracy report above seventy percent without defining the metric or evaluation population. We report the actual top-one and top-three results separately and still need an agreed acceptance metric and client evaluation.

## 00:01:06 Team contributions and Kanban

Luis developed search, spreadsheet imports and authentication routing. Nicholas built the date and region models, prepared training data and evaluated the results. I integrated their work and completed the catalog workflows, transcription review and hosting setup. We reconciled this focused board on November first using existing commits and test evidence. Ten cards are Done: nine cover October implementation and one covers the November first hosted follow-up. The report and video card remains In progress, and five acceptance and reliability follow-ups are in Backlog. Card closure dates are separate from development dates; each card links its source evidence.

## 00:01:46 Search and import records

Search and museum imports now connect the interface to actual research records.

## 00:01:54 Search and import records — search

Here is the search workflow in the current application. The demonstration uses a separate test database so that recording does not change the shared research catalog. We enter Dionysius from the plaque's original Latin inscription and add a Latin language filter. The result is one matching artifact. Reloading keeps the search and filter in the address. Opening the result shows the saved inscription in its original script, rather than replacing it with a translation. This connects the search interface to persisted research data.

## 00:02:28 Search and import records — import

Next is a museum import. We choose the Metropolitan Museum source and enter the plaque's object number. The application retrieves a preview before creating any artifact. This example is already in the catalog, so the preview marks it as a duplicate and prevents a second import. The researcher can inspect the source facts and mapping before committing valid rows. An equivalent artifact entered manually can still escape this duplicate check; that remains a separate follow-up.

## 00:02:59 Edit and organize research

Drafts, editing and collections make the catalog usable for ongoing research.

## 00:03:07 Edit and organize research — edit

The record workflow also supports incomplete research. In this disposable example, we choose a draft and enter a title while leaving unknown details blank. Saving does not require us to invent measurements, a date, or a place. We then open the same record in the edit form, revise the title, and save again. Reloading demonstrates that the change persisted. In a real research record the same workflow handles the known metadata and multiple inscription entries. Ownership and backend validation govern the saved changes; an edit link alone would not establish that behavior.

## 00:03:47 Edit and organize research — collections

Collections organize artifacts for a research question without copying the underlying records. Here we create an inscription study, select the plaque and a ring from search results, and download the selection as CSV. We then add those two readable records to the collection. Opening the collection shows them together. Removing collection membership is different from deleting the artifact itself. These are real saved interactions in the isolated recording database, not a drawn mockup.

## 00:04:25 Edit and organize research — collection-results

The collection now contains the two selected artifacts. We scroll to the results so that both the membership count and the actual saved records can be inspected.

## 00:04:39 Review submissions and preserve history

Editorial review and revision history keep decisions and research changes traceable.

## 00:04:46 Review submissions and preserve history — review

The review queue makes editorial decisions explicit. These two entries are labelled recording fixtures. We approve one after entering a factual note and confirming the action. It leaves the pending queue. For the second entry, we request a source photograph and museum number before approval. The contributor receives that actionable request. The API checks the user's role and the revision being decided. Reviewers cannot approve their own submissions, and administrator self-approval requires a reason. An editorial approval means the catalog workflow was followed; it does not certify an ancient reading as correct.

## 00:05:30 Review submissions and preserve history — saved-decisions

Switching the review queue to changes requested shows the saved request and its note. The decision is retained for the contributor; it is not just a temporary message.

## 00:05:44 Review submissions and preserve history — history

The draft's history records its saved changes. Earlier research stays traceable, and restoration is an explicit permission-checked action. Here we inspect the two revisions without overwriting another researcher's work.

## 00:05:58 Assisted readings require researcher review

Photo transcription now produces a draft beside the original photograph. We compare readers, correct the text and explicitly add it before saving. This screenshot uses the local development readers; the hosted setup differs. The curved Greek example produced conflicting readings, so no transcription was accepted. Date and region checks are separate and leave catalog facts unchanged. Nicholas’s historical corpus evaluation measured fifty-seven point four three percent region accuracy for the top choice and eighty-one point one one percent within the top three. Those are different metrics. The hosted service uses only the baseline, whose top-choice result was fifty point eight four percent. These corpus results do not establish accuracy on our client’s objects.

## 00:06:46 Assisted readings require researcher review — transcription

For the photograph workflow, we open the plaque in the editor and choose its catalog image. This part of the recording uses the local development readers. It is separate from the hosted two-reader configuration. We select Latin and run the comparison. The readers process the actual museum photograph; the time spent waiting is visible in this demonstration. A result is still only a draft. We can open the original machine readings and inspect their disagreements beside the image. Here we replace the draft with the earlier manually checked reading before explicitly adding it. The earlier reading is a demonstration reference, not a newly verified scholarly edition. Nothing from the model changes the catalog automatically. We save the record and inspect the inscription entries afterward. A separate curved Greek example was harder: its unverified conflicting readings were not accepted. We do not infer general recognition accuracy from this one plaque or from an attractive-looking result.

## 00:08:04 Assisted readings require researcher review — metadata

Date and region review reads saved inscription text. This local catalog calls the hosted baseline service. The result suggests an interval and region while retaining saved facts. Here no catalog place was recorded, so the service says region metadata was not checked. This is review guidance, not automatic correction.

## 00:08:25 Deployed system

The deployment uses Vercel for the website and API, Neon for PostgreSQL, and a private Cloudflare R2 bucket for photographs. Photo reading runs through a Cloudflare Worker with two vision readers. There is no hosted OCR engine, and the separate date and region service runs the baseline model because the deep model is too large for that hosting setup. This makes the demonstration independent of a local model computer, but it introduces usage limits and different model behavior. We still need client acceptance and representative hosted performance measurements.

## 00:09:00 Integration and system testing

In the November first recheck, one hundred twenty-eight backend tests and forty-eight frontend tests passed, along with both builds and lint. One database test was skipped. The initial concurrent run had a short stub timeout; the serial rerun passed unchanged. The historical browser run passed twenty-five checks and skipped five photo-service checks. At ten thousand synthetic records, pagination returned twenty-four records plus a count in about forty-two kilobytes, compared with seventeen megabytes for the old unbounded result. These return different amounts of data; the result demonstrates bounded delivery, not production capacity. Client testing remains pending.

## 00:09:44 Client feedback and report refinement

The October seventh feedback asked for more complete features, real-artifact ML demonstrations and better client access. The revised report now has a two-level contents page with updated page numbers. Its component diagram shows the interface, API, identity, database, photographs and model services, with subsystem responsibilities documented below. The test table separates expected results, observed results, status and requirements, and keeps historical checks distinct from new verification. The museum workflows respond to the feature feedback. Authentic client meeting records and post-deployment acceptance remain the evidence gap.

## 00:10:24 Responsible use of AI

We used Codex to assist implementation, testing and documentation. We checked its output against the code, tests and saved results. In the product itself, the same principle matters: a fluent machine reading can still contain invented or incorrect letters. We show disagreements, preserve the source photograph, and require an explicit review step before saving. We have not measured a causal time saving or general quality improvement from using an assistant. The team remains responsible for the code, research decisions and submitted report.

## 00:10:58 Challenges and retrospective

Combining the catalog, authentication and model branches required preserving each contributor’s work and checking the resulting behavior. Recognition also behaved differently across photographs and hardware. We addressed that by making readings reviewable and keeping manual paths available. The main process improvement is to capture evidence when the work happens: update acceptance criteria, record client testing and keep the report aligned with the real deployed configuration. We also need to verify backup recovery and resolve the duplicate-import limitation.

## 00:11:28 Next steps

Sprint 5 expanded the protected demo into a research catalog with imports, editing, collections and editorial review. Next we need client acceptance, authenticated hosted workflow checks and backup recovery evidence. We will evaluate the research tools on representative material and keep the issue evidence current as work is accepted. Thank you to our client and course staff for reviewing our progress.
