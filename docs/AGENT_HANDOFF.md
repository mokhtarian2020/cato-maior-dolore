# Agent handoff: Cato Maior Dolore

The current state, for the next session. Update it at the end of every session.

## State (18 Dec 2026)

- **Phase:** planning. The service is not built, and work starts after Cato Maior Document.
- **Design:** [SERVICE_PLAN.md](SERVICE_PLAN.md), version 0.1, waiting for approval.
- **Claude Code files added:** `CLAUDE.md`, `AGENTS.md`, `.claude/settings.json`, this file, `TASKS.md`. The `.gitignore` gained secret files and Claude's personal settings. Nothing is committed.
- **Git:** the repository already existed, with the research history plus the previous developer's commits. `documents/Tesi_Magistrale.pdf` shows as deleted in the working tree. That deletion was not made by us; ask the user before committing it.

## What is in the folder

- **Research code** from Rezaei et al. (pairwise CNN, PSPI output): `pain_detector.py`, `models/`, `face_alignment/`, `standard_face_68.npy`.
- **Checkpoints:** `checkpoints/…/model_epoch4.pt` (UNBC + UofR, 40 outputs) and `model_epoch13.pt` (UNBC only, 7 outputs).
- **FAN weights:** `pretrained/2DFAN4-11f355bf06.pth.tar`.
- **S3FD weights:** only in `~/.cache/torch/hub/checkpoints/s3fd-619a316812.pth`; they must be bundled.
- **Demo files** that will not be deployed: `clinical_backend.py`, `simple_backend.py`, `frontend*`, `database/` (SQLite stub), `reports/`.
- **Example photos:**
  - `example-reference-frame.png` and `example-target-frame.png` come from the original repository.
  - `1.png`, `2.png`, `3.png`, `reference.jpg` and `target.jpg` were added later, and where they came from is unknown. Check consent before using them as test files.

## Bugs found in the code (not yet fixed)

1. **Baselines mix between patients.** `ref_frames` piles up on a shared object, so one patient's prediction is averaged over other patients' baselines.
2. **Crashes instead of clear errors.** In `prep_image`, more than one face → the `ValueError` is never raised and the code fails with `UnboundLocalError`. No face → `TypeError`.
3. **Colour order.** It is mixed between RGB and BGR.
4. **Typo.** `verify_refenerece_image` is called as `verify_reference_image`.
5. **Unclear outputs.** It is not confirmed which outputs are PSPI for the 7-output checkpoint.

## Blockers for production (SERVICE_PLAN §3)

- **Licence:** the code is UHN academic/non-commercial, and the training data is likely research-only.
- **Regulation:** MDR, the EU AI Act, and a DPIA.
- **Meaning of the number:** PSPI is not NRS or PAINAD.
- **Baseline storage:** option A or B, still to be decided.

## Where to continue

Phase D0 in [TASKS.md](../TASKS.md): tests with fixed outputs, written before any code change.

## Session log

- **18 Dec 2026:** read the code, the specs and the SRS; wrote SERVICE_PLAN.md and the Claude Code files. No code changes.
