# Wavey documentation instructions

## About this project

- This is the official documentation site for **Wavey** (`wavey.ai`), built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter.
- Navigation and site settings live in `docs.json`.

## Terminology

- Use **Wavey** as the brand name.
- Use **record** or **pressing** for a playable Bitneedle picture record (`single45`, `single45vintage`, `ten`, `lp`).
- Use **deck** for the turntable player powered by `record-player` (`ScratchAcousticDsp`).
- Use **Beatmaker** for the playable record-sampling MPC instrument (`/beatmaker`).
- Use **Promo** for the one-shot promo film and soundtrack studio (`/promo`).
- Use **Mastering** for the deterministic offline mastering pipeline (`/master`).
- Use **Stems** for 4-stem HTDemucs separation (`drums`, `bass`, `other`, `vocals`).
- Use **Studio** for live remote DAW monitoring (`/studio`).
- Use **Darkroom** for RAW/image development, covers, posters, and record labels (`/art`).
- Use **Drop** for signed, numbered editions and releases (`/drop`).

## Style rules

- Explain the craft, physics, and engineering depth of Wavey on its own merits.
- Never compare Wavey to other products, companies, or third-party platforms.
- Use active voice and second person ("you").
- Keep sentences concise — one clear idea per sentence.
- Use sentence case for headings.
- Bold UI elements: click **Play**, tap **Split stems**.
- Use inline code formatting for file names, routes, DSP types, commands, and constants.

## Content boundaries

- Document user-facing instruments, audio pipelines, format specifications, and public engineering architecture.
- Do not document internal credentials, deployment secrets, admin metrics routes, or unshipped internal experiments.
