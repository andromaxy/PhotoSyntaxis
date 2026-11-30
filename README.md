# PhotoSyntaxis

PhotoSyntaxis is a single-file, offline-first browser application for batch image renaming, chronological organization, format standardization, size-based compression, and ZIP bundling. It runs locally in the browser with no backend server required and supports both Greek (`el`) and English (`en`) interfaces.

## Purpose & Background

PhotoSyntaxis was created as an independent utility to streamline the workflow of the **Conservation Laboratory of the National Library of Greece**, eliminating the need to manually rename and resize image files one by one before uploading them into their Conservation Database.

*Disclaimer: This is an independent, open-source project and is not an official commission, product, or endorsed software of the National Library of Greece.*

## Privacy & Local Processing

**No images are ever uploaded to any server or cloud.** Although PhotoSyntaxis is hosted as a static web page, all file reading, EXIF metadata parsing, resizing, format conversion, and ZIP archiving happen **100% locally inside your web browser's memory**.

- Zero network transmission of image files or metadata.
- Works completely offline once loaded in your browser (or when opened locally from disk).
  
## Key Features

- **Batch Image Selection & Ordering**
  - Add images via file picker or drag-and-drop onto the selection list.
  - Select single or multiple items (`Ctrl`/`Cmd` + click, `Shift` + click, or `Ctrl`/`Cmd` + `A`), remove selected items, clear all, drag-and-drop rows to reorder, or nudge selected rows with `Alt` + `↑`/`↓`.
  - Automatically sort newly added images chronologically by date (configurable in settings) or reset manual ordering with **Sort Chronologically**.
- **EXIF Date Extraction & Date Management**
  - Reads `DateTimeOriginal` (tag `36867`) and `DateTime` (tag `306`) from JPEG EXIF metadata (`DDMMYYYY`).
  - Prompts for manual `DDMMYYYY` dates when metadata is missing, with an option to apply a date to all remaining undated images.
  - **Bulk Edit Dates on Selected Rows:** Click the date badge when multiple rows are selected (or edit a single row) to apply a `DDMMYYYY` date across all selected rows at once.
  - **Filter & Jump to Missing Dates:** Toggle **Missing Date Only** to filter undated images or use **Next Missing Date** to cycle through and highlight undated items.
- **Configurable Naming Layout & Live Preview**
  - Configure classification prefix code, element order (`code`, `date`, `numbering`), separator (`_`, `-`, `.`, or none), date format (`DDMMYYYY`, `YYYYMMDD`, `MMDDYYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`), numbering style/padding/start number, and automatic duplicate disambiguation (`_dup1`, `_dup2`, ...).
  - Live output filename preview in the main panel and in the Advanced settings tab.
- **Hover Thumbnail Preview with Dimensions & Date Source**
  - Hover over list items (when enabled in settings) to view a thumbnail preview, file size, `width × height` dimensions for browser-renderable images, and the date source (`EXIF DateTimeOriginal`, `EXIF DateTime`, `Manual entry`, or `Missing`).
- **Target Output Format, Compression & ZIP Export**
  - Choose a target output format (**Keep Original**, **JPEG**, **WebP**, or **PNG**) in Settings.
  - Optionally compress images exceeding the configured MB limit (`0.1–100 MB`, default `3.9 MB`) using either dimension-preserving or size-priority stepping while preserving JPEG EXIF/metadata segments and updating date tags.
  - Bundle multiple processed files into a ZIP archive (`JSZip` loaded from `./jszip.min.js` with CDN fallback) using a customizable ZIP filename pattern (`{code}`, `{date}`, `{count}`) or download files individually.
- **Bilingual UI & Local Persistence**
  - Switch between Greek (`el`) and English (`en`) at any time.
  - Language preference and settings are stored in `localStorage`.

