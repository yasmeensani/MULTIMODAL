# 📄 Gemini Document Analyzer

A simple AI-powered document analyzer built with **Gradio** and **Google Gemini 2.5 Flash**.

## Features

- 📄 Extract text from PDF and image files
- 📝 Summarize documents
- ❓ Ask questions about the uploaded document
- 🔊 Generate an audio summary

## Technologies Used

- Python
- Gradio
- Google Gemini API
- gTTS

## Installation

1. Clone the repository:

```bash
git clone https://github.com/yasmeensani/Gemini-Document-Analyzer.git
cd Gemini-Document-Analyzer
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Set your Gemini API key:

```bash
export Gemini_API="YOUR_API_KEY"
```

(For Windows, use `set Gemini_API=YOUR_API_KEY`.)

4. Run the application:

```bash
python app.py
```

The app will open at **http://localhost:7860**.

## How to Use

1. Upload a PDF or image.
2. Choose one of the available actions:
   - Extract Text
   - Summarize Document
   - Generate Audio Summary
3. Enter a question and click **Answer Question** to query the document.

## License

This project is licensed under the MIT License.
