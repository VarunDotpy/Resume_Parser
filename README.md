# Resume Key Field Extraction & Visualization Pipeline
A structural data extraction tool that identifies contact information from resume PDFs and verifies coordinates using bounding box visualization. Built with PyMuPDF and OpenCV.

## What It Does
* **PDF structural analysis**: Extracts text blocks and granular word coordinates.
* **Regex pattern matching**: Identifies phone numbers and contact details automatically.
* **Coordinate Mapping**: Converts document space coordinates to pixel space for image processing.
* **Visual Verification**: Draws real-time bounding boxes on an image representation of the resume to confirm extraction accuracy.

## Pipeline Architecture
PDF Upload
↓
`fitz.open()` & `get_text('blocks')` → Structural metadata + Paragraphs

↓

Regex Search (`re`)

├── Primary: `phone_pattern` search within text blocks
└── Secondary: List population for validation

↓

Localization
└── `get_text('words')` → Match string vs word-level bboxes

↓

Visualization
└── OpenCV (`cv2`) → Draw green bboxes on page pixmap


## Tech Stack
* **Python 3**
* **PyMuPDF (fitz)** — Text extraction, coordinate mapping, and metadata analysis.
* **OpenCV (cv2)** — Image manipulation and visual bounding box drawing.
* **Pillow (PIL)** — Conversion between PDF pixmaps and image arrays.
* **re** — Regular expression engine for field pattern detection.
* **Google Colab** — Cloud-based development environment.

## Key Logic
### Field Extraction
We leverage `get_text('blocks')` to maintain logical reading order, then apply the regex `\d{3}[-.\s]?\d{3}[-.\s]?\d{4}` to find the phone number. 

### Coordinate Logic
Coordinates are retrieved as floats from PyMuPDF. Before visualization, these are mapped to integers to align with the pixel grid of the converted NumPy image array.

## Lessons Learned
* **Regex Specificity**: Ensure phone patterns handle different delimiters like dots, dashes, and spaces.
* **Coordinate Space**: Fitz uses a top-left origin (0,0) which matches OpenCV, simplifying the mapping process compared to standard PDF coordinates.
* **Environment Management**: Avoid installing `fitz` and `pymupdf` simultaneously to prevent namespace collisions.

## Author
Project by Varun - Focus on Document AI and Automation.
