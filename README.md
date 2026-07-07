# PA BioChain Conference Demo

Static, offline-ready conference exhibit for PA BioChain.

## What This Is

This repo contains a single-page, iPad-first technical demo for explaining the PA BioChain workflow:

- guided pipeline tour
- interactive output and evidence cards
- real code-snippet popups
- Pure Advance visual system
- Home Screen/PWA support
- service-worker offline caching

The demo uses representative embedded evidence and does not run BLAST, HMMER, Prodigal, or wet-lab validation live.

## Local Preview

Open `index.html` directly, or serve the folder with any static server.

```bash
npx serve .
```

## Vercel Deployment

Import this repository into Vercel as a static project.

- Framework preset: Other
- Build command: none
- Output directory: root

After deployment, open the production URL on iPad Safari and use Share -> Add to Home Screen.

## Offline Test

1. Load the deployed Vercel URL once while online.
2. Add it to the iPad Home Screen.
3. Open it from the Home Screen once while online.
4. Enable airplane mode.
5. Relaunch from the Home Screen and confirm the exhibit loads.

## Evidence Boundary

A sequence match creates a hypothesis; only assay data validates biological activity.
