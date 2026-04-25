# Curve Extraction Algorithm Summary

## Overview

The curve extraction system evolved through three iterations:

1. **Full Image Viterbi DP** - Failed (grid interference, no color awareness)
2. **Sliding Window Viterbi DP** - Failed (boundary artifacts, error propagation)
3. **Color-Based Masking** - Success (template-specific color rules)

**Key Insight:** Don't search for optimal paths through gradients. Instead, identify curve pixels by color, then connect them.

---

## Algorithm Comparison

| Aspect | Viterbi DP | Color Masking |
|--------|-----------|---------------|
| Approach | Find lowest-cost path | Filter by RGB rules |
| Grid Lines | Competes with curve | Excluded by color |
| Speed | O(W×H×transitions) | O(W×H) single pass |
| Template Support | One-size-fits-all | Custom profiles |
| Debug | Opaque | Visual (show mask) |

---

## 1. Full Image Viterbi DP (Failed)

```
Input Image → Edge Detection → Cost Matrix → DP Forward Pass → Backtrack → Output Path
```

### Why It Failed

- **Grid interference:** Grid lines create strong edges, DP follows them
- **No color awareness:** Uses intensity only, can't distinguish ink from grid
- **Single path:** Can't handle discontinuities or multi-day wrapping
- **Slow:** O(W×H) for 3600×1500 = 5.4M operations per column

### Example Failure

```
Grid Line:  ═══════════════════════════════
Curve:      ~~~~~~~~~~~~~~~~~~~~~~~~~~~
Result:     ═══════════════════════════════  ← DP follows grid (lower cost)
```

---

## 2. Sliding Window Viterbi DP (Failed)

```
For each window:
  Extract ROI → Run local DP → Get path end Y → Slide window to new Y center
```

**Improvement:** Smaller search space, follows y_hint.

### Why It Still Failed

| Problem | Effect |
|---------|--------|
| Window boundary artifacts | Path ends at arbitrary Y, next window forced to start there |
| Error propagation | One wrong window corrupts all subsequent windows |
| Still no color awareness | Grid lines inside window still confuse the algorithm |
| No optimal window size | Small = loses curve; Large = same as full DP |

### Example: Y-Hint Drift

```
Window 1: Correct (y=400)  ████████░░░░░░░░░░░░░░░░░░░░
Window 2: Jumps to grid    ░░░░░░░░████████░░░░░░░░░░░░  ← wrong
Window 3: Continues wrong  ░░░░░░░░░░░░░░░░████████░░░░  ← propagated
```

---

## 3. Color-Based Masking (Current)

### Core Algorithm

```python
# Step 1: Apply RGB color rules
mask = (
    (R - G >= 22) &           # Reddish (ink vs yellow grid)
    (R - B >= 5) &            # Not pure blue
    (maxc >= 85) &            # Not too dark
    (maxc <= 245) &           # Not too bright
    (saturation >= 28)        # Has color (not gray grid)
)

# Step 2: For each column, find median Y of mask pixels
# Step 3: Smooth and filter outliers
```

### Why It Works

- **Grid excluded by color:** Yellow/green/orange grids have different RGB ratios than pink/red ink
- **No path optimization needed:** Once we know which pixels are ink, just average them
- **Template-specific:** Different ink types (pencil, blue ink) get custom profiles

---

## Template Color Profiles

| Template | Ink Type | Key Detection Rule |
|----------|----------|-------------------|
| **Default** | Pink/red pen | R-G ≥ 22, sat ≥ 28 |
| **gunluk-1** | Faint pencil | Grayscale: sat ≤ 35, dark |
| **gunluk-2** | Very faint pencil | Grayscale: sat ≤ 30, very dark |
| **gunluk-3** | Blue/black ink | R-G ≤ 30, low saturation |

### Profile Parameters

```
                 Default   gunluk-1   gunluk-2   gunluk-3
max_intensity      245        180        160        150
min_intensity       85         40         30          0
rg_diff_min        +22        -15        -20        -30
rg_diff_max       +255        +20        +25        +30
sat_min             28          0          0          0
sat_max            255         50         45         60
grayscale_detect    NO        YES        YES         NO
```

### Detection Improvement

| Template | Default Profile | Custom Profile | Improvement |
|----------|-----------------|----------------|-------------|
| gunluk-1 | 10,054 px | 22,485 px | 2.2× |
| gunluk-2 | 545 px | 10,057 px | **18.5×** |
| gunluk-3 | 5,445 px | 25,766 px | 4.7× |

