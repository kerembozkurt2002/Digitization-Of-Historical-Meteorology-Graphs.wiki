# Grid Calibration System

## Overview

In the thermogram digitization process, accurately placing a grid overlay on scanned images is critical. This grid enables the conversion of temperature and time values to pixel coordinates.

### Problem

Scanned thermogram images may contain various issues:

1. **Rotation**: Paper may be slightly tilted during scanning
2. **Curvature**: Drum-type recording devices produce curved vertical lines
3. **Different Templates**: Each meteorological station may use different grid spacing

### Solution

A 7-step manual calibration system allows users to:
- Correct image rotation
- Adjust vertical line curvature
- Precisely define line spacing

---

## Calibration Workflow

### Phase 1: Horizontal Calibration (Steps 1-3)

This phase calibrates horizontal lines and determines image rotation.

```
┌─────────────────────────────────────────────────────────┐
│  STEP 1: Horizontal Line Start Point                    │
│                                                         │
│  • Click the LEFT end of a horizontal grid line         │
│  • Enter the temperature value (e.g., 30°C)             │
│                                                         │
│         H1 ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━        │
│            ↑                                            │
│         Click here                                      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 2: Horizontal Line End Point (Rotation)           │
│                                                         │
│  • Click the RIGHT end of the SAME horizontal line      │
│  • The angle between two points = Rotation angle        │
│                                                         │
│         H1 ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━● H2        │
│            ↑                                ↑           │
│         Start                             End           │
│                                                         │
│  Rotation = atan2(y2 - y1, x2 - x1)                     │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 3: Horizontal Spacing Adjustment                  │
│                                                         │
│  • Use slider to adjust line spacing                    │
│  • Rotation is auto-applied to the preview              │
│  • Adjust until lines match the grid                    │
│                                                         │
│    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 30°C    │
│                     ↕ spacing                           │
│    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 25°C    │
│                     ↕ spacing                           │
│    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 20°C    │
└─────────────────────────────────────────────────────────┘
```

### Phase 2: Vertical Calibration (Steps 4-7)

This phase calibrates vertical lines. The image is already rotated.

```
┌─────────────────────────────────────────────────────────┐
│  STEP 4: Vertical Line Top Point                        │
│                                                         │
│  • Click the TOP of a vertical grid line                │
│  • Enter the time value (e.g., 12:00)                   │
│                                                         │
│                    V1 ●                                 │
│                       │                                 │
│                       │                                 │
│                       │                                 │
│                       ↓                                 │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 5: Vertical Line Bottom Point                     │
│                                                         │
│  • Click the BOTTOM of the SAME vertical line           │
│  • These two points are used for curvature calculation  │
│                                                         │
│                    V1 ●                                 │
│                       │                                 │
│                       │                                 │
│                       │                                 │
│                    V2 ●                                 │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 6: Curvature Adjustment                           │
│                                                         │
│  • "Bend Center" slider: Center point of the curve      │
│  • "Curvature" slider: Amount of curvature (pixels)     │
│                                                         │
│     Straight    →    Curved                             │
│         │                  )                            │
│         │                 )                             │
│         │                )   ← curvature                │
│         │                 )                             │
│         │                  )                            │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 7: Vertical Spacing Adjustment                    │
│                                                         │
│  • Use slider to adjust line spacing                    │
│  • Adjust until all vertical lines match the grid       │
│                                                         │
│    12:00  13:00  14:00  15:00  16:00                    │
│      │      │      │      │      │                      │
│      )      )      )      )      )                      │
│     )      )      )      )      )                       │
│      )      )      )      )      )                      │
│      │      │      │      │      │                      │
│      ↔                                                  │
│   spacing                                               │
└─────────────────────────────────────────────────────────┘
```

---

## Alignment Mode (Quick Alignment)

If a template has been previously calibrated, full calibration is not required for new images. Just 2 clicks align the grid.

```
┌─────────────────────────────────────────────────────────┐
│  ALIGNMENT STEP 1: Reference Point                      │
│                                                         │
│  • Click the intersection of saved temperature          │
│    and time values (e.g., 30°C × 12:00)                 │
│                                                         │
│                       A1 ●                              │
│    ━━━━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━ 30°C          │
│                         │                               │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  ALIGNMENT STEP 2: Line End (Rotation)                  │
│                                                         │
│  • Click the RIGHT end of the SAME horizontal line      │
│  • Rotation is calculated and grid is applied           │
│                                                         │
│                       A1 ●━━━━━━━━━━━━━━━━━━● A2        │
│    ━━━━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━━━━━━ 30°C     │
│                         │                               │
└─────────────────────────────────────────────────────────┘
```

