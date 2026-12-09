# SetuTrace project guide

[Hosted demo](https://setutrace-sih.vercel.app/) · [Local setup](../README.md#try-the-demo) · [Screenshot walkthrough](DEMO_SCRIPT.md)

SetuTrace gives an institution a traceable way to handle student-record corrections alongside its existing ERP. Follow the walkthrough for the fictional correction and verification journey. Both the hosted and local demos offer selectable demo personas. Hosted visitors share a fictional dataset. For a walkthrough with a fresh dataset, run the app locally.

- [Architecture](ARCHITECTURE.md) explains CSV staging, source revisions, snapshot supersession, and recipient-bound disclosure.
- [Validation history](VALIDATION.md) describes tested behavior and prototype boundaries. Run `npm run check` with Node 24.x to exercise the current checkout.
- [Team research repository](https://github.com/Dharanish99/SIH_APAAR_Student_Verification) documents the SIH submission context and supporting research. See [team attribution](../TEAM.md) for ownership.