---

## Current Pipeline Flow

```
┌─────────────────────────────────────────────────────────────┐
│ 1. LOAD COLOR PROFILE                                       │
│    template_id → get_color_profile() → ColorProfile         │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. CREATE COLOR MASK                                        │
│    Apply RGB rules from profile                             │
│    Optional: Grayscale detection for pencil                 │
│    Output: Binary mask (255 = curve pixel)                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. APPLY BOUNDS                                             │
│    X: Starting/ending points OR first/last grid line        │
│    Y: From calibration horizontal lines                     │
│    Adaptive Y-band tracking                                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. PER-COLUMN PROCESSING                                    │
│    For each X: median Y of curve pixels                     │
│    Build reference curve (wide median + Gaussian)           │
│    Refine: Keep only points within ±40px of reference       │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 5. FINAL SMOOTHING                                          │
│    MAD outlier removal (4σ)                                 │
│    Moving median (k=31)                                     │
│    Gaussian smooth (k=61, σ=12)                             │
│    Max Y-jump filter                                        │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 6. OUTPUT                                                   │
│    Sample at 5px intervals                                  │
│    Gap interpolation (max 40px)                             │
│    Return: List[CurvePoint(x, y)]                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Manual Editing Features

| Feature | Description |
|---------|-------------|
| **Point Drag** | Drag points with Gaussian influence on neighbors |
| **Multi-select** | Ctrl+drag box to select multiple points |
| **Delete** | Backspace to remove selected points |
| **Refine Area** | Re-extract curve in selected rectangle |
| **Manual Draw** | Freehand draw with light smoothing |

### Starting/Ending Points (2-Click Flow)

```
Click 1: Starting point (x₁, y₁) → Where curve begins
Click 2: Ending point (x₂, y₂)   → Where curve ends
```

- Defines extraction X bounds
- Provides y_hint for adaptive tracking
- Multiple segments supported

---

## Key Lessons Learned

### Why Viterbi DP Failed

1. **Color blindness:** Grayscale intensity can't distinguish red ink from brown grid
2. **Local minima:** Grid lines often have lower cost than faded ink
3. **Error cascade:** One wrong decision propagates through entire path
4. **Window boundaries:** Artificial discontinuities at segment joins

### Why Color Masking Works

1. **Physics-based:** Ink and grid have genuinely different RGB compositions
2. **Template-aware:** Custom profiles for pencil, blue ink, pink ink
3. **Robust to noise:** Median/mean naturally handles outliers
4. **Debuggable:** Can visualize mask to understand detection issues

---

## When to Use Each Approach

| Scenario | Recommended |
|----------|-------------|
| Standard thermogram | Auto-extract (full automatic) |
| Poor contrast | Add starting/ending points |
| Grid same color as ink | Manual draw + light smoothing |
| New template type | Create custom ColorProfile |

---

## Why Not Deep Learning?

### Considered but Rejected

| Factor | Deep Learning | Color Masking |
|--------|---------------|---------------|
| **Training Data** | Needs 1000s of labeled examples | Zero training needed |
| **Template Variety** | Must retrain for new templates | Add one config file |
| **Interpretability** | Black box | Visible mask, tunable params |
| **Deployment** | Large model, GPU preferred | Runs on any CPU |
| **Development Time** | Weeks (labeling + training) | Hours (profile tuning) |
| **Failure Debugging** | Hard to understand | Adjust RGB thresholds |

### When DL Would Make Sense

- 50+ different template types where manual profiling is impractical
- Ink and grid are visually identical (same RGB) - need semantic understanding
- 10,000+ annotated training examples available
- Real-time performance not critical

### Current Reality

```
Color Masking:
├── ~90% automatic success rate
├── ~10% needs manual touch-up
├── Manual fallback available (draw mode)
└── Total time per image: seconds

Deep Learning:
├── Model training: weeks
├── Annotation labor: hundreds of hours
├── Maybe ~95% success rate?
├── Still needs manual fallback
└── Diminishing returns
```

**Conclusion:** The problem is well-defined enough that classical computer vision works. DL would be overengineering for this use case.

---

## Summary

The shift from **path optimization** to **pixel classification** was the breakthrough. Once we ask "which pixels are ink?" instead of "what's the optimal path?", the problem becomes much simpler.

```
OLD: Image → Find Path → Hope it's the curve
NEW: Image → Filter by Color → Connect the dots
```

---

*Document Version: 1.0 | Last Updated: 2025-04-25*
