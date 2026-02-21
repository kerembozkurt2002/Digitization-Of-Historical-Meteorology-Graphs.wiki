# Pages — Content Overview

## Reference wireframes
<img width="900" alt="Workspace (empty state)" src="https://github.com/user-attachments/assets/9b2f97fe-b7a0-41f7-bc50-c910a6b4d465" />

<img width="900" alt="Workspace (image loaded + controls)" src="https://github.com/user-attachments/assets/e0524c28-8348-4744-9bcb-4ca6147175f7" />

<img width="900" alt="Export page" src="https://github.com/user-attachments/assets/f3e3410b-4d47-4095-a6e9-e683e33e7812" />

Accessible in [here!](https://codepen.io/selcukersoy/pen/RNRXdyZ)

---

<details>
<summary><strong>Page 1 — Home / Datasets</strong></summary>

## Purpose
- Entry point to view existing datasets and jump into the main workspace.

## Main Sections
- **Datasets Table**
  - Columns: dataset name, selected format, last run status, last updated, action (open)
- **Top Actions**
  - Primary action: **Open Workspace** (or “New Upload” depending on final product)

## Primary User Actions
- Open an existing dataset (goes to Workspace)
- Start a new workflow (goes to Workspace)

</details>

<details>
<summary><strong>Page 2 — Workspace (Main Page: Upload • Configure • Run • Review/Edit)</strong></summary>

## Purpose
- Single-page workflow combining upload, configuration, digitization run, overlay review, and editing.

## Layout
- **Left Sidebar (Controls)**
  - **Upload block**
    - File dropzone (e.g., `.tiff`)
    - Buttons: Clear / Load Sample (placeholder)
    - Note: if no image is uploaded, the viewer stays empty
  - **Format block (collapsible / required)**
    - Daily / 4-day / Weekly selection
  - **Config block (collapsible / optional)**
    - Default config summary (ROI/crop, time ticks, y calibration)
    - Advanced fields (future-ready): crop coords, calibration anchors
  - **Overlay block (collapsible / view controls)**
    - Toggles: show points / show curve / show grid
  - **Run area (fixed at bottom of sidebar)**
    - **Run Digitization** button
    - Simple step/status list: preprocess → curve detect → sample points → generate overlay

- **Center Viewer (Canvas Area)**
  - **Empty state** when no image is loaded:
    - “No image loaded” + short guidance text
  - **Image viewer placeholder** when an image exists:
    - Shows overlay tag and sample overlay markers (points)
    - (Zoom/pan is implied for real implementation)

- **Right Panel (Review / Edit)**
  - **Mode switch**: Review ↔ Edit
  - **Review mode**
    - Selected point inspector (time/value/x/y)
    - Runs/versions list (latest, previous)
    - Actions: Export, switch to Edit
  - **Edit mode**
    - Edit tools (Select/Add/Delete/Undo/Redo)
    - Selected point form (time/value/x/y)
    - Actions: Save, Back to Review

## Primary User Actions
- Upload an image, select format, optionally adjust config, run digitization
- Review overlay results and inspect datapoints
- Switch to edit and modify datapoints
- Navigate to Export

</details>

<details>
<summary><strong>Page 3 — Export</strong></summary>

## Purpose
- Download the dataset in a machine-readable format.

## Main Sections
- **Export Options**
  - Version selection: Edited vs Raw
  - Format selection: CSV vs JSON
  - Download button
- **Preview Panel (optional)**
  - Small snippet of exported rows/fields for confirmation

## Primary User Actions
- Choose version + format
- Download export
- Return to Workspace

</details>