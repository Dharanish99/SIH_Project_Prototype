# SetuTrace
A synthetic student-record verification prototype for institutions that need to inspect, correct and share evidence about a record after an import. React and Vite provide the browser UI. Express, Node 24 and SQLite own the workflow and audit data.
## Demonstration
1. Open the [live prototype](https://setutrace-sih.vercel.app) or run the local app at http://127.0.0.1:4871. It opens directly in a simulated operator session with fictional data.
2. Preview a synthetic CSV import and inspect errors and duplicates before commit.
3. Correct a seeded record, review its versions, and generate a snapshot. Inspect the evidence shared through an expiring assertion and how revocation affects access.
4. Repeat with another demo role to compare access boundaries.
All hosted viewers share one synthetic dataset. Changes and reset actions can affect other viewers; never enter real student information.
## Setup and checks
Use Node 24.x. From the root run `npm ci` and `npm run check`. Start the built app with `npm start`. On Windows, `START_DEMO.cmd` bootstraps the bundled demo.
## Evidence and limits
- [Workflow](../server/app.ts), [database](../server/database.ts) and [local signing](../server/signing.ts).
- [Architecture](ARCHITECTURE.md), [walkthrough](DEMO_SCRIPT.md), [validation](VALIDATION.md) and [team roles](../TEAM.md).
- The audited synthetic flow built successfully and passed all 23 tests. Institutional identity, operational recovery and student-data handling require separate validation before a live pilot. The identity provider and records in the demo are fictional.
