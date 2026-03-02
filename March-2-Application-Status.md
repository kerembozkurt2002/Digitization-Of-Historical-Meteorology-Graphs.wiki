# Thermogram Digitization Application - Current Status

## Overview

This application digitizes historical meteorology thermogram charts by detecting grid lines, calibrating coordinates, and extracting temperature data from scanned images.

**Tech Stack:**
- Frontend: React + TypeScript + Vite
- Desktop: Tauri (Rust)
- Backend: Python (sidecar process)
- State Management: Zustand

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Tauri Desktop App                        │
├─────────────────────────────────────────────────────────────┤
│  React Frontend                │  Python Backend (Sidecar)  │
│  ├── ImageViewer               │  ├── Preprocessor          │
│  ├── GridOverlay (Canvas)      │  ├── Dewarper              │
│  ├── CalibrationPanel          │  ├── Calibrator            │
│  └── Sidebar Controls          │  ├── Segmenter             │
│                                │  ├── Digitizer             │
│                                │  └── Validator             │
└─────────────────────────────────────────────────────────────┘
```

---

## Features Status

### ✅ Working Features

#### 1. Image Loading
- Supports TIFF, PNG, JPG formats
- Handles old TIFF formats via Pillow
- Displays original image in workspace

#### 2. Client-Side Grid Rendering
- Canvas overlay (`GridOverlay.tsx`) for real-time line drawing
- No backend calls needed for slider adjustments
- Renders both horizontal and vertical lines

#### 3. Curvature Slider
- Adjusts vertical line curvature in real-time
- Formula: `x = a*(y² - yMid²) + b*(y - yMid) + xMid`
- Middle point stays fixed, top/bottom move
- Range: 0% (straight) to 100% (full detected curvature)

#### 4. V-Spacing Slider
- Adjusts spacing between vertical lines
- Range: 80% (tighter) to 120% (wider)
- Centered around the middle grid line

#### 5. Manual Calibration Inputs
- **Chart Type Selection:** Daily (24h), 4-Day (96h), Weekly (168h)
- **Temperature Range:** Min/Max temperature input (°C)
- **Start Hour:** Leftmost grid line hour (0-23)
- Reset to defaults button per chart type

#### 6. View Modes
- Original: No overlay
- Horizontal: Green horizontal lines only
- Vertical: Blue vertical lines only
- Combined: Both horizontal and vertical

#### 7. Backend Pipeline Structure
Six-stage modular pipeline (not all stages fully implemented):
1. Preprocessor - Image normalization, (denoising, contrast enhancement not active currently)
2. Dewarper - Grid detection and straightening
3. Calibrator - Pixel-to-coordinate mapping
4. Segmenter - Curve extraction
5. Digitizer - Data point extraction
6. Validator - Quality checks

---

### ⚠️ Partially Working Features

#### 1. Horizontal Line Detection
**Algorithm:** Adaptive Threshold + Morphological Operations
```python
# Process:
1. CLAHE contrast enhancement
2. Adaptive thresholding with multiple parameters:
   - Block sizes: [5, 7, 9, 11, 13, 15, 17]
   - C values: [1, 2, 3]
   - Both BINARY and BINARY_INV
3. Morphological opening with horizontal kernels
4. Row sum analysis for peak detection
5. Line grouping (group_distance=4)
```

**Issues:**
- Detects too many false positives on some images
- Misses real lines on others
- 105 parameter combinations make it unpredictable
- No color-based filtering (temperature curve interferes)

#### 2. Vertical Line Detection
**Algorithm:** Template-based curved line detection
```python
# Process:
1. Create vertical line mask using morphological operations
2. Sample y-positions to find x-coordinates of lines
3. Fit polynomial curves to detected points
4. Use consistent spacing to generate all grid lines
5. Apply barrel distortion model: x = a*y² + b*y + x₀
```

**Issues:**
- Detects too many lines (254 when ~168 expected for weekly)
- May detect temperature curve segments as vertical lines
- Curvature coefficients not always accurate

#### 3. Deskew/Rotation Correction
**Algorithm:** Row-by-row edge analysis
```python
# Process:
1. Sample rows across image height
2. Find first dark pixel (<240) from left and right
3. Fit lines to edge positions
4. Calculate rotation angle from slope
5. Apply rotation if angle > 0.02° and < 10°
```

**Issues:**
- Currently returns 0° for most images
- Grid lines are pixel-perfect on paper, but scan is rotated
- Algorithm finds the drawn grid edge, not actual content rotation

---

### ❌ Not Working / Not Implemented

#### 1. Consistent Detection Across Images
- Different scans produce wildly different results
- No adaptive parameters based on image characteristics
- No color-based grid isolation

#### 2. Temperature Curve Extraction
- Segmenter module exists but not integrated
- No curve color detection
- No curve tracing algorithm active

#### 3. Data Point Digitization
- Digitizer module exists but not integrated
- No pixel-to-temperature conversion active
- No data export functionality

#### 4. Validation & Quality Checks
- Validator module exists but not integrated
- No out-of-range detection
- No confidence scoring

#### 5. Batch Processing
- No multi-file processing
- No progress tracking for batches

---

## Algorithm Details

### Preprocessing Pipeline

```python
class Preprocessor:
    def process(self, image):
        # 1. Normalize color space and bit depth
        normalized = self._normalize(image)

        # 2. Deskew (rotation correction) - CURRENTLY NOT WORKING
        deskewed, angle = self._deskew(normalized)

        # 3. Denoise with bilateral filter
        denoised = self._denoise(deskewed)

        # 4. Enhance contrast with CLAHE in LAB space
        enhanced = self._enhance_contrast(denoised)

        # 5. Detect ROI (region of interest)
        roi_bounds = self._detect_roi(enhanced)

        return PreprocessResult(...)
