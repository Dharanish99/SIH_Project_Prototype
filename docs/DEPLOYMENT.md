# Demo deployment

The public SetuTrace demonstration uses a Vercel-hosted React application and a Render-hosted Node API. The browser calls the API through a same-origin Vercel proxy.

## Opening the demo

Open the [live prototype](https://setutrace-sih.vercel.app). It creates a simulated operator session automatically and opens the synthetic institution workspace. No judge code or account is required.

## Required settings

### Vercel

- Build command: `npm run build`
- Output directory: `dist`
- Set `RENDER_API_URL` to the Render service's HTTPS origin, without a path or trailing slash.

### Render

- Use the included `render.yaml` service definition and Node 24.
- Set `APP_ORIGINS` to the exact HTTPS origin of the Vercel app, without a trailing slash.
- `RENDER_EXTERNAL_HOSTNAME` supplies the service host check. `DATA_DIR` is configured as `/tmp/setutrace-data` for the free demonstration.

The free Render service can sleep when idle. Its temporary database and synthetic signing key can reset when the service restarts. This is expected for the demo.

## Public-demo boundaries

All student records, institution details, capacities, provider responses and issuer identities are fictional. Every visitor can create a simulated persona; persona selection is not authentication or proof of authority. Hosted viewers share one dataset, so edits and demo resets affect other viewers. Do not enter real student information. The app does not contact APAAR, government or institutional identity services.
