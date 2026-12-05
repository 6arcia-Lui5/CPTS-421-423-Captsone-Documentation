# Handheld Words Artifact Catalog

## Project summary

Handheld Words helps researchers compare inscriptions on portable objects while keeping each photograph, reading and interpretation connected to its source.

The Historians built the catalog for Dr. Hallie G. Meredith at Washington State University. Researchers with approved accounts can discover objects across museums and epigraphic databases, import drafts into study collections, compare findspots with places of production, and export saved readings. The team is Jefferson Kline, Luis Garcia Rangel and Nicholas Vendeland. [Open the hosted catalog](https://artifact-webapp-demo.vercel.app)

## Sprint 6 | November 1–December 4, 2026

| Material | Where to start |
| --- | --- |
| Sprint report | [Objectives, results, client feedback, team contributions and retrospective](Sprints/Sprint_6/sprint_6_report.md) |
| Sprint 6 presentation | [PowerPoint with speaker notes and workflow recording cues](Sprints/Sprint_6/Sprint_6_Presentation.pptx) |
| Final project report | [Requirements, design, illustrated prototype and release tests (PDF, November 30)](Sprints/Sprint_6/Handheld_Words_Final_Report.pdf) |
| User manual | [Find an inscription, build a collection, use the map and review a reading](Sprints/Sprint_6/User_Manual.md) |
| Implementation | [Application source at the December 1 revision](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/tree/aff249b) |
| Team work and open issues | [Individual contributions](Sprints/Sprint_6/sprint_6_report.md#kanban-and-individual-contributions) · [Public Sprint 6 milestone](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/milestone/2) |
| Demo video | [Sprint 6 video status](Sprints/Sprint_6/sprint_6_report.md#youtube-link-of-sprint-6-video) |
| Course materials | [Rubric and original report and README templates](Sprints/Sprint_6/assignment) |

On November 30 an approved account imported four drafts into the hosted catalog and found each one again after signing in. All 14 earlier record summaries matched their pre-import values. On December 4 the live catalog loaded and anonymous API access required authentication. The sprint report records the separate status of client training and formal handoff.

## Installation

### Prerequisites and add-ons

The hosted catalog requires an approved account and a browser. Local development requires Git, Node.js 24 with npm, a new PostgreSQL 14+ development database, and a Clerk development application. React/Vite serves the interface, Express/TypeScript runs the API, and Drizzle manages PostgreSQL access. Hosted private photographs use Cloudflare R2. Optional date/region and photo-reading services have separate dependencies. [Service configuration](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/hosted-demo.md)

### Installation steps

1. Clone the application, select the reviewed revision, install dependencies and build both components.

   ```sh
   git clone https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository.git
   cd CPTS-421-423-Capstone-Repository
   git checkout aff249bed5a5991ad037d84880ea0a83333f3800
   npm ci --prefix backend
   npm ci --prefix frontend
   npm run build --prefix backend
   npm run build --prefix frontend
   ```

2. Create `frontend/.env` and `backend/.env` from the [application setup examples](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/README.md#2-configure-development-access). Configure a matching Clerk instance, approved account IDs, the API URL and a development database. Use the [initialization commands for a new, empty database](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/README.md#3-initialize-a-development-database) to create the baseline and apply migrations through `007_material_corrections.sql`. An existing database has its own [upgrade and backup procedure](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/backend/RESEARCH_API.md#postgresql-migration-and-recovery).
3. From the repository root, run `npm run dev --prefix backend` in one terminal and `npm run dev --prefix frontend` in a second. Open [localhost:5173](http://localhost:5173) and sign in. On Windows, `npm.cmd` works when PowerShell blocks `npm.ps1`.
4. To load real example data into a development catalog, open **Import → Use known object IDs**, select Heidelberg and look up `HD000047`. Check the preview, confirm one eligible row and reopen the resulting draft. If the source is already present, open the existing record. A CSV or XLSX file can be loaded through **Upload a spreadsheet**.

**Fresh-checkout verification, December 4.** Both locked installs and builds passed on Node 24.22.1 and npm 11.19.1. Frontend lint, 65 frontend unit tests and 166 backend tests passed. Three opt-in backend tests skipped because the checkout had no configured test database. Account setup, schema provisioning and authenticated startup were outside this clean-install check. [Dated release and testing results](Sprints/Sprint_6/sprint_6_report.md#sprint-objectives-and-verification)

## Functionality

Find a record, open its source and compare its original lettering with the published edition. To build a study set, preview a museum or spreadsheet import, confirm eligible rows and open the collection. The map lets you switch between findspot and production or stated origin. Reviewers can inspect record history and request changes. The [user manual](Sprints/Sprint_6/User_Manual.md) gives the steps and expected results.

## Known problems

- A manually entered artifact may lack the source ID used for museum deduplication. Search by accession or title before confirming a match. [Issue #53](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/53)
- Seven legacy/test records need reconciliation against the original workbook. External image links may expire. Recovery of the database and private photographs under the receiving operator remains open. [Issue #54](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/54)
- Damaged or curved Greek lettering can produce plausible invented characters in a photo reading. Regional predictions vary by evaluation set. Compare with the photograph, cited edition and source context before saving. [Model evaluation](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/ml-heidelberg-parallels.md) · [Client evaluation issue](https://github.com/6arcia-Lui5/CPTS-421-423-Captsone-Documentation/issues/52)
- Full scholarly EpiDoc markup round trips, client acceptance and a packaged local companion for the target laptop remain open. [Sprint 6 follow-up](Sprints/Sprint_6/sprint_6_report.md#incomplete-issuesuser-stories)

## Contributing

Create a feature branch, link the issue and acceptance criteria, test the affected workflow and submit a pull request with before/after evidence. Document research sources, rights and verification conditions. Keep credentials and private catalog data out of commits. [Contribution guide](CONTRIBUTING.md)

## Additional documentation

- [System design, installation and recovery](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/backend/RESEARCH_API.md) · [Photo storage](https://github.com/6arcia-Lui5/CPTS-421-423-Capstone-Repository/blob/aff249b/docs/image-storage.md)
- [Semester report index](Reports/CptS423_Report/README.md) · [All sprint folders](Sprints) · [Traceability reports](Reports/Traceability)
- [Sprint 5 report](Sprints/Sprint_5/sprint_5_report.md) · [Project report through Sprint 5](Sprints/Sprint_5/Project_Report_Sprint_5.pdf) · [Slides](Sprints/Sprint_5/Sprint_5_Presentation.pptx) · [Unlisted Sprint 5 video](https://youtu.be/_YbQyquv4zk)
- [Sprint 5 testing](Sprints/Sprint_5/Testing_Evidence.md) · [Contribution mapping](Sprints/Sprint_5/Commit_Traceability.md) · [Board snapshot](Sprints/Sprint_5/evidence/kanban-reconciled-2026-11-01.png) · [Client correspondence summary](Sprints/Sprint_5/Sprint_5_Report_Addendum.md)
- [Short catalog walkthrough](https://youtu.be/1ZpEK0dKiZY). Historical prototypes remain in `code`. Current development takes place in the application repository linked above.

## License

This documentation repository uses the [MIT license](LICENSE). Museum data, images, editions and model reference material retain their source-specific attribution and reuse terms.
