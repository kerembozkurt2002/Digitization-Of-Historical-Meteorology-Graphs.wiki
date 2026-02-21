# Use Cases

<details>
<summary><strong>UC1 — Upload Chart & Select Format</strong></summary>

- **Primary actor:** User  
- **Goal:** Create a dataset by uploading a chart image and selecting the correct chart format.  
- **Preconditions:**
  - User has a supported image file (e.g., `.tiff`).
- **Trigger:** User chooses to upload a new chart.
- **Main success flow:**
  1. User uploads the chart file.
  2. System validates file type/size and stores the raw file.
  3. User selects chart format: Daily / 4-day / Weekly.
  4. System creates a dataset record with the selected format.
- **Postconditions (success):**
  - Dataset exists with stored raw file + selected format metadata.

</details>

<details>
<summary><strong>UC2 — Configure & Run Digitization (Process)</strong></summary>

- **Primary actor:** User  
- **Goal:** Generate datapoints from the chart using format-specific configuration.  
- **Preconditions:**
  - A dataset exists (UC1 completed).
  - A default config is available for the selected format.
- **Trigger:** User clicks “Process / Run”.
- **Main success flow:**
  1. System displays the default config for the selected format.
  2. User confirms or edits the config (optional).
  3. User starts processing.
  4. System preprocesses the image as needed (e.g., normalization/deskew/crop).
  5. System detects the curve and samples along the x-axis.
  6. System generates datapoints with fields: `x_pixel`, `y_pixel`, `time`, `value`.
  7. System stores results, run status, and logs.
- **Postconditions (success):**
  - A completed run exists with stored datapoints + logs (and possibly generated overlay assets).

</details>

<details>
<summary><strong>UC3 — Review Results (Overlay Visualization)</strong></summary>

- **Primary actor:** User  
- **Goal:** Visually validate extracted datapoints on top of the original chart.  
- **Preconditions:**
  - A run exists with datapoints (UC2 completed at least partially).
- **Trigger:** User opens the dataset review screen.
- **Main success flow:**
  1. System loads the original chart image.
  2. System renders overlay (points and/or curve) from stored datapoints.
  3. User inspects datapoints (e.g., click/hover shows time/value).
- **Postconditions (success):**
  - User has reviewed results and can decide next steps (edit/export).

</details>

<details>
<summary><strong>UC4 — Edit Datapoints (Manual Correction)</strong></summary>

- **Primary actor:** User  
- **Goal:** Correct extracted datapoints to match the chart.  
- **Preconditions:**
  - Review view is available with datapoints loaded (UC3).
- **Trigger:** User enters “Edit mode”.
- **Main success flow:**
  1. User selects a datapoint (or a location) to modify.
  2. User performs an edit operation:
     - move point (pixel position), or
     - change `time` and/or `value`, or
     - add a new point, or
     - delete a point.
  3. System validates the change (schema/range rules).
  4. System saves the edited datapoint set (versioned or flagged as “edited”).
  5. System updates the overlay accordingly.
- **Postconditions (success):**
  - An edited version of datapoints exists for the dataset/run.

</details>

<details>
<summary><strong>UC5 — Export Data (CSV/JSON)</strong></summary>

- **Primary actor:** User  
- **Goal:** Download the digitized dataset in a machine-readable format.  
- **Preconditions:**
  - Datapoints exist (raw and/or edited) (UC2/UC4).
- **Trigger:** User selects “Export”.
- **Main success flow:**
  1. User selects export format (CSV or JSON) and version (raw vs edited, if applicable).
  2. System generates the export file.
  3. User downloads the file.
- **Postconditions (success):**
  - Export file is produced and downloaded by the user.

</details>

<details>
<summary><strong>UC6 — Re-run Digitization (Iterate on Format/Config)</strong></summary>

- **Primary actor:** User  
- **Goal:** Improve results by reprocessing the same chart with different format/config settings.  
- **Preconditions:**
  - Dataset exists with stored original image (UC1).
- **Trigger:** User chooses “Re-run” and updates format/config.
- **Main success flow:**
  1. User updates format and/or config for a new run.
  2. User starts processing.
  3. System creates a new run/version and executes digitization (same as UC2).
  4. System stores new results alongside previous runs.
- **Postconditions (success):**
  - Multiple runs/versions exist for comparison and selection.

</details>