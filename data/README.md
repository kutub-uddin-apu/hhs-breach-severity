# Data

The raw data is public but not stored in this repository.

1. Go to the HHS Office for Civil Rights Breach Portal: https://ocrportal.hhs.gov/ocr/breach/
2. Export **both** lists as CSV:
   - "Cases Currently Under Investigation"
   - "Archive"
3. Save both files in this `data` folder.

The notebook reads every CSV or Excel file in this folder, combines them and removes duplicate records (same organization, submission date and number affected). The data used in the study was retrieved on November 9, 2026.
