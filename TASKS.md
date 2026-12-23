# Tasks: Cato Maior Dolore

✅ done · 🔧 in progress · 📋 to do. The phases are described in [docs/SERVICE_PLAN.md](docs/SERVICE_PLAN.md) §9.

## Decisions and blockers
- ✅ Plan written: `docs/SERVICE_PLAN.md` (18 Dec 2026)
- ✅ Claude Code files: `CLAUDE.md`, `AGENTS.md`, `.claude/settings.json`, handoff, tasks, `.gitignore` entries
- 📋 Licence: permission from UHN or the authors, or retraining (blocks production)
- 📋 Baseline: option A (app sends both photos) or B (we store the aligned face, encrypted)
- 📋 What the app shows: estimate and change from baseline, no categories
- 📋 Regulation: MDR / EU AI Act classification, DPIA (team)

## D0: fixed-output tests
- 📋 Pin the current predictions on the original example frames, for both checkpoints
- 📋 Bundle the FAN, S3FD and checkpoint weights with SHA-256 hashes; no downloads
- 📋 Confirm which outputs are PSPI for the 7-output checkpoint; check whether there are facial-movement outputs (needed to check a neutral baseline)

## D1: engine
- 📋 State per request (fix the mixing of baselines between patients)
- 📋 Fix the crashes on no face and on several faces, the colour order and the typo; return reason codes
- 📋 Demo files moved to `legacy/`

## D2: photo intake
- 📋 Formats JPEG, PNG, HEIC/HEIF, WebP, AVIF, TIFF, BMP; EXIF orientation applied, then metadata removed; size and pixel limits
- 📋 Quality checks with reason codes for the app

## D3: service
- 📋 `POST /v1/assessments`, `POST /v1/images/check`, IAM (OIDC) authentication, rate limits
- 📋 No-retention controls and the test that proves it (NFR-02), audit, metrics

## D4: scale and release
- 📋 Load test: 100 simultaneous requests, 20 s or less each
- 📋 Container hardening, docs, DPIA inputs
