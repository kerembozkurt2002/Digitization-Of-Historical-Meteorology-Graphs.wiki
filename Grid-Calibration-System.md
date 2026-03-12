# Grid Calibration System

## Overview

In the thermogram digitization process, accurately placing a grid overlay on scanned images is critical. This grid enables the conversion of temperature and time values to pixel coordinates.

### Problem

Scanned thermogram images may contain various issues:

1. **Rotation**: Paper may be slightly tilted during scanning
2. **Curvature**: Drum-type recording devices produce curved vertical lines
3. **Different Templates**: Each meteorological station may use different grid spacing

### Solution

A 7-step manual calibration system that:
- **Rotates the image** (not the grid) to correct skew
- Adjusts vertical line curvature
- Precisely defines line spacing

**Key Principle**: The image is rotated around the first reference point, then grid lines are drawn straight. This ensures accurate coordinate mapping.

---

## Calibration Workflow

### Phase 1: Horizontal Calibration (Steps 1-3)

This phase calibrates horizontal lines and corrects image rotation.

```
┌─────────────────────────────────────────────────────────┐
│  STEP 1: Horizontal Line Start Point                   │
│                                                         │
│  • Click the LEFT end of a horizontal grid line         │
│  • Enter the temperature value (e.g., 30°C)             │
│                                                         │
│         H1 ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━        │
│            ↑                                            │
│         Click here (rotation center)                    │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 2: Horizontal Line End Point                      │
│                                                         │
│  • Click the RIGHT end of the SAME horizontal line      │
│  • Rotation angle is calculated                         │
│  • ⚠ IMAGE IS ROTATED before proceeding to step 3      │
│                                                         │
│         H1 ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━● H2       │
│                                                         │
│  Rotation = atan2(y2 - y1, x2 - x1)                     │
│  Image rotated around H1 (first click)                  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 3: Horizontal Spacing Adjustment                  │
│                                                         │
│  • Working on ROTATED image now                         │
│  • Use slider to adjust line spacing                    │
│  • Lines are drawn perfectly horizontal                 │
│                                                         │
│    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 30°C    │
│                     ↕ spacing                           │
│    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 25°C    │
└─────────────────────────────────────────────────────────┘
```

### Phase 2: Vertical Calibration (Steps 4-7)

This phase calibrates vertical lines with curvature on the **already rotated** image.

```
┌─────────────────────────────────────────────────────────┐
│  STEP 4: Vertical Line Top Point                        │
│                                                         │
│  • Click the TOP of a vertical grid line                │
│  • Enter the time value (e.g., 12:00)                   │
│  • Top point should touch the top horizontal line       │
│                                                         │
│    ━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━        │
│              │ ← V1 Top                                 │
│              │                                          │
│              │                                          │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 5: Vertical Line Bottom Point                     │
│                                                         │
│  • Click the BOTTOM of the SAME vertical line           │
│  • This defines the curve shape                         │
│                                                         │
│              │                                          │
│              │                                          │
│              │                                          │
│              ● ← V1 Bottom                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 6: Curvature Adjustment                           │
│                                                         │
│  • "Bend Center" slider: Y position of curve apex       │
│  • "Curvature" slider: Horizontal offset in pixels      │
│                                                         │
│         │         )         Curvature formula:          │
│         │        )          offset = c * (y-t)(b-y)     │
│         │       )                    ─────────────      │
│         │      )                     (m-t)(b-m)         │
│         │     )                                         │
│       straight → curved                                 │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  STEP 7: Vertical Spacing Adjustment                    │
│                                                         │
│  • Use slider to adjust line spacing                    │
│  • All vertical lines share the same curvature          │
│                                                         │
│    12:00  13:00  14:00  15:00  16:00                    │
│      )      )      )      )      )                      │
│       )      )      )      )      )                     │
│        )      )      )      )      )                    │
└─────────────────────────────────────────────────────────┘
```

---

## Alignment Mode (Quick Alignment)

For previously calibrated templates, only 2 clicks are needed to align the grid on new images.

```
┌─────────────────────────────────────────────────────────┐
│  ALIGNMENT STEP 1: Anchor Point                         │
│                                                         │
│  • Click the intersection of saved temperature          │
│    and time values (e.g., 30°C × 12:00)                 │
│  • This becomes the rotation center                     │
│                                                         │
│    ━━━━━━━━━━━━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━ 30°C     │
│                         │ ← Click here                  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  ALIGNMENT STEP 2: Horizontal End                       │
│                                                         │
│  • Click the RIGHT end of the SAME horizontal line      │
│  • Image is rotated around anchor point                 │
│  • Grid is applied with saved spacing/curvature         │
│                                                         │
│    ━━━━━━━━━━━━━━━━━━━━━●━━━━━━━━━━━━━━━━━━━━● 30°C     │
│                         ↑                    ↑          │
│                      Anchor              End point      │
└─────────────────────────────────────────────────────────┘
```

**After alignment:**
- Image is rotated to correct any skew
- Saved calibration values (spacing, curvature) are applied
- Grid is drawn with straight horizontal lines and curved vertical lines

---

## Technical Details

### Image Rotation

The image is rotated using canvas transform, with the first reference point as center:

