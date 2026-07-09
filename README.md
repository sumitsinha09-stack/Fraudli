# 🛡️ FRAUDLI — Unified Scam Detection Platform

**FRAUDLI** is an advanced, multi-modal scam detection platform designed to protect users against sophisticated digital threats. It performs real-time analysis across SMS, Email, URLs, Voice calls, and Files, combining AI-powered classification (using local ML and LLMs) with deepfake detection and a human-in-the-loop feedback loop.

---

## 🚀 Features

### 🔍 Multi-Modal Detection Vectors
- **Text Analysis** — SMS & Email scam detection using NLP intent classification, stylometry analysis, and semantic similarity.
- **URL Analysis** — Sandboxed execution, SSL verification, WHOIS lookup, and heuristic checkers.
- **Voice Detection** — Real-time audio stream analysis, acoustic anomaly detection, and deepfake verification.
- **Video Detection** — AV synchronization analysis, facial artifact detection, and temporal consistency checks.
- **File Analysis** — YARA rule matching, signature checking, and malware analysis.
- **Email Analysis** — Header validation (SPF, DKIM, DMARC) and body-intent phishing classification.

### 🛡️ Security & Guardrails
- **Unified Threat Scoring** — Combines multiple detector inputs into a normalized risk score (0-100) with detailed component breakdowns.
- **Local ML Safeguard** — Off-line text classification using custom XGBoost models.
- **Shadow Guard** — Input sanitization middleware to block prompt injection attempts.
- **DLP (Data Loss Prevention) Guard** — Redacts sensitive personally identifiable information (PII) like credit cards, Aadhaar numbers, and API keys.
- **Vector Database (ChromaDB)** — Semantic matching against 50+ seeded common scam templates.

---

## 📋 Requirements

### Backend
- **Python 3.9+**
- FastAPI & Uvicorn
- ChromaDB
- XGBoost & Matplotlib
- Playwright (for URL sandboxing)
- SpeechBrain & Faster-Whisper (for acoustic analysis)

### Frontend
- **Node.js 18+**
- Next.js 16+ (React 19+)
- Tailwind CSS & Framer Motion

---

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/sumitsinha09-stack/Fraudli.git
cd Fraudli
```

### 2. Backend Setup
Create an environment file (`.env` in the `backend` directory) with optional keys:
```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Install python dependencies and run the server:
```bash
cd backend
pip3 install -r requirements.txt
python3 main.py
```
The backend API documentation will be available at [http://localhost:8000/docs](http://localhost:8000/docs).

### 3. Frontend Setup
Navigate to the frontend directory, install dependencies, and launch the Next.js development server:
```bash
cd ../frontend
npm install
npx next dev --webpack
```
> **Note:** We recommend running the dev server with the `--webpack` flag to bypass potential Turbopack runtime panics.

Access the interactive dashboard at [http://localhost:3000](http://localhost:3000).

---

## 👥 Contributors

- **sumitsinha09-stack** (Lead Developer & Maintainer)
