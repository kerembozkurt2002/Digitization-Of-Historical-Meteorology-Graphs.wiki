# Meeting Notes — Thermogram Digitization (Week 2)

## Decisions

- **Desktop application**: Chosen over web app for easier deployment and usage. The tool will be internal-only.
- **Processing pipeline order**:
  1. Grid detection (horizontal & vertical lines)
  2. Curve detection (temperature trace)
  3. Dewarp/flatten image to rectangular grid
  4. Data point extraction from flattened image
- **Manual input allowed**: User can provide manual calibration input when automatic detection is insufficient.
- **Implementation phase begins**: Core pipeline development starts this week.