```

### Grid Detection

**Horizontal Lines:**
- Uses adaptive thresholding with 7 block sizes × 3 C values = 21 combinations
- Both binary and inverse binary = 42 threshold images
- 5 different kernel widths for morphological operations
- Total: 210 detection attempts per image
- Groups nearby detections within 4 pixels

**Vertical Lines:**
- Creates vertical mask using morphological operations
- Traces lines at multiple y-positions
- Fits quadratic polynomial for curvature
- Coefficients stored as `curve_coeff_a` and `curve_coeff_b`
- Client-side rendering uses these coefficients

### Curve Coefficients

The vertical lines follow barrel distortion pattern:
```
x = a * (y² - yMid²) + b * (y - yMid) + xMid

Where:
- a: Quadratic coefficient (curvature strength)
- b: Linear coefficient (tilt)
- xMid: X position at vertical center
- yMid: Image height / 2
```

---

## Manual Controls

| Control | Location | Purpose |
|---------|----------|---------|
| Chart Type | CalibrationPanel | Select daily/4-day/weekly |
| Temp Min/Max | CalibrationPanel | Set temperature range |
| Start Hour | CalibrationPanel | Set leftmost grid hour |
| Curvature Slider | CalibrationPanel | Adjust line curvature 0-100% |
| V-Spacing Slider | CalibrationPanel | Adjust vertical spacing 80-120% |
| View Mode | Toolbar | Toggle H/V/Combined overlay |
| Reset Defaults | CalibrationPanel | Reset to chart type defaults |

---

## Data Flow

```
1. User selects image file
   ↓
2. Tauri invokes Python sidecar: `preview` command
   ↓
3. Python backend:
   - Loads image (Pillow for TIFF compatibility)
   - Applies deskew (currently ineffective)
   - Detects horizontal lines
   - Detects vertical lines + curvature coefficients
   - Returns: line positions, image dimensions, curve coefficients
   ↓
4. Frontend stores in Zustand:
   - verticalLinePositions: number[]
   - horizontalLinePositions: number[]
   - curveCoeffA, curveCoeffB: number
   - imageWidth, imageHeight: number
   ↓
5. GridOverlay canvas renders lines using stored data
   ↓
6. User adjusts sliders → immediate re-render (no backend call)
```

---

## File Structure

```
thermogram-app/
├── src/
│   ├── components/
│   │   ├── Workspace/
│   │   │   └── GridOverlay.tsx    # Canvas line rendering
│   │   └── Sidebar/
│   │       └── CalibrationPanel.tsx # Manual controls
│   ├── stores/
│   │   └── imageStore.ts          # Zustand state
│   ├── hooks/
│   │   └── useProcessing.ts       # Backend communication
│   └── types/
│       └── index.ts               # TypeScript types
├── backend/
│   ├── main.py                    # CLI entry point
│   ├── pipeline/
│   │   ├── preprocessor.py        # Stage 1
│   │   ├── dewarper.py           # Stage 2 (grid detection)
│   │   ├── calibrator.py         # Stage 3
│   │   ├── segmenter.py          # Stage 4
│   │   ├── digitizer.py          # Stage 5
│   │   └── validator.py          # Stage 6
│   ├── configs/                   # Chart type configurations
│   ├── models/                    # Data models
│   └── utils/                     # Shared utilities
└── src-tauri/
    └── src/lib.rs                 # Rust/Tauri integration
```

---

## Known Limitations

1. **No automatic chart type detection** - User must select manually
2. **No automatic temperature range detection** - User must input manually
3. **Grid detection is not robust** - Works on some images, fails on others
4. **No undo/redo** for manual adjustments
5. **No data export** yet
6. **Single image processing only** - No batch support

---

## Recommended Improvements

### High Priority
1. Fix deskew algorithm to detect actual scan rotation
2. Implement color-based grid isolation (separate grid from temperature curve)
3. Add expected spacing filter (use known grid count to filter false positives)
4. Reduce horizontal detection parameter combinations

### Medium Priority
1. Implement curve extraction (segmenter integration)
2. Add data point digitization (digitizer integration)
3. Add CSV/JSON export

### Low Priority
1. Batch processing
2. Automatic chart type detection
3. Machine learning-based detection

---

## Version History

- **v0.1** - Initial pipeline structure
- **v0.2** - Client-side grid rendering with sliders
- **Current** - Grid detection partially working, needs refinement

---

*Last updated: March 2, 2026*
