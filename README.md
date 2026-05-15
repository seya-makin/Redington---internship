Receipt Extractor :
This project is an automated tool designed to extract key information from PDF receipts and documents and organize them into a structured format for easy viewing.

How it works :

The application uses a combination of Python libraries and AI to process documents. It takes a PDF file as input, reads the contents using OCR and PDF parsing, and then uses the Gemini API to understand and categorize the data. The results are displayed in a clean 6x6 grid layout on a web interface.

Features :

Multi Format Parsing uses PyMuPDF and pdfplumber to handle different types of PDF structures

AI Powered Extraction leverages google generativeai to identify dates amounts and merchants accurately

Web Interface built with Flask and Flask-CORS to provide a simple user experience

Cloud Ready designed to run in environments like Google Colab with local tunneling

Technical Stack :

Language Python

Web Framework Flask

AI Model Google Gemini

Document Processing PyMuPDF pdfplumber Tesseract OCR

Setup :

To run this notebook you will need a Google Gemini API key. Once the notebook is running it will provide a public URL where you can upload your PDF files to see the extraction in real time.
