# Cato Maior Dolore (AI Pain Detect): service plan

Version 0.1, 18 Dec 2026. Status: **plan; work starts after Cato Maior Document.** The existing files in this folder stay as they are until phase D0.

## 1. Purpose

The Cato Maior mobile app sends two photos of a patient's face:
- a **baseline**, with a neutral expression;
- a **current** photo.

The photos can arrive in any format and size. The service:
1. normalises them;
2. checks they are usable;
3. runs the pretrained pairwise model in this folder;
4. answers the app with the estimate and the AI disclaimer.

The call is synchronous: the app waits, for at most 20 s (REQ-NF-02 of *Specifiche App Terapia Dolore*). **No photo is kept anywhere** (SRS NFR-02).

## 2. What is in this folder (checked on 18 Dec 2026)

**Model:**
- a pairwise CNN (`ConvNetOrdinalLateFusion`) from Rezaei et al., *Unobtrusive Pain Monitoring in Older Adults with Dementia using Pairwise and Contrastive Training* (IEEE);
- both faces are aligned with the 68 FAN landmarks (S3FD face detector), then reduced to 160×160 greyscale with CLAHE;
- the output is a **PSPI** estimate.

**Weights:**
- two checkpoints: UNBC + University of Regina dementia data (40 outputs, recommended by the handover) and UNBC only (7 outputs);
- the FAN weights are in `pretrained/`;
- the S3FD weights exist only in `~/.cache/torch`, so they must be included in the image.

**Not reusable:** the demo APIs (`clinical_backend.py`, `simple_backend.py`), the SQLite stub and the HTML pages. They have no authentication, CORS is open to `*`, and photos are stored as BLOBs.

**Bugs that change results:**
1. **One patient's baseline can be used for another.** `PainDetector.ref_frames` is a list on a shared object. Baselines pile up across requests, so a later prediction is averaged over other patients' baselines. The fix is to keep state per request only.
2. **Crashes instead of clear errors.** In `prep_image`, with more than one face the `ValueError` is created but never raised, and the code then fails with `UnboundLocalError`. With no face, `len(None)` raises `TypeError`. Both should return a clear reason.
3. **Colour order.** The greyscale weights assume BGR, but callers mix RGB and BGR; `verify_*` flips the channels with `np.flip`. A test must pin the order.
4. **Typo.** The method is spelt `verify_refenerece_image`, but the backend calls `verify_reference_image`, which raises `AttributeError`.
5. **Unclear outputs.** The code averages the last 3 outputs (dementia, healthy and UNBC heads). This needs checking for the 7-output checkpoint.

## 3. Blockers for production (not for development)

1. **Licence.**
   - `LICENSE` (UHN) allows the code "strictly for academic and non-commercial research purposes".
   - The checkpoints were trained on UNBC-McMaster and University of Regina data, whose terms are also research-only (to be verified).
   - Using it in Cato Maior needs written permission from UHN or the authors, or a model retrained on data we are licensed to use. **Decision for the team or legal adviser.**
2. **What the number means.**
   - PSPI (Prkachin–Solomon Pain Intensity) is a score from 0 to 16 based on facial muscle movements. It is not NRS, VAS or PAINAD.
   - The pain bands in `HANDOVER_EN.md` ("0–1 no pain" up to "10+") have no cited source, so they will not be shown.
   - The output will be: the estimate, the change from the baseline, and the disclaimer. A category is added only from a published validation.
3. **Regulation (NFR-17 is empty).**
   - A pain score used for care decisions is probably medical-device software under the MDR (rule 11), and high-risk under the EU AI Act.
   - Face photos used to assess pain are health data (GDPR art. 9).
   - So we need a DPIA (NFR-06), consent, and a CE-marking route decided by the team.
4. **Baseline storage: three sources disagree.**

| Option | Source | What we keep | Notes |
|---|---|---|---|
| **A.** The app sends both photos every time | your description | nothing | The simplest option and the best for privacy. The app keeps the baseline photo, encrypted, on the phone. |
| **B.** We keep the baseline "parameters" | SRS v2 (diagram) | the aligned face, encrypted | For this model the parameters are the aligned 160×160 face, or its first-layer features. That is still a recognisable face, so it needs the same protection as a photo. |
| **C.** We keep the baseline photo in the DMS | *Specifiche App* FN-06 (Jan 2026) | the encrypted photo | Replaced by SRS v2 |

**Recommendation:** option A in v1, so nothing is stored and NFR-02 and NFR-03 are met by design. Option B only in v2, and only if the app cannot keep the photo.

## 4. Photo intake: any format, any size

1. **Limits first.** At most 15 MB per file and 40 MP once decoded (protection against decompression bombs), and 2 photos per request.
2. **Real type** from the magic bytes:
   - accepted: JPEG, PNG, HEIC/HEIF (the iPhone default), WebP, AVIF, TIFF, BMP;
   - for animated images, only the first frame is used;
   - anything else gets `415` with the reason.
3. **Decoding in memory** (Pillow + pillow-heif):
   - apply the EXIF orientation first, because phones store rotation there and a sideways face is not detected;
   - then drop all metadata (GPS, device).
