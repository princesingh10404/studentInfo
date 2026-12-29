# Student Rank Finder

A lightweight single-page lookup app built from the supplied college student list PDF. Search by student name or admission number and see Class 10th marks, Class 12th marks, and JEE Main overall rank.

## Run it
- Open `index.html` in a modern browser. No installation or server is required.
- The app is self-contained; student lookup data is embedded in `index.html`. `students.json` is included as a separate extracted data file for reference.

## Data notes
- The app includes student name, admission number, branch, Class 10th marks, Class 12th marks, and JEE Main overall rank. Contact numbers and email addresses are excluded.
- Unavailable values are stored as `null` in `students.json` and displayed as `Not available` in the UI.
- Class 10th marks are not present in the supplied 2025–26 PDF, so `class10` is currently `null` for all 1,321 records. The UI automatically hides the Class 10th Marks metric on result cards (switching to a 2-column layout for Class 12th Marks and JEE Main Rank) while unavailable across all records, and restores it automatically in a 3-column layout once any record has Class 10th marks populated.
- Class 12th marks reflect the reported `12th (PCM) percentage` column in the PDF (including a few non-numeric or >100 source typos preserved as entered).
- Missing or non-integer JEE Main rank entries (e.g., percentiles or text such as `"5 lakh"`) are preserved faithfully as `null` or strings.
- PDF extraction and user-submitted form entries can contain source-data inconsistencies. Please verify any critical rank or marks against the original PDF.
