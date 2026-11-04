# Handheld Words Artifact Catalog

## Project summary

Handheld Words is a private research catalog for importing, finding, editing, and reviewing artifacts, photographs, and original inscriptions.

The project combines a React website, an authenticated catalog API, PostgreSQL research data, and optional model assistance. Researchers retain control of source facts and accepted readings. Photo transcription and date/region suggestions remain review aids.

This submission covers **Sprint 5, October 1–31, 2026**, with clearly dated November 1 verification and deployment updates. Team: Jefferson Kline, Luis Garcia Rangel, and Nicholas Vendeland.

**Sprint 5 demo video (unlisted):** [Watch the final presentation on YouTube](https://youtu.be/_YbQyquv4zk).

## Installation

### Prerequisites

Developer setup requires Git, Node.js 24 with npm, PostgreSQL 14 or newer, and a Clerk development application. Optional local model services use Python 3.12 and their own dependencies. Researchers using the hosted website do not need development tools.

### Add-ons

React/Vite builds the interface; Express/TypeScript provides the API; Drizzle/PostgreSQL manages data; Clerk provides identity. The hosted demonstration uses Vercel, Neon, private Cloudflare R2 photographs, Workers AI photo readers, and a separate baseline date/region service. Development can instead use local vision/OCR services.

### Installation steps

The application is in a separate repository:

```sh
git clone https://github.com/6arcia-Lui5/Artifact-Webapp-MVP.git
cd Artifact-Webapp-MVP
git checkout 757729483678f02e7fad1886ab6202d80232116a
npm ci --prefix backend
npm ci --prefix frontend
npm run build --prefix backend
npm run build --prefix frontend
```

Use the application's [development setup](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/README.md#run-the-catalog-locally) for frontend/backend environment files and Clerk configuration. Keep credentials out of Git. Use a new development database for initial setup; existing databases require the [migration/backup procedure](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/backend/RESEARCH_API.md#postgresql-migration-and-recovery).

After configuration and database initialization, run these in separate terminals:

```sh
npm run dev --prefix backend
npm run dev --prefix frontend
```

Open [localhost:5173](http://localhost:5173). On PowerShell, use `npm.cmd` if `npm.ps1` is blocked.

**Installation verification:** A fresh checkout at the pinned revision installed both locked dependency sets and built both applications on November 1 using Node 24.22.1/npm 11.19.1. The check copied no credentials or environment files. Fresh database provisioning, Clerk setup, and authenticated startup were not part of that check.

## Functionality

1. Sign in with an approved account; account creation alone does not grant access.
2. Search metadata, original inscriptions, and translations, combine filters, and inspect the source record.
3. Create or edit a draft, retaining unknown metadata and original-script inscriptions.
4. Preview spreadsheet or museum records before importing selected valid rows.
5. Organize readable artifacts into collections and export permitted records.
6. Review photographs, source credits, and revision history. Correct model drafts before explicitly adding/saving them.
7. Reviewers approve submissions or request changes; backend rules enforce permissions and revision checks.

The [hosted catalog](https://artifact-webapp-demo.vercel.app) is available to approved users. The November 1 [hosted setup](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP/blob/7577294/docs/hosted-demo.md) describes the current configuration. It supersedes older hosting-status paragraphs elsewhere in the application documentation: hosted date/region inference uses the baseline model; photo comparison has two vision readers and no dedicated hosted OCR engine.

## Known problems

- The shared catalog's seven legacy/test records still need source-field and image-link reconciliation against the original workbook. New import validation does not retroactively repair those rows; the source audit is tracked in issue #54.
- Recognition can insert or confuse letters, particularly on curved/damaged Greek examples. Review against the source photograph.
- Museum-import duplicate checks can miss equivalent manually entered artifacts. Inspect the import preview and existing catalog before saving.
- External image links can change; preserve permitted originals with appropriate credits and backups.
- Client acceptance, representative model evaluation, recovery/load/uptime validation, the packaged local companion, and final public/private account policy remain outstanding. Private account, role, and profile implementation is complete.
- Similarity search, public read API policy, and complete EpiDoc validation are not established as delivered requirements.

## Contributing

Create a feature branch from the team's agreed integration branch. Link the issue, acceptance criteria, implementation, tests, and before/after evidence in a pull request. Preserve contributor history and keep source data, model measurements, and environment credentials correctly separated. Review database changes using the documented migration and recovery process.

## Additional documentation

- [Sprint 5 report](Sprints/Sprint_5/sprint_5_report.md)
- [Integrated project report](Sprints/Sprint_5/Project_Report_Sprint_5.docx)
- [Project report PDF](Sprints/Sprint_5/Project_Report_Sprint_5.pdf)
- [Project report supporting update](Sprints/Sprint_5/Sprint_5_Report_Addendum.md)
- [Recording presentation](Sprints/Sprint_5/Sprint_5_Presentation.pptx)
- [Final recorded Sprint 5 demo video (12:19, 1080p)](Sprints/Sprint_5/Sprint_5_Final_With_Demos.mp4) — recorded presentation with product demonstrations; [published as Unlisted on YouTube](https://youtu.be/_YbQyquv4zk).
- [Full clean background video](Sprints/Sprint_5/Sprint_5_Video_Clean.mp4)
- [Full captioned background video](Sprints/Sprint_5/Sprint_5_Video_Captioned.mp4)
- [Timed narration](Sprints/Sprint_5/Video_Narration.md)
- [Subtitles](Sprints/Sprint_5/Sprint_5_Video_Subtitles.srt)
- [Commit and issue traceability](Sprints/Sprint_5/Commit_Traceability.md)
- [Testing evidence](Sprints/Sprint_5/Testing_Evidence.md)
- [Submission readiness](Sprints/Sprint_5/Submission_Readiness.md)
- [Existing catalog how-to video](https://youtu.be/1ZpEK0dKiZY) — workflow demonstration; the final Sprint 5 MP4 is linked above; [the full Sprint 5 presentation is published as Unlisted](https://youtu.be/_YbQyquv4zk).
- [Application source](https://github.com/6arcia-Lui5/Artifact-Webapp-MVP)
- [Reconciled current Kanban](https://github.com/users/6arcia-Lui5/projects/9/views/6)
- [Documentation repository](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation)

## License

The documentation repository contains an MIT license. Preserve each source repository's license and the source-specific data/image reuse conditions; this README does not grant new rights to third-party material.
