# 📄 Resume Extraction Agent

An AI-powered Resume Extraction Agent that converts unstructured PDF resumes into structured candidate profiles using **Google Gemini**, **LangChain**, **FastAPI**, and **Pydantic**.

This project is designed as a modular microservice that extracts key candidate information, normalizes skills, validates the response, and returns a standardized JSON schema suitable for recruitment and talent intelligence systems.

---

## 🚀 Features

- 📄 Extracts information from PDF resumes
- 🤖 AI-powered information extraction using Google Gemini
- 🔗 Built with LangChain for structured LLM interactions
- 🧠 Automatically normalizes skill names
- ✅ Validates extracted data using Pydantic
- ⚡ FastAPI REST API for easy integration
- 📦 Returns standardized JSON output
- 🔌 Easy to integrate into larger recruitment pipelines

---

## 🛠️ Tech Stack

- Python 3.11+
- FastAPI
- LangChain
- Google Gemini
- PyMuPDF (fitz)
- Pydantic
- python-dotenv

---

## 📂 Project Structure

```
resume-agent/
│
├── main.py             # FastAPI application
├── agent.py            # Resume extraction logic
├── schemas.py          # Pydantic models
├── requirements.txt
├── .env.example
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/resume-agent.git
cd resume-agent
```

### Create a virtual environment

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=your_gemini_api_key
```

You can obtain a Gemini API key from:

https://aistudio.google.com/app/apikey

---

## ▶️ Run the Application

```bash
uvicorn main:app --reload
```

The API will be available at

```
http://127.0.0.1:8000
```

Swagger Documentation

```
http://127.0.0.1:8000/docs
```

---

# 📡 API Endpoint

## POST `/extract-resume`

Accepts a PDF resume and returns structured candidate information.

### Request

Content-Type

```
multipart/form-data
```

Parameter

| Name | Type | Required |
|------|------|----------|
| resume | PDF File | ✅ |

---

## Example using cURL

```bash
curl -X POST "http://127.0.0.1:8000/extract-resume" \
-F "resume=@resume.pdf"
```

---

# 📥 Sample Response

```json
{
  "candidate_id": null,
  "full_name": "John Doe",
  "headline": "Machine Learning Engineer",
  "emails": [
    "john@gmail.com"
  ],
  "phones": [
    "+919876543210"
  ],
  "location": "Chennai, India",
  "summary": "Machine Learning Engineer with 3 years of experience in AI and backend development.",
  "skills": [
    {
      "name": "Python",
      "source": "resume"
    },
    {
      "name": "Machine Learning",
      "source": "resume"
    },
    {
      "name": "TensorFlow",
      "source": "resume"
    },
    {
      "name": "FastAPI",
      "source": "resume"
    }
  ],
  "experience": [],
  "education": [],
  "provenance": "resume"
}
```

---

# 🧠 Skill Normalization

The agent automatically converts different representations of the same skill into a standardized format.

| Resume Skill | Normalized Skill |
|--------------|------------------|
| ML | Machine Learning |
| Machine learning | Machine Learning |
| Tensor Flow | TensorFlow |
| Py Torch | PyTorch |
| Fast API | FastAPI |
| JS | JavaScript |
| ReactJS | React |
| Node | Node.js |
| C Sharp | C# |

Duplicate skills are automatically removed.

---

# 🔄 Workflow

```
PDF Resume
      │
      ▼
Text Extraction
(PyMuPDF)
      │
      ▼
Google Gemini
(LangChain)
      │
      ▼
Extract Candidate Details
      │
      ▼
Normalize Skills
      │
      ▼
Validate using Pydantic
      │
      ▼
Return Structured JSON
```

---

# 📌 Current Scope

This project focuses **only** on resume parsing and structured data extraction.

Included:

- Resume PDF parsing
- Candidate information extraction
- Skill normalization
- JSON validation
- REST API

Not Included:

- Candidate merging
- Multi-source profile aggregation
- Confidence scoring
- Duplicate profile detection
- Authentication
- Database
- Frontend

---

# 🎯 Use Cases

- Applicant Tracking Systems (ATS)
- Recruitment Platforms
- HR Automation
- Resume Screening
- Candidate Profile Generation
- Talent Intelligence Systems

---

# 🤝 Contributing

Contributions are welcome.

If you'd like to improve the project, feel free to fork the repository, create a feature branch, and submit a pull request.

---

# 📜 License

This project is released under the MIT License.

---

## 👨‍💻 Author

Developed as an AI-powered Resume Extraction Agent using **FastAPI**, **LangChain**, and **Google Gemini**.
