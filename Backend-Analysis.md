# Backend Technical Analysis — Thermogram Digitization Pipeline

> **Project:** Kandilli Observatory Historical Thermogram Digitization  
> **Scope:** Backend architecture, image processing stages, model selection, and data flow  
> **Last updated:** February 2026

---

## Table of Contents

1. [Dataset Overview](#1-dataset-overview)
2. [Image Characteristics and Visual Analysis](#2-image-characteristics-and-visual-analysis)
3. [Image Processing Pipeline — 6 Stages](#3-image-processing-pipeline--6-stages)
4. [Model Comparison and Selection](#4-model-comparison-and-selection)
5. [Backend Architecture](#5-backend-architecture)
6. [API Design](#6-api-design)
7. [Data Model](#7-data-model)
8. [Implementation Phases](#8-implementation-phases)
9. [Open Technical Questions](#9-open-technical-questions)

---

## 1. Dataset Overview

The archive contains **1,682 scanned TIFF images** (~665 MB total) from Kandilli Observatory, spanning **1940–1990** across nine sampled years. Three distinct chart formats exist, reflecting the evolution of recording instruments over five decades.

### 1.1 Format Distribution

| Format | Turkish Name | Years | Files per Year | Total Files |
|--------|-------------|-------|---------------|-------------|
| 4-Day | 4 Günlük | 1940, 1945, 1950, 1955, 1960, 1965 | 83–92 | ~540 |
| Weekly | Haftalık | 1940, 1970 | 53 | ~106 |
| Daily | Günlük | 1980, 1990 | 365–671 | ~1,036 |

### 1.2 Directory Structure

```
Data/TERMOGRAM-1_ORNEK_DATA/
├── 1940/
│   ├── 4 GÜNLÜK/          ← 4-day interval charts
│   │   ├── OCAK/          ← January (Turkish month names)
│   │   │   ├── 1940_OCAK-01.tif
│   │   │   ├── 1940_OCAK-05.tif
│   │   │   └── ...
│   │   ├── ŞUBAT/
│   │   └── ... (12 months)
│   └── HAFTALIK/           ← Weekly charts
│       └── ... (12 months)
├── 1945/ ... 1965/
│   └── 4 GÜNLÜK/
├── 1970/
│   └── HAFTALIK/
├── 1980/
│   └── GÜNLÜK/             ← Daily charts
│       ├── AĞUSTOS/
│       │   ├── TERMOGRAM_1/   ← Instrument source 1 (orange paper)
│       │   └── TERMOGRAM_2/   ← Instrument source 2 (green paper)
│       └── ...
└── 1990/
    └── GÜNLÜK/
```

### 1.3 File Naming Convention

**Pattern:** `YYYY_AY-GG.tif`  
- `YYYY` — Year  
- `AY` — Turkish month name (OCAK, ŞUBAT, MART, NİSAN, MAYIS, HAZİRAN, TEMMUZ, AĞUSTOS, EYLÜL, EKİM, KASIM, ARALIK)  
- `GG` — Day of month (zero-padded)

**Examples:**
- `1940_AĞUSTOS-04.tif` — 4 August 1940
- `1980_MAYIS-22.tif` — 22 May 1980
- `1990_OCAK-15.tif` — 15 January 1990

---

## 2. Image Characteristics and Visual Analysis

### 2.1 Technical Properties (all formats)

| Property | Value |
|----------|-------|
| File format | TIFF (JPEG compression) |
| Color mode | RGB |
| Resolution | 300 DPI |
| Width range | 3,559–3,671 px |
| Height range | 1,065–1,492 px |
| Avg. file size | ~400 KB |

### 2.2 Chart Format Details

#### 4-Day Charts (4 Günlük) — 1940–1965

```
┌──────────────────────────────────────────────────────────┐
│  4.8.40       5.8.40  (23.5)(23.8)  6.8.40   7.8.40     │  ← Handwritten dates
│  16 20 24 4  8  16 20 24 4  8  16 20 24 4  8  16 20 24  │  ← Hour axis (top)
│ 30 ─────────────────────────────────────────────────── 30│
│ 20 ═══╗══════╦═══════╦══════╦═══════════════════════ 20  │  ← Purple curve
│       ╚══╗  ╔╝       ║      ║                            │
│ 10 ──────╬──╬────────╬──────╬──────────────────────── 10 │
│          ╚══╝        ║   ┌──╨──┐                         │
│  0 ──────────────────╬───│14.5 │─────────────────────  0 │  ← Circled mean temp
│                      ║   └─────┘                         │
│-10 ──────────────────────────────────────────────── -10  │
│  "A METTRE SOUS L'AUTRE EXTRÉMITÉ"        French margin  │
└──────────────────────────────────────────────────────────┘
```

- **X-axis:** 4 consecutive days, each divided into hours (typically 16→8 or similar cycle)
- **Y-axis:** Temperature in °C, range approximately −20 to +30, major gridlines every 10°
- **Grid:** Orange/red lines on cream/aged paper
- **Curves:** TWO traces visible — a dark black/blue ink curve and a purple/violet curve (possibly dry-bulb and wet-bulb temperature)
- **Annotations:** Handwritten dates at top, circled daily mean temperatures (e.g., 14.5, 14.8), correction arrows, observer notes
- **Margin text:** French ("A METTRE SOUS L'AUTRE EXTRÉMITÉ", "CETTE PARTIE BLANCHE DOIT ÊTRE PLACÉE SOUS LA LAME RESSORT")
- **Physical artifacts:** Chart drum mounting hole (black dot, left edge)

#### Weekly Charts (Haftalık) — 1940, 1970

```
┌──────────────────────────────────────────────────────────┐
│  Montag  Dienstag  Mittwoch  Donnerstag  Freitag  ...   │  ← Day names (German/French)
│  4 6 8 10 XII 2 4 6 8 10 M  4 6 8 10 XII 2 ...         │  ← Hour divisions per day
│ 40 ─────────────────────────────────────────────────  40 │
│ 30 ═════╗═══════════╦══════════════════╦════════════  30 │
│ 20 ─────╬───────────╬──────────────────╬────────────  20 │
│ 10 ─────╚═══════════╝──────────────────╚────────────  10 │
│  0 ─────────────────────────────────────────────────   0 │
│-10 ─────────────────────────────────────────────────  -10│
│-20 ─────────────────────────────────────────────────  -20│
│  R. Fuess, Berlin-Steglitz.     "Temperatur in Centigrad"│
└──────────────────────────────────────────────────────────┘
```

- **X-axis:** 7 days, each subdivided into hours (4, 6, 8, 10, XII, 2, 4, 6, 8, 10, M)
- **Y-axis:** Temperature −20 to +40°C
- **Day labels change by era:**
  - 1940: German (Montag, Dienstag, Mittwoch, Donnerstag, Freitag, Sonnabend, Sonntag)
  - 1970: French (Lundi, Mardi, Mercredi, Jeudi, Vendredi, Samedi) with handwritten Turkish date annotations
- **Manufacturer:** R. Fuess, Berlin-Steglitz (printed on chart paper)
- **Instrument notes:** "Aufgelegt am... Uhr / Abgenommen am... Uhr" (placed on / removed on — in German)

#### Daily Charts (Günlük) — 1980, 1990

```
┌──────────────────────────────────────────────────────────┐
│   7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24  │
│                         1  2  3  4  5  6  7  8           │  ← 24-hour axis
│ 50 ─────────────────────────────────────────────────  50 │
│ 40 ─────────────────────────────────────────────────  40 │
│ 30 ═══════════════╗═════════════════════════════════  30 │
│ 20 ═══════════════╚═══════════════╗═════════════════  20 │
│ 10 ───────────────────────────────╚═════════════════  10 │
│  0 ─────────────────────────────────────────────────   0 │
│-10 ─────────────────────────────────────────────────  -10│
│-20 ─────────────────────────────────────────────────  -20│
│  Blatt Nr. 110-2 g            "Temperatur in Centigrad"  │
└──────────────────────────────────────────────────────────┘
```

- **X-axis:** 24-hour cycle (7:00 → 7:00 next day, or 10:00 → 10:00)
- **Y-axis:** Temperature −20 to +50°C
- **Curve:** Single dark trace (black/blue ink)
- **1980 special case:** Two sub-sources per date:
  - **TERMOGRAM_1** — Standard orange/red grid paper
  - **TERMOGRAM_2** — Green/yellow grid paper (completely different color profile; only 4.3% red-dominant pixels vs. 85%+ for TERMOGRAM_1)
- **Fewer annotations** than older formats

### 2.3 Color Analysis Summary

Color segmentation analysis (center region of each chart type):

| Chart Type | Dark Pixels (<100) | Red-Dominant Pixels | Blue-Dominant Pixels | Grid Visibility |
|------------|-------------------|--------------------|--------------------|-----------------|
| 4-Day (1940) | 0.5% | 96.6% | 0.0% | Very strong orange grid |
| Weekly (1940) | 0.1% | 93.7% | 0.0% | Strong orange grid |
| Daily T1 (1980) | 0.0% | 85.2% | 0.2% | Strong orange grid |
| Daily T2 (1980) | 0.0% | 4.3% | 0.0% | Faint green grid |
| Daily (1990) | 0.4% | 74.9% | 0.5% | Medium orange grid |

**Key insight:** The thermogram curve accounts for only **0.1–0.5% of total pixels** — it is an extremely thin trace embedded in a dominant grid pattern. This makes curve extraction the hardest technical challenge.

### 2.4 Challenges Identified from Visual Inspection

| Challenge | Severity | Affected Formats | Description |
|-----------|----------|-----------------|-------------|
| Curve-grid intersection | **High** | All | The thin curve crosses dense grid lines repeatedly; separation is difficult |
| Multi-curve charts | **High** | 4-Day (1940) | Two overlapping curves (dark + purple) must be separated |
| Handwritten annotations | **Medium** | 4-Day primarily | Circled numbers, arrows, and notes overlap with/near the curve |
| Paper color variation | **Medium** | TERMOGRAM_2 (1980) | Green paper requires completely different color thresholds |
| Paper aging and stains | **Medium** | All (worse in older) | Yellowing, foxing, and stains degrade contrast |
| Variable chart height | **Low** | 4-Day | Some 4-day charts are 1,492 px tall vs. ~1,070 px standard |
| Multi-language labels | **Low** | All | German (1940), French (1970), Turkish (handwritten) axis labels |
| Physical artifacts | **Low** | All | Mounting holes, edge tears, scanner artifacts |

---

## 3. Image Processing Pipeline — 6 Stages

The processing pipeline transforms a raw scanned TIFF image into a validated time-series of temperature readings. Each stage is designed to be independently testable and configurable per chart format.

```
┌─────────┐    ┌──────────┐    ┌──────────┐    ┌───────────┐    ┌────────────┐    ┌────────┐
│ Stage 1  │───▶│ Stage 2  │───▶│ Stage 3  │───▶│  Stage 4  │───▶│  Stage 5   │───▶│Stage 6 │
│Preprocess│    │Grid Detect│    │  Curve   │    │  Tracing  │    │Validation  │    │ Review │
│          │    │  & Axis   │    │Extraction│    │& Digitize │    │& Scoring   │    │& Export│
│          │    │Calibration│    │          │    │           │    │            │    │        │
└─────────┘    └──────────┘    └──────────┘    └───────────┘    └────────────┘    └────────┘
   ~0.3s           ~0.5s          ~1–2s           ~0.3s            ~0.1s          (manual)
```

### Stage 1 — Preprocessing

**Goal:** Normalize all chart images to a consistent, clean state regardless of decade, format, or scan quality.

| Step | Method | Purpose |
|------|--------|---------|
| 1.1 Format Detection | Path-based rules (folder structure encodes format); fallback: lightweight CNN classifier (MobileNetV2) | Determine chart type to select correct config |
| 1.2 Deskewing | Hough Line Transform on grid lines → compute dominant angle → affine rotation | Correct scanner-induced rotation (typical: 0.5–3°) |
| 1.3 Crop & Border Removal | Edge detection + contour finding to locate chart area; remove margin text zone | Isolate the data-bearing region |
| 1.4 Color Normalization | Adaptive histogram equalization (CLAHE) per channel; paper-color-aware white balance | Handle aging, staining, varying scan exposure |
| 1.5 Noise Reduction | Bilateral filtering (edge-preserving smoothing) | Remove scan artifacts without blurring the curve |
| 1.6 Resolution Normalization | Verify 300 DPI; resize if deviation detected | Ensure consistent pixel-to-mm mapping |

**Libraries:** OpenCV (`HoughLinesP`, `getRotationMatrix2D`, `createCLAHE`, `bilateralFilter`), scikit-image, Pillow

**Config-driven preprocessing** — Different parameters per format:
```json
{
  "4day": {
    "expected_aspect_ratio": [2.4, 3.5],
    "grid_color_hsv_range": {"h": [5, 25], "s": [80, 255], "v": [100, 255]},
    "deskew_line_threshold": 100
  },
  "weekly": {
    "expected_aspect_ratio": [3.2, 3.6],
    "grid_color_hsv_range": {"h": [5, 25], "s": [80, 255], "v": [100, 255]}
  },
  "daily": {
    "expected_aspect_ratio": [3.0, 3.5],
    "grid_color_hsv_range": {"h": [5, 25], "s": [80, 255], "v": [100, 255]}
  },
  "daily_t2": {
    "expected_aspect_ratio": [3.0, 3.5],
    "grid_color_hsv_range": {"h": [35, 85], "s": [30, 200], "v": [150, 255]}
  }
}
```

### Stage 2 — Grid Detection and Axis Calibration

**Goal:** Establish the coordinate system — map every pixel position to a (datetime, temperature °C) value.

| Step | Method | Purpose |
|------|--------|---------|
| 2.1 Grid Line Isolation | HSV color masking (orange/green thresholds) + morphological thinning | Extract grid as binary mask |
| 2.2 Major/Minor Separation | Line thickness analysis; major gridlines are thicker and labeled | Distinguish labeled divisions from subdivisions |
| 2.3 Y-Axis Tick Detection | Template matching or OCR on left/right margins for printed numbers (0, 10, 20, 30...) | Establish temperature scale |
| 2.4 X-Axis Tick Detection | OCR for hour/day labels (multi-language: DE, FR, TR); pattern matching for repeating time divisions | Establish time scale |
| 2.5 Build Transform Matrix | Compute linear mapping: pixel_y → temperature, pixel_x → datetime | Core calibration output |
| 2.6 Validation | Verify grid spacing is uniform; flag charts with irregular geometry | Quality gate |

**Coordinate Mapping per Format:**

| Format | X-Axis Spans | Typical X Resolution | Y-Axis Range | Y Major Step |
|--------|-------------|---------------------|-------------|-------------|
| Daily | 24 hours | ~149 px/hour | −20 to +50°C | 10°C |
| 4-Day | 96 hours (4×24) | ~38 px/hour | −20 to +30°C | 10°C |
| Weekly | 168 hours (7×24) | ~21 px/hour | −20 to +40°C | 10°C |

**Libraries:** OpenCV (HSV masking, morphology, template matching), Tesseract OCR or EasyOCR (multi-language), NumPy (linear algebra)

### Stage 3 — Curve Extraction

**Goal:** Isolate the thermogram ink trace(s) from the grid, paper, and annotations. This is the **most critical and challenging** stage.

Three approaches are viable, each with different trade-offs:

#### Approach A — Classical Computer Vision (Baseline)

```
Input Image
    │
    ▼
HSV Color Masking ──▶ Isolate dark pixels (curve ink)
    │                  H: any, S: 0–80, V: 0–120
    ▼
Grid Subtraction ───▶ Remove detected grid mask; inpaint gaps
    │
    ▼
Morphological Ops ──▶ Erode (remove noise) → Dilate (reconnect)
    │
    ▼
Connected Components ▶ Keep largest component as curve
    │
    ▼
Multi-Curve Split ──▶ If 2 curves: separate via blue channel
    │                  (purple curve has higher B values)
    ▼
Curve Binary Mask
```

- **Accuracy:** ~70–80% on clean charts, drops to ~50–60% at grid intersections
- **Training data:** None needed
- **Processing time:** ~0.5s/image
- **Best for:** Initial prototype, simple charts

#### Approach B — Deep Learning Semantic Segmentation

```
Input Image (resized to 512×128 or 1024×256)
    │
    ▼
U-Net / DeepLabV3+
  Encoder: ResNet-34 or EfficientNet-B3
  Decoder: Upsampling + skip connections
    │
    ▼
Pixel Classification (per-pixel softmax)
  Classes: background | grid | curve_primary | curve_secondary | annotation
    │
    ▼
Post-processing
  Argmax → binary mask per class → morphological cleanup
    │
    ▼
Curve Binary Mask(s)
```

- **Accuracy:** ~90–95% (including grid intersections)
- **Training data:** 50–100 manually annotated images
- **Processing time:** ~1–2s/image (GPU), ~5–10s/image (CPU)
- **Best for:** Production system

#### Approach C — Hybrid (Recommended)

```
Classical CV (grid removal, color threshold)
    │
    ▼
Initial Curve Mask (noisy, with gaps at intersections)
    │
    ▼
Lightweight U-Net (refine mask, fill intersection gaps)
    │
    ▼
Final Curve Mask
```

- **Accuracy:** ~85–92%
- **Training data:** 20–50 annotated images (less than pure DL)
- **Processing time:** ~1–1.5s/image
- **Best for:** Balance of accuracy and annotation effort

### Stage 4 — Curve Tracing and Digitization

**Goal:** Convert the binary curve mask into an ordered sequence of (datetime, temperature) data points.

| Step | Method | Purpose |
|------|--------|---------|
| 4.1 Skeletonization | `skimage.morphology.skeletonize` → reduce to 1-pixel-wide trace | Clean representation of curve path |
| 4.2 Curve Ordering | Left-to-right walk along skeleton; resolve branches at junctions | Establish point sequence |
| 4.3 Sub-pixel Y Refinement | For each x-column, compute intensity-weighted centroid of curve pixels | Improve Y accuracy beyond pixel resolution |
| 4.4 Coordinate Transform | Apply Stage 2 calibration matrix: (px_x, px_y) → (datetime, temp_°C) | Generate real-world values |
| 4.5 Temporal Sampling | Resample at target resolution (configurable per format) | Generate uniform time-series |
| 4.6 Gap Detection | Identify x-columns with no curve pixels; mark as missing data | Track data completeness |

**Suggested Sampling Rates:**

| Format | Recommended Interval | Points per Chart |
|--------|---------------------|-----------------|
| Daily | 10 minutes | ~144 |
| 4-Day | 30 minutes | ~192 |
| Weekly | 1 hour | ~168 |

**Libraries:** scikit-image (skeletonize, label), SciPy (interpolate), NumPy, Pandas

### Stage 5 — Post-processing and Validation

**Goal:** Clean the extracted time-series, detect errors, and assign confidence scores.

| Step | Method | Purpose |
|------|--------|---------|
| 5.1 Outlier Detection | Flag Δtemp > 5°C between consecutive readings | Catch extraction errors |
| 5.2 Range Validation | Istanbul climate bounds: −15°C to +45°C | Reject impossible values |
| 5.3 Annotation Cross-Reference | OCR the circled daily mean values; compare with computed mean of extracted data | Automated accuracy check |
| 5.4 Optional Smoothing | Savitzky-Golay filter (configurable window/order) | Reduce digitization noise |
| 5.5 Confidence Scoring | Per-point score (0–1) based on: curve pixel density, distance from grid intersection, annotation proximity | Prioritize review effort |
| 5.6 Metadata Attachment | Source file, format, date range, pipeline version, processing parameters | Traceability |

**Confidence Score Formula (example):**
```
confidence = w1 * pixel_density_score
           + w2 * grid_distance_score
           + w3 * (1 - annotation_proximity_score)
           + w4 * neighbor_consistency_score
```

### Stage 6 — Human Review and Export

**Goal:** Present results for manual verification, support corrections, and export final datasets.

| Component | Description |
|-----------|-------------|
| Overlay Visualization | Render extracted curve (colored line) on top of original scan (semi-transparent) |
| Confidence Highlighting | Green = high confidence, Yellow = review recommended, Red = likely error |
| Point Editing | Click-drag to reposition points; add/delete points; keyboard shortcuts |
| Batch Dashboard | Table of all charts with status: auto-OK / needs-review / failed / approved |
| Export | CSV (primary), JSON, Excel; columns: datetime, temp_c, confidence, corrected, source |
| Correction History | Track all manual edits per chart for audit trail |

**Target CSV Output:**

```csv
datetime,temperature_c,confidence,source_file,format,corrected
1940-08-04T16:00:00,19.2,0.95,1940_AGUSTOS-04.tif,4day,false
1940-08-04T16:10:00,19.4,0.92,1940_AGUSTOS-04.tif,4day,false
1940-08-04T16:20:00,19.1,0.88,1940_AGUSTOS-04.tif,4day,true
```

---

## 4. Model Comparison and Selection

### 4.1 Curve Extraction Models

| Model | Accuracy | Training Data | Speed (per image) | Pros | Cons | Recommendation |
|-------|----------|--------------|-------------------|------|------|---------------|
| **Classical CV** (HSV threshold + morphology) | 70–80% | None | ~0.5s | No training, interpretable, immediate | Fails at grid intersections, color-sensitive | Prototype / baseline |
| **U-Net** (ResNet-34 encoder) | 90–95% | 50–100 images | ~1–2s (GPU) | Handles intersections, learns patterns | Needs GPU, annotation effort | **Production (recommended)** |
| **DeepLabV3+** (EfficientNet-B3) | 90–95% | 50–100 images | ~1–3s (GPU) | Better at fine boundaries (atrous conv.) | Heavier, more compute | If U-Net underperforms |
| **SAM** (Segment Anything, zero-shot) | 60–75% | None | ~3–5s | No training, prompt-based | Not designed for thin curves | Quick experiment only |
| **Hybrid** (Classical + lightweight U-Net) | 85–92% | 20–50 images | ~1–1.5s | Less annotation, good accuracy | Two-stage complexity | **Best balance** |

### 4.2 OCR Models (Axis Labels and Annotations)

| Model | Printed Text | Handwritten | Languages | Speed | Cost | Recommendation |
|-------|-------------|-------------|-----------|-------|------|---------------|
| **Tesseract** | Medium | Low | Multi (config needed) | Fast | Free | Printed axis labels only |
| **EasyOCR** | Medium-High | Medium | TR, DE, FR built-in | Medium | Free | **General purpose (recommended)** |
| **TrOCR** (Microsoft) | High | High | Needs fine-tuning | Slow | Free (local) | Handwritten annotations |
| **Google Vision API** | Very High | High | All | Fast | ~$1.50/1000 images | If accuracy is critical, budget allows |
| **Azure Document Intelligence** | Very High | Very High | All | Fast | ~$1/1000 images | Best handwriting, but cloud-only |

### 4.3 Chart Format Classification

| Method | Accuracy | Notes |
|--------|----------|-------|
| **Rule-based** (folder path parsing) | ~98% | Folder structure already encodes format; simplest approach |
| **MobileNetV2 classifier** | ~99% | Only needed if images arrive without folder metadata |
| **Aspect ratio heuristic** | ~90% | 4-day charts are taller; daily/weekly are similar — unreliable alone |

### 4.4 Recommended Model Stack

For the production system, the recommended combination is:

1. **Curve extraction:** Hybrid approach (Classical CV + U-Net refinement)
2. **OCR:** EasyOCR for printed axis labels + TrOCR for handwritten annotations
3. **Format detection:** Rule-based (folder path)
4. **Confidence scoring:** Custom heuristic (no ML model needed)

---

## 5. Backend Architecture

### 5.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Frontend)                         │
│   Upload │ Select Format │ View Overlay │ Edit Points │ Export   │
└────┬─────────┬──────────────┬────────────────┬──────────┬───────┘
     │         │              │                │          │
     ▼         ▼              ▼                ▼          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     REST API (FastAPI)                            │
│                                                                   │
│  POST /upload    POST /process    GET /result    PUT /correct     │
│  GET /status     GET /charts      GET /export    GET /dashboard   │
└────┬─────────────────┬────────────────────────────────┬─────────┘
     │                 │                                │
     ▼                 ▼                                ▼
┌──────────┐  ┌────────────────┐                ┌──────────────┐
│  File    │  │  Task Queue    │                │  PostgreSQL  │
│  Storage │  │  (Celery +     │                │  + TimescaleDB│
│  (Local/ │  │   Redis)       │                │              │
│  MinIO)  │  │                │                │  metadata,   │
│          │  │  ┌───────────┐ │                │  datapoints, │
│  original│  │  │ Worker 1  │ │                │  corrections │
│  TIFFs,  │  │  │ Worker 2  │ │                └──────────────┘
│  overlays│  │  │ Worker N  │ │
│          │  │  └───────────┘ │
└──────────┘  └───────┬────────┘
                      │
              ┌───────▼────────┐
              │ Processing     │
              │ Pipeline       │
              │                │
              │ Stage 1→2→3→   │
              │ 4→5            │
              │                │
              │ Models:        │
              │  - U-Net (PT)  │
              │  - EasyOCR     │
              └────────────────┘
```

### 5.2 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **API Framework** | FastAPI | Async support, auto-generated OpenAPI docs, high performance |
| **Task Queue** | Celery + Redis | Image processing is CPU/GPU-heavy; must run asynchronously |
| **Database** | PostgreSQL + TimescaleDB | Relational metadata + time-series optimized queries for datapoints |
| **File Storage** | Local filesystem or MinIO | S3-compatible object storage for TIFFs and overlay PNGs |
| **ML Runtime** | PyTorch (training) + ONNX Runtime (inference) | ONNX for 2–5x faster CPU inference in production |
| **Image Processing** | OpenCV + scikit-image + Pillow | Industry-standard libraries for computer vision |
| **OCR** | EasyOCR + TrOCR | Multi-language printed text + handwritten recognition |
| **Real-time Updates** | WebSocket (FastAPI) | Push processing status to frontend without polling |

### 5.3 Processing Flow

```
1. Client uploads TIFF          → File stored, DB record created (status: "pending")
2. Client triggers /process     → Job enqueued to Celery via Redis
3. Celery worker picks up job   → Status: "processing"
4. Pipeline runs Stage 1–5      → Progress updates via WebSocket
5. Results written to DB         → Status: "review" (if confidence < threshold)
                                   or "auto-approved" (if confidence ≥ threshold)
6. Client views overlay          → GET /result/{id} returns data + overlay image
7. Client edits points           → PUT /correct/{id} stores corrections
8. Client approves               → Status: "approved"
9. Client exports                → GET /export with date/format/status filters
```

---

## 6. API Design

### 6.1 Endpoints

| Method | Path | Description | Request | Response |
|--------|------|-------------|---------|----------|
| `POST` | `/api/upload` | Upload one or more TIFF files | `multipart/form-data` | `{chart_ids: [...]}` |
| `POST` | `/api/process` | Start processing (single or batch) | `{chart_ids, format_override?, config?}` | `{job_id}` |
| `GET` | `/api/status/{job_id}` | Poll job progress | — | `{status, progress_pct, current_stage}` |
| `GET` | `/api/charts` | List all charts with filters | `?year=&month=&format=&status=` | `{charts: [...], total}` |
| `GET` | `/api/result/{chart_id}` | Get extraction result | — | `{datapoints, overlay_url, confidence, metadata}` |
| `PUT` | `/api/result/{chart_id}/points` | Submit manual corrections | `{points: [{datetime, temp_c}, ...]}` | `{updated_count}` |
| `PATCH` | `/api/result/{chart_id}/approve` | Approve a reviewed chart | — | `{status: "approved"}` |
| `GET` | `/api/export` | Export dataset | `?format=csv&year=&status=approved` | File download |
| `GET` | `/api/dashboard/stats` | Processing statistics | — | `{total, pending, processing, review, approved, failed}` |

### 6.2 WebSocket

| Event | Direction | Payload |
|-------|-----------|---------|
| `processing.progress` | Server → Client | `{chart_id, stage, progress_pct, message}` |
| `processing.complete` | Server → Client | `{chart_id, status, confidence}` |
| `processing.error` | Server → Client | `{chart_id, error, stage}` |

---

## 7. Data Model

### 7.1 Entity Relationship

```
┌─────────────┐       ┌──────────────┐       ┌──────────────────┐
│   Chart      │ 1───N │  DataPoint   │       │ ProcessingLog    │
├─────────────┤       ├──────────────┤       ├──────────────────┤
│ id (PK)     │       │ id (PK)      │       │ id (PK)          │
│ filename    │       │ chart_id (FK)│       │ chart_id (FK)    │
│ year        │       │ datetime     │       │ stage            │
│ month       │       │ temperature_c│       │ duration_ms      │
│ day         │       │ confidence   │       │ parameters (JSON)│
│ format_type │       │ pixel_x      │       │ error_message    │
│ source_path │       │ pixel_y      │       │ created_at       │
│ status      │       │ corrected    │       └──────────────────┘
│ confidence  │       │ created_at   │
│ processed_at│       └──────────────┘
│ approved_at │
│ approved_by │
└─────────────┘
        │
        │ 1───N
        ▼
┌─────────────────┐
│ CorrectionLog   │
├─────────────────┤
│ id (PK)         │
│ chart_id (FK)   │
│ point_datetime  │
│ old_value       │
│ new_value       │
│ corrected_by    │
│ corrected_at    │
└─────────────────┘
```

### 7.2 Status Flow

```
pending → processing → review → approved
                    ↘  failed
                       review → approved (after manual corrections)
```

### 7.3 Chart Statuses

| Status | Description |
|--------|-------------|
| `pending` | Uploaded, not yet processed |
| `processing` | Pipeline is running |
| `review` | Processing complete, confidence below auto-approve threshold |
| `auto_approved` | Processing complete, confidence above threshold |
| `approved` | Manually reviewed and approved by user |
| `failed` | Pipeline failed; error logged |

---

## 8. Implementation Phases

### Phase 1 — Classical CV Prototype (2–3 weeks)

- Preprocessing pipeline (deskew, crop, CLAHE normalization)
- HSV-based grid detection and subtraction
- Color thresholding for curve extraction
- Manual coordinate calibration config per format
- Skeletonization and basic digitization
- CSV export
- **Target:** Works on "clean" charts (~60–70% of the dataset)

### Phase 2 — ML-Enhanced Extraction (3–4 weeks)

- Set up annotation tool (Label Studio or CVAT)
- Annotate 50–100 representative training images (stratified across all formats/decades)
- Train U-Net (ResNet-34 encoder) for curve segmentation
- Integrate EasyOCR for automated axis reading
- Implement confidence scoring system
- **Target:** ~85–90% accuracy across all chart types

### Phase 3 — Full Backend API (2–3 weeks)

- FastAPI application with all endpoints
- Celery + Redis task queue for async processing
- PostgreSQL data model (Chart, DataPoint, ProcessingLog, CorrectionLog)
- Overlay image generation (extracted curve rendered on original)
- WebSocket for real-time progress updates
- **Target:** Complete backend ready for frontend integration

### Phase 4 — Human-in-the-Loop System (2–3 weeks)

- Correction API endpoints (PUT points, approve, reject)
- Batch review dashboard endpoint with filtering/sorting
- Confidence-based triage (auto-approve above threshold)
- Correction history tracking
- Export with full metadata and correction flags
- **Target:** End-to-end workflow from upload to approved export

### Phase 5 — Optimization and Scaling (Ongoing)

- Convert PyTorch U-Net to ONNX for 2–5x inference speedup
- Batch processing parallelization (multiple Celery workers)
- Active learning loop: retrain model using manually corrected data
- Handle edge cases (heavily annotated, damaged, or unusual charts)
- Monitoring dashboard (processing throughput, error rates, accuracy metrics)

---

## 9. Open Technical Questions

These decisions should be made before or during Phase 1 implementation:

| # | Question | Options | Impact |
|---|----------|---------|--------|
| 1 | **What do the two curves represent?** (dark + purple on 1940 4-day charts) | (a) Dry-bulb + wet-bulb temperature (b) Temperature + humidity (c) Unknown — extract both | Determines whether we need multi-curve extraction or can focus on one |
| 2 | **TERMOGRAM_1 vs. TERMOGRAM_2 (1980)** — are these duplicate readings from different instruments? | (a) Yes, keep both (b) One is primary, other is backup (c) They measure different things | Affects data model and processing strategy |
| 3 | **Target temporal resolution** — how many data points per chart? | (a) Every 10 min (b) Every 30 min (c) Hourly (d) Configurable by user | Affects sampling logic, storage size, and export format |
| 4 | **Should handwritten mean temperatures be OCR'd for validation?** | (a) Yes, critical for accuracy (b) Nice to have, Phase 3+ (c) Manual entry only | Determines OCR scope and annotation cross-referencing complexity |
| 5 | **Auto-approve confidence threshold** — what level skips manual review? | (a) 0.90 (b) 0.95 (c) Never auto-approve, always review | Balances throughput vs. data quality |
| 6 | **Deployment target** — where will this run? | (a) Local machine (b) University server (c) Cloud (AWS/GCP) (d) Docker container | Determines GPU availability, scaling strategy, storage approach |

---

*This document is intended as a living reference. Update it as technical decisions are made and implementation progresses.*