4. **Normalisation:**
   - ICC profiles, CMYK, 16-bit, alpha and greyscale all become 8-bit sRGB;
   - the long side is reduced to at most 1,280 px (area resampling);
   - no image is enlarged more than 2×.
5. **Quality checks.** Each failure returns a code that the app turns into an instruction ("avvicinati", "luce insufficiente"; REQ-NF-04):
   - `NO_FACE`, `MULTIPLE_FACES`;
   - `FACE_TOO_SMALL` (face narrower than 120 px);
   - `NOT_FRONTAL` (yaw, pitch or roll above about 20°, computed from the landmarks);
   - `BLURRY` (Laplacian variance);
   - `TOO_DARK`, `TOO_BRIGHT`;
   - `OCCLUDED` (eyes or mouth not visible).
6. **The model's own alignment then runs unchanged:** FAN → similarity transform + piecewise affine → 160×160 → CLAHE. Changing it would invalidate the training.

The thresholds are set on `example_frames` plus a small set of consented photos, and every value is documented.

**Open points:**
- **Neutral baseline.** Checking that the baseline is truly neutral (SRS phase 1) needs an expression model. The 40-output checkpoint may already have facial-movement outputs, to be checked in D0. Otherwise the app asks the user to confirm.
- **Same person in both photos.** A face-matching check would catch swapped photos, but it is biometric identification. To be decided with the DPO; off by default.

## 5. API

| Call | Effect |
|---|---|
| `POST /v1/assessments` | Multipart request: `baseline`, `current`, `patient_pseudonym`, app version. Returns `200 {pspi, delta_vs_baseline, quality{baseline,current}, model{name, version, checkpoint_sha256}, disclaimer, status:"non validata", request_id}`. Errors: `422` with reason codes, `429`, `503` with `Retry-After`. |
| `POST /v1/images/check` | One photo in, quality codes out. Used to guide the baseline capture (SRS phase 1). |
| `POST/DELETE /v1/baselines/{pseudonym}` | Option B only |
| `/health`, `/ready`, `/metrics` | Internal network only |

**Authentication (NFR-08):**
- an OIDC token from the platform's IAM;
- we check the issuer, audience, expiry, and the signature against the JWKS, plus the pain-assessment scope;
- the patient is identified only by a pseudonym, never by name or codice fiscale (NFR-01).

**Rate limits:** 10 requests/min per patient (NFR-10), plus a limit per user.

## 6. How we guarantee that no photo is kept (NFR-02)

- Photos stay in process memory. There are no temporary files; if a library insists on one, it goes on tmpfs.
- nginx: `proxy_request_buffering off`, with `client_body_buffer_size` at least as large as the maximum body. The body then never reaches `client_body_temp` on disk.
- Logs, traces and error reports never contain request bodies. Core dumps are disabled, and the host has no swap, or only encrypted swap.
- An automatic test sends a request, then searches the container file system, database and logs for the bytes and hash of the photo.

## 7. Architecture and scale

**Components:**
- one FastAPI service with a pool of GPU inference workers;
- the models load once per process, and all other state is per request;
- Redis for rate limits;
- Postgres only for audit and for option B.

**Target** (REQ-NF-02): at most 20 s per assessment, with 100 simultaneous requests.
- Reference speed: about 9 photos/s on an RTX 2080 Ti for detection plus model (readme). There are two photos per request, and FAN takes most of the time.
- Approach: batch the FAN and model calls, keep a bounded queue, and answer `503` beyond capacity.
- Measure on our RTX 4080 SUPER, then add GPU replicas as needed.

**Container:**
- FAN, S3FD and checkpoint weights are included, with pinned SHA-256 hashes, and nothing is downloaded at run time;
- non-root user and read-only file system.

## 8. What is reused

- **From this folder:**
  - `pain_detector.py` (refactored), `models/comparative_model.py`, `face_alignment/`, `standard_face_68.npy`, `checkpoints/`, `pretrained/`;
  - the demo files move to `legacy/` (kept, not deployed).
- **From Cato Maior Document / LexiCare:** the audit chain, rate limits, logging rules, and the pattern for running tests in an isolated container.

## 9. Phases

| Phase | Delivers |
|---|---|
| D0 | Fixed-output tests on `example_frames` with both checkpoints, written before any change. Weights included in the image. The outputs question (bug 5) answered. |
| D1 | Engine refactored: state per request, bugs 1–4 fixed, reason codes. The D0 tests give identical results. |
| D2 | Photo intake (§4) and quality checks, with test files in every format, size and orientation. |
| D3 | Service: API, IAM authentication, rate limits, no-retention controls and their test, audit, metrics. |
| D4 | Load test (100 simultaneous requests, ≤ 20 s), container hardening, docs, DPIA inputs. |
| (B) | Option B only: encrypted baseline store in a separate database, deleted when consent is withdrawn. |

## 10. Decisions

| # | Question | Recommendation |
|---|---|---|
| 1 | Licence path (blocks production) | Ask UHN or the authors for permission now, in parallel with development. |
| 2 | Baseline: option A or B | A |
| 3 | What the app shows | The estimate and the change from the baseline with the disclaimer. No categories until clinically validated. |
