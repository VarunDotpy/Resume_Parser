Resume Key Field Extraction & Visualization
A document automation pipeline designed to extract contact information from resume PDFs and visually verify their locations using bounding boxes. Built using PyMuPDF and OpenCV.

What It Does
PDF Ingestion: Uploads and reads resume files directly into the Colab environment.
Metadata Inspection: Automatically extracts PDF properties (Author, Creator, Dates).
Hierarchical Parsing: Breaks down documents into blocks and individual words with precise (x, y) coordinates.
Regex Intelligence: Uses targeted Regular Expressions to identify phone numbers across various formats.
Visual Bounding Boxes: Converts PDF pages into image arrays and uses OpenCV to draw green verification rectangles around detected fields.
Pipeline Architecture
Setup: Environment configuration with pymupdf and opencv-python.
PDF Parsing: fitz.open() → get_text('blocks') for structural analysis.
Extraction: re.search() applied to text blocks to populate phone_list.
Mapping: Sliding through get_text('words') to find the exact coordinates of the extracted string.
Visualization: Pixmap conversion → NumPy array conversion → cv2.rectangle drawing → Display.
Tech Stack
Python 3
PyMuPDF (fitz) — Text extraction and coordinate mapping
OpenCV (cv2) — Image processing and bounding box visualization
Pillow (PIL) — Image handling and array conversion
Regex (re) — Pattern matching for contact details
Key Functions & Logic
get_text('blocks'): Used to maintain paragraph structure and block indexing.
get_text('words'): Used for granular word-level coordinate extraction.
cv2.rectangle(): Used to draw the visual confirmation on the converted page image.
How to Run
Install dependencies: pip install pymupdf opencv-python numpy pillow.
Upload your resume when prompted by the files.upload() cell.
Run the Regex cell to find the phone number.
Execute the Visualization cell to see the phone number highlighted in green.
Author
Built as a project for PDF Structural Data Extraction.
