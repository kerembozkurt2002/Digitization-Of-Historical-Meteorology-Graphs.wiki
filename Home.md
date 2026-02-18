# Thermogram Digitization — Kandilli Meteorology Charts

This repository contains a toolchain to digitize historical **thermogram (temperature) charts** from **Kandilli Observatory** archives, converting scanned chart images (e.g., `.tiff`) into **structured time-series data**.

## Goal
- Automatically extract the thermogram **curve** from scanned chart images
- Generate **datapoints** according to the selected chart format (daily / 4-day / weekly)
- Visualize results as an **overlay on the original image** and enable **manual corrections**
- Export the corrected dataset (e.g., CSV/JSON)

## What This Project Is
- A **chart digitization pipeline**: upload → select format → run extraction → review overlay → edit → export
- **Config-driven**: axis/tick rules and value conversions are defined per chart format
- **Human-in-the-loop**: manual editing is a core feature, not an afterthought

## What This Project Is Not
- Not a general-purpose OCR or document archiving system
- Not a meteorological forecasting or analytics product; the focus is **data extraction**
- Not “fully automatic and error-free”; low-quality scans may require **manual edits**
- Not a dataset distribution repo (data ownership/licensing may apply)

## Scope
- Input: scanned thermogram chart images (priority: `.tiff`)
- Supported formats: **Daily**, **4-day**, **Weekly**
- Output: standardized datapoint schema:
  - `x_pixel`, `y_pixel`, `time`, `value` (temperature)

## Non-Goals
- Standardizing station/device metadata
- Supporting multiple variables (humidity, pressure, etc.) as part of the initial scope
- Guaranteeing fully automated accuracy without review

## Key Concepts
- **Format selection**: users choose the chart type at upload time (daily / 4-day / weekly)
- **Configuration (per format)** typically defines:
  - time-axis segmentation / tick intervals
  - y-axis scaling (pixel → temperature)
  - sampling density (which x-positions become datapoints)
- **Overlay & Edit**
  - extracted datapoints are rendered on the original chart image
  - users can manually adjust datapoints (position/time/value)

## High-Level System Overview
- **Backend**
  - ingest image + preprocessing (normalize/deskew/crop as needed)
  - curve detection + datapoint generation (config-driven)
  - APIs for overlay retrieval, editing, and export
- **Frontend**
  - upload + format selection UI
  - review viewer (zoom/pan + datapoint inspection)
  - edit mode (move/add/delete datapoints, save revisions)
  - export UI (CSV/JSON)

## Repository Structure (Planned)
- `backend/` — processing pipeline and APIs
- `frontend/` — UI for review/edit/export
- `configs/` — chart format definitions (daily / 4-day / weekly)
- `docs/` — design notes, use cases/scenarios, and mockups