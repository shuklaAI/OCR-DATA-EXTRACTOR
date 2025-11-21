OCR Data Extractor

A minimal, practical OCR extraction tool built using Python, Flask, and Tesseract.
It allows users to upload images or PDFs and extract text instantly through a simple web interface or API.

Features

Extracts text from images (PNG/JPG) and PDFs

Uses pytesseract for OCR processing

Web interface powered by Flask

Optional Streamlit UI version included

Clean, modular code structure

Supports deployment on platforms like Render / Heroku / Railway

Project Structure
.
├── flask_ocr_extractor.py      # Main Flask server
├── streamlit.py                # Streamlit interface (optional)
├── requirements.txt            # Python dependencies
├── runtime.txt                 # Runtime version for deployment
└── .gitignore                  # Standard Python ignores

Installation
1. Clone the repository
git clone <your-repo-url>
cd ocr-data-extractor

2. Install dependencies
pip install -r requirements.txt

3. Install Tesseract

Make sure Tesseract OCR is installed on your system:

Windows

Download installer:
https://github.com/tesseract-ocr/tesseract

Linux (Ubuntu)
sudo apt install tesseract-ocr

MacOS
brew install tesseract

Usage
Run Flask App
python flask_ocr_extractor.py

Run Streamlit Version
streamlit run streamlit.py

API Usage
POST /extract

Send an image or PDF file to extract text.

Example (cURL):
curl -X POST -F "file=@image.jpg" http://localhost:5000/extract

Deployment

This project includes:

runtime.txt → for Python version lock

requirements.txt → for dependency management

Works on:

Render

Railway

Heroku

VPS

Requirements

Python 3.8+

Tesseract OCR

Flask

pytesseract

pdf2image

Pillow

Notes

PDF extraction relies on converting pages to images.

Accuracy depends fully on image quality and Tesseract limitations.