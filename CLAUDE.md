# Cato Maior Dolore (AI Pain Detect): instructions for Claude Code

**Start here:**
- [docs/SERVICE_PLAN.md](docs/SERVICE_PLAN.md): the design and the reasons for each choice.
- [docs/AGENT_HANDOFF.md](docs/AGENT_HANDOFF.md): current state and where to continue.
- [TASKS.md](TASKS.md): status (✅ done, 🔧 in progress, 📋 to do).

`HANDOVER_EN.md` and `HANDOVER_IT.md` are the previous developer's handover (May 2026). Use them only as history. Two parts are wrong:
- "PSPI" is not "Pictorial Scale of Pain Intensity". It stands for Prkachin–Solomon Pain Intensity, a score from 0 to 16.
- Its pain bands have no source.

## What this service is

**Input:** two face photos of a patient from the Cato Maior mobile app, a neutral baseline and a current one, in any format and size.

**Output:** a PSPI estimate, the change from the baseline, and the AI disclaimer.

**Flow:** synchronous, at most 20 s per request. No photo is kept anywhere.

**Specs:**
- *SRS Amir* v2 (`~/Downloads/SRS Amir.docx`): its diagram and the NFRs;
- `documents/Specifiche App Terapia Dolore.txt`: FN-06, FN-07 and the NF requirements.

**Status:** research code plus demo back ends; the service is not built yet. Work starts after Cato Maior Document.

## Rules (always)

1. **Photos never touch storage.** They are never written to disk, database, logs, queues, error reports or test snapshots; they stay in memory.
   - The only test photos allowed are `example_frames/example-reference-frame.png` and `example-target-frame.png`, from the original research repository, plus consented photos listed in the docs.
2. **Patient identity:** only a pseudonym, never a name or codice fiscale.
3. **Licence:** the code is under UHN's academic, non-commercial licence (`LICENSE`).
   - Never describe it as cleared for commercial use.
   - Keep the licence file and the attribution.
4. **Preprocessing stays as in training:** FAN alignment, 160×160, greyscale, CLAHE. Any change must leave the fixed-output tests unchanged.
5. **No pain categories** derived from PSPI unless a published source defines them, and that source is cited.
6. **Weights are bundled** in the image (FAN, S3FD, checkpoints) with pinned SHA-256 hashes. Nothing is downloaded at run time.
7. **Do not commit** `venv/`, new photos, or new large weights without asking.
8. **Never modify LexiCare** (`/home/amir/Documents/Projects/LexiCare_new`). Copy from it instead.
9. **No cloud.**
10. **Secrets:** never print or log a secret value.
11. **No AI model names** in text meant for users. The model name and version appear only in the result metadata (NFR-16).
12. **Ask the user first** before:
    - committing, pushing or deploying;
    - deleting files or data;
    - changing credentials;
    - making a fundamental change to the design.
13. **After every work session**, update `docs/AGENT_HANDOFF.md` and `TASKS.md`.

## Conventions

- **Stack:** Python 3.11, PyTorch, FastAPI.
- **New code** goes in `src/cmdolore/`. The research files stay where they are until phase D0, then move to `legacy/`.
- **Language:** code, comments and docs in English; messages for users in Italian.
- **Tests:** pytest, with no network. Every bug fix comes with a test.

## Commands (current research code)

Run from this folder, because the paths are relative:

```bash
venv/bin/python test.py               # PSPI on example frames, UNBC + UofR checkpoint (40 outputs)
venv/bin/python test.py -unbc_only    # UNBC-only checkpoint (7 outputs)
```

The service commands are added in D3.
