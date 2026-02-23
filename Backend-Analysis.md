# Thermogram Digitization — Backend Summary (Short & Clear)

> **Project:** Kandilli Observatory Historical Thermogram Digitization  
> **Goal:** Convert scanned thermogram charts into a clean **(datetime, temperature °C)** time-series.  
> **What we have so far:** A pipeline idea + backend architecture draft to show the advisor.

---

## 1) Dataset Snapshot

- **1,682 scanned TIFFs** (~665 MB), **1940–1990** (9 sampled years)
- **3 chart formats:**
  - **4-day charts** (mostly 1940–1965)
  - **Weekly charts** (1940, 1970)
  - **Daily charts** (1980, 1990)
- Folder structure already indicates **year / format / month**, so **format detection can be rule-based**.

---

## 2) Key Observation (The Hard Part)

- The temperature curve is **extremely thin**: roughly **0.1–0.5% of pixels**.
- The background grid is dominant and the curve crosses grid lines constantly → **curve extraction is the main technical risk**.
- Extra difficulty:
  - **Two curves** on some early (4-day) charts (dark + purple)
  - Handwritten notes and aging/stains
  - 1980 has two “sources” (**TERMOGRAM_1** orange grid vs **TERMOGRAM_2** green grid)

---

## 3) Processing Pipeline (6 Stages)

### Stage 1 — Preprocess (normalize image)
Deskew → crop borders → normalize contrast/colors → denoise  
**Output:** cleaned image aligned for analysis.

### Stage 2 — Grid + Axis Calibration (build coordinate mapping)
Detect grid + read ticks/labels (OCR if needed) to learn:
- `pixel_x → time`
- `pixel_y → temperature (°C)`

**Output:** transformation that maps pixels to real values.

### Stage 3 — Curve Segmentation (extract curve mask)
We consider 3 options:

- **A) Classical CV baseline** (threshold + grid removal + morphology)  
  Fast, no training, but struggles at grid intersections.
- **B) Deep segmentation (U-Net / DeepLab)**  
  Best accuracy, needs annotation + training.
- **C) Hybrid (recommended)**  
  Use classical CV to remove grid + a small U-Net to “fix” intersections → good accuracy with less labeling.

**Output:** binary mask(s) for curve(s).

### Stage 4 — Digitization (curve → ordered time-series)
Skeletonize the curve mask → trace left-to-right → sample at fixed intervals  
**Output:** `(datetime, temp_c)` points.

### Stage 5 — Validation + Confidence Scoring
Detect suspicious jumps, impossible ranges, missing segments.  
Assign **confidence scores** to prioritize manual review.

### Stage 6 — Human Review + Export
Show overlay (curve on original), allow corrections, export CSV/JSON.

---

## 4) Recommended Model Choices (Practical)

- **Curve extraction:** **Hybrid CV + lightweight U-Net**
- **OCR:** **EasyOCR** for printed axis labels; handwriting OCR is optional / later
- **Format detection:** folder-path rules (already encoded)

---

## 5) Backend Architecture (Simple, Scalable)

- **API:** FastAPI (REST + optional WebSocket updates)
- **Async processing:** Celery + Redis (image processing is heavy)
- **DB:** PostgreSQL (TimescaleDB optional if time-series queries become heavy)
- **Storage:** local disk or MinIO (S3-compatible) for TIFFs + overlays
- **Workers:** run pipeline stages 1–5, store results, mark charts for review if confidence is low

**Flow:** Upload → enqueue job → process → store points + overlay → review/correct → approve → export.

---

## 6) Minimal Data Model

- **Chart**: filename, date, format, status, overall_confidence, paths (original/overlay)
- **DataPoint**: chart_id, datetime, temperature_c, confidence, corrected flag
- **Logs (optional)**: stage durations, parameters, errors
- **Corrections (optional)**: what changed, who changed, when

**Status:** `pending → processing → (auto_approved | review | failed) → approved`

---

## 7) Open Questions (Advisor Discussion)

1. **Two curves in early charts:** what do they represent? extract one or both?
2. **1980 TERMOGRAM_1 vs TERMOGRAM_2:** duplicate instruments or different signals?
3. **Sampling rate:** 10 min vs 30 min vs 1 hour (trade-off: detail vs storage/review effort)
4. **Auto-approve threshold:** at what confidence do we skip manual review?
5. **Where will it run:** local vs lab server vs cloud (GPU availability affects ML choice)

---

## What we’ll say tomorrow (one-liner)
“We designed a 6-stage pipeline: preprocess → calibrate axes → segment the curve (hybrid CV + small U-Net) → digitize to time-series → validate with confidence scoring → human review + export, with a FastAPI + Celery + Postgres backend to process batches reliably.”