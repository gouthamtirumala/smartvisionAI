# SmartVisionAI

Accessibility assistant that helps visually impaired users understand images.

## Features
- Scene description (Google Gemini)
- Text extraction (Tesseract OCR)
- Text-to-speech (pyttsx3)

## Run
```bash
pip install -r requirements.txt
export GEMINI_API_KEY=your_key   # PowerShell: $env:GEMINI_API_KEY="your_key"
streamlit run vision2.py
```

Requires [Tesseract OCR](https://github.com/tesseract-ocr/tesseract). Set `TESSERACT_CMD` if it is not on PATH. Speech plays on the machine running the app.