```javascript
// Rotation around anchor point (center stays fixed)
ctx.translate(anchorX, anchorY);
ctx.rotate(-rotationAngle);  // Negative to correct skew
ctx.translate(-anchorX, -anchorY);
ctx.drawImage(image, 0, 0);
```

### Curvature Formula

Vertical lines use a parabolic curve:

```
x(y) = x_base + offset(y)

Where:
  x_base = linear interpolation from topPoint to bottomPoint

  offset = curvature × (y - topY) × (bottomY - y)
           ─────────────────────────────────────
           (centerY - topY) × (bottomY - centerY)

Parameters:
  curvature: Maximum horizontal offset in pixels
  centerY: Y coordinate where curve reaches maximum offset
  topY, bottomY: Endpoints of the reference vertical line
```

### Grid Drawing

After image rotation, grid lines are drawn straight:

```javascript
// Horizontal lines - perfectly horizontal
for (const yPos of horizontalPositions) {
  ctx.moveTo(0, yPos);
  ctx.lineTo(imageWidth, yPos);
}

// Vertical lines - with curvature only
for (const lineX of verticalPositions) {
  for (let y = topY; y <= bottomY; y++) {
    const x = calculateCurveX(lineX, y, curvature, centerY);
    // Draw point at (x, y)
  }
}
```

### Data Structure

Calibration data stored in JSON:

```json
{
  "template_id": "4_gunluk-1",
  "calibrated_at": "2024-01-15T10:30:00Z",
  "image_dimensions": { "width": 2000, "height": 1000 },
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
    "top_point": { "x": 200, "y": 100 },
    "bottom_point": { "x": 205, "y": 800 },
    "curve_center_y": 450,
    "curve_coeff_a": 15,
    "line_spacing": 32.3,
    "horizontal_spacing": 25.5,
    "rotation_angle": 0.0012,
    "reference_hour": 12,
    "reference_minute": 0,
    "reference_temp": 30
  }
}
```

---

## User Interface

### Header Buttons

```
┌──────────────────────────────────────────────────────────┐
│  Thermogram Digitizer              [Align] [Calibrate]   │
│  Kandilli Observatory                                    │
└──────────────────────────────────────────────────────────┘

- Align: Opens alignment mode (enabled when calibration exists)
- Calibrate: Opens full 7-step calibration
```

### Calibration Modal

```
┌────────────────────────────────────────────────────────────┐
│  Grid Calibration          [template-id]  [Horizontal]     │
├────────────────────────────────────────────────────────────┤
│  ████████░░░░░░░░░░░░░░░░░░░░░░░░░░  Step 2 of 7          │
├────────────────────────────────────────────────────────────┤
│  Step 2: Click the RIGHT end of the SAME horizontal line   │
│                                                            │
│  Start: (150, 100) | End: (1800, 102) | Rotation: 0.06°    │
├────────────────────────────────────────────────────────────┤
│                                                            │
│                    [IMAGE CANVAS]                          │
│                                                            │
│              Zoom: scroll, Pan: drag                       │
│                                                            │
├────────────────────────────────────────────────────────────┤
│  [−] 100% [+]           [Reset] [Back] [Next/Rotating...]  │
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
     ┌────────────────┐            ┌────────────────┐
     │ No calibration │            │ Has calibration│
     └───────┬────────┘            └───────┬────────┘
             │                             │
             ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │  7-Step Full    │           │  2-Step Quick   │
    │  Calibration    │           │  Alignment      │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │ Rotate Image    │           │ Rotate Image    │
    │ (after step 2)  │           │ (after step 2)  │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             └──────────────┬──────────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │  Draw Grid      │
                   │  (straight H,   │
                   │   curved V)     │
                   └─────────────────┘
```

---

## File Structure

```
thermogram-app/
├── src/
│   ├── stores/
│   │   ├── calibrationStore.ts    # Calibration modal state
│   │   └── imageStore.ts          # Image and grid state
│   ├── components/
│   │   ├── CalibrationModal/
│   │   │   ├── CalibrationModal.tsx  # 7-step wizard
│   │   │   └── CalibrationCanvas.tsx # Interactive canvas
│   │   └── Workspace/
│   │       └── GridOverlay.tsx    # Grid rendering
│   ├── utils/
│   │   └── imageRotation.ts       # Image rotation utility
│   └── hooks/
│       └── useProcessing.ts       # Calibration loading
├── backend/
│   ├── calibrations/              # Saved calibration JSON files
│   │   └── [template-id].json
│   └── pipeline/
│       └── calibration_processor.py  # Calibration save/load
└── src-tauri/
    └── src/lib.rs                 # Tauri commands
```

---

## Summary

Key features of this calibration system:

1. **Image-First Rotation**: Skewed images are rotated before calibration continues, ensuring all coordinates are in a corrected reference frame

2. **Straight Grid Lines**: After rotation, horizontal lines are perfectly horizontal; only vertical lines have curvature

3. **Anchor-Based Transform**: Rotation always occurs around the first clicked point, preventing coordinate drift

4. **Template Reuse**: Once calibrated, a template can be quickly aligned on new images with just 2 clicks

5. **Visual Feedback**: Real-time preview during slider adjustments makes calibration intuitive
