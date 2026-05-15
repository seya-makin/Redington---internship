# Receipt Extractor

An automated tool designed to extract key information from PDF receipts and documents and organize them into a structured format for easy viewing and expense tracking.

### How it works
The application uses a combination of Python libraries and AI to process documents. It takes a PDF file as input, reads the contents using OCR and PDF parsing, and then leverages the Gemini API to understand and categorize the data. The extracted results are displayed in a clean 6x6 grid layout on a web interface.

### Features
* **Multi-Format Parsing:** Uses `PyMuPDF` and `pdfplumber` to handle different types of PDF structures and embedded text.
* **AI-Powered Extraction:** Leverages `google-generativeai` (Gemini) to identify dates, amounts, and merchants with high accuracy.
* **Web Interface:** Built with `Flask` and `Flask-CORS` to provide a simple, responsive user experience.
* **Cloud Ready:** Specifically designed to run in environments like Google Colab using local tunneling for the web server.

### Technical Stack
* **Language:** Python
* **Web Framework:** Flask
* **AI Model:** Google Gemini Pro
* **Document Processing:** PyMuPDF, pdfplumber, Tesseract OCR

### Setup & Installation

1. **Prerequisites:**
   * A Google Gemini API Key.
   * Python 3.x environment.

2. **Install Required Packages:**
   ```bash
   pip install flask flask-cors PyMuPDF pdfplumber google-generativeai

3. ### Running the Application
  * **Open the notebook** in Google Colab or your local environment.
  * **Input your Gemini API key** when prompted.
  * **Once the script is running**, it will provide a public URL.
  * **Click the URL** to access the web interface where you can upload your PDF files to see the extraction in real-time.

---
*Developed as a tool for automated financial document management.*
