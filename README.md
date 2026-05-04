# Playwright Automation Testing - Pixelssuite

## Student ID
IT23863552

## Module
IT3040 - ITPM Semester 1

## Assignment
Functional and Usability Testing of Pixelssuite Website

## Description
This project contains automated UI test cases built with Playwright (Python) to validate selected Pixelssuite website workflows.

The current automation script verifies image upload and preview behavior on the Pixelssuite conversion page.

## Features Tested (Assignment Scope)
- Image Resizing
- PDF Editing
- Cropping
- Compression
- Image Format Conversion
- Color Picker
- Meme Generator
- Image Rotation
- Image Flipping
- Document Conversion

## Current Automated Scenario in This Repository
- Upload a PNG file to Pixelssuite
- Detect whether a preview is visible
- Capture a screenshot of the result
- Append execution details to a CSV report

## Tech Stack
- Python 3.9+
- Playwright for Python
- Chromium browser (installed via Playwright)

## Project Structure
```text
test_automation_ui/
|- image_preview_test.py
|- sample.png
|- execution_results.csv
|- results/
`- README.md
```

## Setup Instructions

1. Create and activate a virtual environment (recommended)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies

```powershell
pip install playwright
```

3. Install browser binaries for Playwright

```powershell
playwright install chromium
```

## Run the Test

Default run:

```powershell
python image_preview_test.py
```

Run headless:

```powershell
python image_preview_test.py --headless
```

Run with custom settings:

```powershell
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --png "sample.png" --out-dir "results" --csv "execution_results.csv" --timeout-ms 60000 --slow-mo-ms 0
```

## Command Line Options
- `--url`: Target page URL (default: `https://www.pixelssuite.com/convert-to-png`)
- `--png`: Path to PNG file for upload (default: `sample.png`)
- `--out-dir`: Folder for screenshots (default: `results`)
- `--csv`: CSV result file path (default: `execution_results.csv`)
- `--headless`: Run browser in headless mode (default: headed)
- `--timeout-ms`: Timeout in milliseconds (default: `60000`)
- `--slow-mo-ms`: Slow motion delay between Playwright actions (default: `0`)

## Output
After execution, the script produces:
- A screenshot in the `results/` folder (`preview_pass.png`, `preview_fail.png`, or `preview_error.png`)
- A CSV row in `execution_results.csv` with:
	- File type
	- File path
	- Preview detection status
	- Pass/Fail status
	- Screenshot path

## Notes
- If the specified PNG file is missing, the script auto-generates a minimal PNG file.
- The target web page may change over time, which can affect selector behavior and test results.
