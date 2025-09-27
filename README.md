# 🩺 AI-Powered Medical Report Summarizer

This project extracts text from uploaded medical reports (scanned or typed) using **Tesseract.js** (OCR), and then generates simplified, patient-friendly summaries using **Google Gemini API**.

---

## ⚡ Features
- 📄 Upload medical report files (PDF/Image).
- 🔍 Extracts test names, values, and units using OCR.
- 🤖 Calls Google Gemini API for simplified explanations.
- 🧹 Cleans up JSON output and returns structured data (not just plain text).
- 🔒 Environment variables for secure API keys.

---

## 📂 Project Structure
/project-root
├── controllers/
│ └── summaryFileController.js # Handles OCR + summary
├── utils/
│ └── geminiClient.js # Handles Gemini API call
├── .env # API keys and configs
├── package.json
└── README.md

yaml
Copy code

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/your-username/medical-report-summarizer.git
cd medical-report-summarizer
2. Install dependencies
bash
Copy code
npm install
3. Set up environment variables
Create a .env file in the root folder:

env
Copy code
GEMNI_API_KEY=your_gemini_api_key
GEMNI_API=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent
FOR_FILE_PRESCRIPTION_PROMPT="Summarize the following medical test results into structured JSON with summary and test details:"
4. Run the server
bash
Copy code
npm run server
📡 API Endpoint
POST /api/summary/file
Request: multipart/form-data (file upload)

file: The medical report file (PDF/Image)

Response: JSON object with summary + test results.

Example Response:

json
Copy code
{
  "summary": "CBC results show a low hemoglobin level and a high white blood cell count.",
  "test_results": [
    {
      "test": "Hemoglobin",
      "result": "10.2",
      "unit": "g/dL",
      "normal_range": "13.5-17.5 g/dL (Male), 12.0-15.5 g/dL (Female)"
    },
    {
      "test": "White Blood Cell Count (WBC)",
      "result": "11,200",
      "unit": "/uL",
      "normal_range": "4,500-11,000 /uL"
    }
  ]
}
🛠 Tech Stack
Node.js + Express (Backend)

Tesseract.js (OCR)

Google Gemini API (Summarization)

Multer (File uploads)

dotenv (Environment variables)

🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to change.
