# Scenarios (Draft v1)

## S1 — Daily chart, clean scan, no edits needed
- **Given:** User has a clear daily thermogram scan (e.g., 1978).
- **When:**
  1. User uploads `.tiff` and selects **Daily**.
  2. User keeps default config and runs digitization.
  3. User opens overlay review.
- **Then:**
  - Points are generated at expected tick intervals (including 15-min sub-ticks).
  - Overlay aligns with curve; user exports CSV without edits.

## S2 — Daily chart, curve partially hidden (stamp/annotation), edits required
- **Given:** Daily chart with a stamp covering part of the curve around 16:00–17:00.
- **When:**
  1. Upload + select **Daily**.
  2. Run digitization.
  3. Review overlay and notice misaligned points in the stamped region.
  4. Enter edit mode and adjust 3 points (move + value correction).
- **Then:**
  - Edited points are saved as an “edited” version.
  - Export uses the edited version.

## S3 — Wrong format selected → re-run with correct format
- **Given:** Weekly chart uploaded but user initially selects **Daily** by mistake.
- **When:**
  1. Upload + select Daily, run digitization.
  2. Review overlay and see timeline/ticks are incorrect.
  3. Change format to **Weekly** and re-run.
- **Then:**
  - A new run/version is created.
  - Weekly run produces correct time mapping; user continues with review/export.

## S4 — 4-day chart, needs config adjustment (crop/ROI)
- **Given:** 4-day chart scan where default crop includes margins and shifts the axis alignment.
- **When:**
  1. Upload + select **4-day**.
  2. Open config, adjust crop/ROI, then run digitization.
  3. Review overlay.
- **Then:**
  - Overlay aligns after crop fix.
  - User proceeds without manual point edits.

## S5 — Low-quality scan (skew + faded curve) → partial results
- **Given:** Chart is skewed and curve is faint.
- **When:**
  1. Upload + select correct format.
  2. Run digitization.
  3. System reports low confidence/partial extraction.
  4. User reviews overlay and manually fixes missing/incorrect points.
- **Then:**
  - Run status is “partial/needs review”.
  - Final edited dataset can still be exported.

## S6 — Export raw vs edited
- **Given:** A dataset has both an auto-extracted version and an edited version.
- **When:**
  1. User exports **raw** to compare.
  2. User exports **edited** for final delivery.
- **Then:**
  - Two exports are produced with clear labeling/version selection.