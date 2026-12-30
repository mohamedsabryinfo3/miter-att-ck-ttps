# MITRE ATT&CK SOC Hub — Corrected Arabic Learning Project

A self-contained Arabic RTL learning website for SOC analysts. The app is a static single-page project: no build step, npm install, database, login, or external API is required.

## Run locally

1. Extract the ZIP file.
2. Open `index.html` in a current version of Chrome, Edge, or Firefox.
3. Use the left navigation to open the tactic library, technique tree, Event ID library, SOC interview questions, and content-audit log.

Most learning features work offline. Arabic text-to-speech uses the browser's speech synthesis voices; availability and voice quality depend on the operating system and browser. Clipboard access may require HTTPS or localhost in some browsers.

## Deploy to Vercel

Import this folder as a static project or deploy it with the Vercel CLI. The included `vercel.json` routes clean URLs to `index.html`.

## Included content

- All 15 MITRE ATT&CK Enterprise tactics.
- 40 curated tactic-to-technique associations, representing 39 unique core technique IDs. `T1053` is intentionally referenced under both Execution and Persistence because it can support both tactical goals.
- 66 selected core sub-technique IDs, plus separately labelled supplemental references: `T1134.003`, `T1134.004`, `T1134.005`, `T1098.007`, `T1484.002`, and `T1548.003` (Linux/macOS scope is explicitly noted for the latter).
- A searchable library of 62 unique Windows Security, Sysmon, PowerShell, Defender, firewall, and related log records. Each record shows its source, provider, channel, useful fields, audit/configuration requirements, and evidence limitations.
- Search, tactic and technique pages, a tactic/technique/sub-technique tree, SOC interview practice, browser-based Arabic narration, and a content quality-audit page.

## Content boundary

This is a curated SOC learning reference, not a complete copy of the Enterprise ATT&CK matrix and not a replacement for vendor documentation. Event IDs are possible data sources, not one-to-one proof of a technique. Validate audit policies, SACLs, provider/channel names, retention, Sysmon configuration, and current ATT&CK metadata in the actual environment before operational use.

See `CONTENT-AUDIT.md` for corrections and `REFERENCES.md` for official references.