---

## Technical Details

### Rotation Calculation

```javascript
// Angle between two points (radians)
const dx = endPoint.x - startPoint.x;
const dy = endPoint.y - startPoint.y;
const rotationAngle = Math.atan2(dy, dx);

// Apply rotation on canvas
ctx.translate(pivotX, pivotY);
ctx.rotate(-rotationAngle);  // Rotate in opposite direction
ctx.translate(-pivotX, -pivotY);
```

### Curvature Formula

Parabolic curvature for vertical lines:

```javascript
// Parabola formula
const denominator = (centerY - topY) * (bottomY - centerY);
const offset = curvature * (y - topY) * (bottomY - y) / denominator;

// X offset calculated for each y coordinate
const x = xBase + offset;
```

### Data Structure

Calibration data is stored in JSON format:

```json
{
  "template_id": "4_gunluk-1",
  "calibrated_at": "2024-01-15T10:30:00Z",
  "horizontal": {
    "top": { "x": 150, "y": 100 },
    "end_point": { "x": 1800, "y": 102 },
    "top_temp": 30,
    "spacing": 25.5,
    "rotation_angle": 0.0012
  },
  "vertical": {
    "line1_top": { "x": 200, "y": 100 },
    "line1_bottom": { "x": 205, "y": 800 },
    "line1_hour": "12:00",
    "center_y": 450,
    "curvature": 15,
    "spacing": 32.3
  },
  "derived": {
    "reference_hour": 12,
    "reference_minute": 0,
    "reference_temp": 30,
    "rotation_angle": 0.0012
  }
}
```

---

## User Interface

### Calibration Modal

```
┌────────────────────────────────────────────────────────────┐
│  Grid Calibration          [4_gunluk-1]  [Horizontal]   ✕  │
├────────────────────────────────────────────────────────────┤
│  ████████████░░░░░░░░░░░░░░░░░░░░░  Step 2 of 7            │
├────────────────────────────────────────────────────────────┤
│  Step 2: Click the RIGHT end of the SAME horizontal line   │
│                                                            │
│  Start: (150, 100) | End: (1800, 102) | Rotation: 0.06°    │
├────────────────────────────────────────────────────────────┤
│                                                            │
│                    [IMAGE CANVAS]                          │
│                                                            │
│              Zoom and pan supported                        │
│                                                            │
├────────────────────────────────────────────────────────────┤
│  [-] 100% [+]                    [Reset] [Back] [Next]     │
└────────────────────────────────────────────────────────────┘
```

### Slider Controls

Sliders are displayed during spacing and curvature steps:

```
┌────────────────────────────────────────────────────────────┐
│  Horizontal Spacing: [==============●=====] 25.5 px        │
│                      5 px          50 px        100 px     │
├────────────────────────────────────────────────────────────┤
│  Rotation applied: 0.06°                                   │
└────────────────────────────────────────────────────────────┘
```

---

## Workflow Diagram

```
                    ┌─────────────────┐
                    │   Load Image    │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Detect Template │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │  Calibration    │           │  Calibration    │
    │  NOT EXISTS     │           │  EXISTS         │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │  7-Step Full    │           │  2-Step Quick   │
    │  Calibration    │           │  Alignment      │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             └──────────────┬──────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │  Apply Grid     │
                   │  & Extract Data │
                   └─────────────────┘
```

---

## File Structure

```
thermogram-app/
├── src/
│   ├── stores/
│   │   └── calibrationStore.ts    # Calibration state management
│   ├── components/
│   │   └── CalibrationModal/
│   │       ├── CalibrationModal.tsx   # Main modal component
│   │       ├── CalibrationCanvas.tsx  # Interactive canvas
│   │       └── CalibrationModal.css   # Styles
│   └── hooks/
│       └── useImageLoader.ts      # Image loading + calibration
├── backend/
│   ├── calibrations/              # Saved calibration files
│   │   ├── 4_gunluk-1.json
│   │   └── haftalik-1.json
│   └── pipeline/
│       └── calibration_processor.py  # Calibration processing
└── src-tauri/
    └── src/lib.rs                 # Rust Tauri commands
```

---

## Summary

With this calibration system:

1. **Precise Digitization**: Manual rotation and curvature correction enables high-accuracy pixel-to-value conversion

2. **Efficient Workflow**: Once calibrated, a template can be reused for all images of the same format

3. **Flexibility**: Different template types (daily, weekly) and different stations are supported

4. **User-Friendly**: Visual feedback makes the calibration process intuitive
