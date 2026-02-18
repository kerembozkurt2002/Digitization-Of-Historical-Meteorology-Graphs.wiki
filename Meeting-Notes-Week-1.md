# Meeting Notes — Thermogram Digitization (Week 1)

## Decisions
- First milestone: digitize thermogram charts.
- Implementation order: backend first, then frontend.
- Data formats vary: daily / 4-day / weekly.
- Upload flow will include a format selection (config-driven processing).

## Extraction Agreement (Example)
- Generate datapoints by sampling the curve along the x-axis.
- Each datapoint fields:
  - `x_pixel`, `y_pixel`, `time`, `value` (temperature)
- Daily chart example: between 16:00–17:00, 15-min ticks → 16:00, 16:15, 16:30, 16:45, 17:00 (5 points).

## UI Requirements
- Display extracted datapoints overlaid on the original image.
- Provide an edit mode to manually adjust datapoints.

## Requested for Next Week
- Use case list
- Scenario list
- Mockup screens
- Backend needs list