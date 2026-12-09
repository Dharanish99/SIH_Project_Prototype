# SetuTrace

SetuTrace is a Smart India Hackathon 2026 prototype for explaining how student records and reporting totals change. It sits alongside an institution's ERP. Staff can import an export, inspect evidence, record why a correction was made, and freeze the exact records used in a report. Students can share selected fields with a named verifier through a time-limited permission.

**SIH26263 · CodeRed Dominators · Synthetic student data**

[Hosted demo](https://setutrace-sih.vercel.app/) · [Screenshot walkthrough](docs/DEMO_SCRIPT.md) · [Architecture](docs/ARCHITECTURE.md) · [Research and design](https://github.com/Dharanish99/SIH_APAAR_Student_Verification)

![SetuTrace dashboard showing a synthetic CSE capacity finding and the source revision behind it](docs/screenshots/institution-overview.png)

## Try the demo

The hosted demo opens directly to the synthetic institution workspace. Use the [screenshot walkthrough](docs/DEMO_SCRIPT.md) for a self-guided tour, or start the local app with Node 24.x and npm.

```sh
git clone https://github.com/Dharanish99/SIH_Project_Prototype.git
cd SIH_Project_Prototype
npm ci
npm run build
npm start
```

Open [localhost:4871](http://127.0.0.1:4871). On Windows, `START_DEMO.cmd` installs missing dependencies, builds, and starts the app. For development, run `npm run dev` and open [localhost:5178](http://127.0.0.1:5178). See [.env.example](.env.example) for optional settings and [deployment](docs/DEPLOYMENT.md) for the hosted setup.

## Follow one correction

The fictional Aster Institute starts with **7 CSE records for 6 demo seats**. Meera's linked account evidence is present, while the ERP export lists CSE and her fictional admission letter says ECE. The student opens a case. An institution operator accepts the source correction with a reason. CSE moves to **6/6**, Meera becomes revision 2, and revision 1 stays in the record history.

| Workflow | What the prototype does |
|---|---|
| Import | Previews new, changed, and unchanged rows. Commits atomically, rejects stale source versions, and returns the original receipt on replay. |
| Review | Shows the institution's claim, simulated account evidence, policy context, and the current source revision. A finding sends the record to human review. |
| Approve | Freezes the exact rows, revisions, rule pack, and disclosed findings with a digest. A source change supersedes earlier approval. |
| Share and verify | Checks the intended recipient, current permission, expiry, source revision, snapshot, and Ed25519 signature before returning permitted fields. Withdrawal blocks later retrieval.

## Engineering and validation

The app uses React, TypeScript, and Vite. Express handles the API and workflow checks. Node 24's SQLite module stores source revisions, cases, snapshots, and audit events.

| Path | Responsibility |
|---|---|
| [src/](src/) and [shared/](shared/) | Demo interface and shared contracts |
| [server/app.ts](server/app.ts) and [server/database.ts](server/database.ts) | Role-scoped workflows, transactions, and schema guards |
| [server/imports.ts](server/imports.ts), [server/signing.ts](server/signing.ts), and [server/audit.ts](server/audit.ts) | CSV staging, signed assertions, and audit-chain checks |
| [tests/](tests/) and [CI](.github/workflows/ci.yml) | TypeScript build and HTTP, SQLite, and proxy behavior checks |
| [vercel.json](vercel.json) and [render.yaml](render.yaml) | Deployment configuration |

Run `npm run check` for the build and regression suite. See [validation history](docs/VALIDATION.md), [security boundaries](SECURITY.md), and [team attribution](TEAM.md).

All students, identities, provider responses, seat limits, and approvals in the demo are fictional. The prototype uses a synthetic issuer and simulated sign-in. A live pilot would require authorized provider access, institutional identity, approved policy rules, and operational validation.
