# ClariMed

⸻

🩺 ClariMed — Understand Your Medical Documents with AI

ClariMed is an AI-powered web platform that turns confusing medical documents — like hospital discharge summaries, lab reports, or clinical notes — into clear, simple, multilingual explanations that patients and caregivers can actually understand.

The platform breaks down jargon-heavy reports into plain-language summaries, explains complex terms, highlights red-flag warnings, provides actionable next steps, and can even read the results aloud — empowering people to make informed healthcare decisions confidently.

⸻

🚀 Features
	•	📤 Upload PDFs or Scans – Drag and drop medical documents securely.
	•	🔍 AI-Powered OCR & Analysis – Extract and interpret medical content using Google Cloud Vision + Gemini.
	•	📚 Plain-Language Explanations – Convert complex clinical language into 6th–8th grade reading level text.
	•	✅ Action Items & Red Flags – Receive a simple “What to do next” checklist and urgent warning signs.
	•	📖 Medical Glossary – Automatically explain complicated terms in context.
	•	🌎 Multilingual Support – Translate entire summaries into other languages (e.g., English ↔ Spanish) with one click.
	•	🔊 Voice Narration (Optional) – Listen to your summaries with human-like speech powered by ElevenLabs.
	•	☁️ Cloud-Powered & Secure – Built on Google Cloud Storage, Vision, Gemini, and Snowflake with strong privacy practices.

⸻

🧰 Tech Stack

🖥️ Frontend
	•	⚛️ React.js – User interface and component rendering
	•	🎨 Tailwind CSS / Material UI – Clean, responsive styling
	•	📡 Axios – Communicating with backend APIs

🔧 Backend
	•	🐍 Flask (Python) – RESTful backend API
	•	☁️ Google Cloud Storage – Secure file storage
	•	🔍 Google Cloud Vision – OCR text extraction from documents
	•	🧠 Gemini API (Google) – Text simplification, explanation, and translation
	•	🗄️ Snowflake – Knowledge retrieval and glossary generation
	•	🔊 ElevenLabs (Optional) – Natural-sounding text-to-speech narration

⸻

🧪 How It Works
	1.	📄 Upload a document – User uploads a PDF or scan of a medical report.
	2.	🧠 OCR Extraction – Google Cloud Vision extracts text from the uploaded file.
	3.	📚 Medical Context Retrieval – Snowflake provides key definitions, lab ranges, and related data.
	4.	🤖 AI Reasoning – Gemini analyzes the content and returns:
	•	Plain summary
	•	Key terms & definitions
	•	Actionable steps
	•	Red-flag warnings
	•	Disclaimers
	5.	🌐 Translation & Voice – Gemini translates results to the selected language; ElevenLabs can read them aloud.
	6.	📊 Display to User – React renders a clean, intuitive interface with all the processed information.

⸻

📁 Project Structure

ClariMed/
│
├── backend/                     # Flask backend
│   ├── app.py                  # Main Flask application (API routes)
│   ├── services/               # AI, OCR, and API integrations
│   │   ├── gcs.py             # Google Cloud Storage (signed URLs, upload)
│   │   ├── ocr.py             # Vision API OCR processing
│   │   ├── gemini.py          # Gemini reasoning, summarization, translation
│   │   ├── snowflake_client.py# Glossary & data retrieval
│   │   ├── elevenlabs.py      # Voice synthesis (optional)
│   │   └── validate.py        # Output validation
│   ├── prompts.py             # Prompt templates for Gemini API
│   ├── models.py              # Input/output schemas
│   ├── requirements.txt       # Python dependencies
│   └── .env.example           # Environment variable template
│
├── frontend/                   # React.js frontend
│   ├── public/                # Static assets
│   ├── src/                   
│   │   ├── App.js            # Main React component
│   │   ├── index.js          # Entry point
│   │   ├── components/       # Reusable UI components
│   │   │   ├── UploadCard.js       # Upload interface
│   │   │   ├── ResultPane.js       # Summary, glossary, action list
│   │   │   └── LanguageToggle.js   # Language switcher
│   │   ├── api/              # Axios API service
│   │   └── styles/           # CSS / Tailwind files
│   ├── package.json
│   └── .env.local.example
│
└── README.md                 # Project documentation


⸻

🧑‍💻 Local Development Setup

1. Clone the repository

git clone https://github.com/yourusername/ClariMed.git
cd ClariMed


⸻

2. Setup Backend (Flask)

cd backend
python -m venv .venv
source .venv/bin/activate       # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Fill in your keys and credentials
python app.py

Server will run on: http://localhost:5000

⸻

3. Setup Frontend (React.js)

cd frontend
npm install
cp .env.local.example .env.local
npm start

Frontend will run on: http://localhost:3000

⸻

🔑 Environment Variables

Backend (.env):

GOOGLE_APPLICATION_CREDENTIALS=/path/to/gcp-key.json
GCP_BUCKET_NAME=ClariMed-uploads
GEMINI_API_KEY=...
SNOWFLAKE_USER=...
SNOWFLAKE_PASSWORD=...
SNOWFLAKE_ACCOUNT=...
SNOWFLAKE_DATABASE=MCDB
SNOWFLAKE_SCHEMA=PUBLIC
SNOWFLAKE_WAREHOUSE=COMPUTE_WH
ELEVENLABS_API_KEY=...

Frontend (.env.local):

REACT_APP_API_BASE=http://localhost:5000


⸻

📊 API Endpoints

Endpoint	Method	Description
/upload-url	GET	Generate signed URL for GCS file upload
/process	POST	Process uploaded document and return result
/translate	POST	Translate summary JSON to another language
/tts	POST	Generate voice narration (optional)


⸻

🧠 Example Output

Input: A PDF discharge summary full of medical terms.

Output:
	•	Plain summary: “Your kidneys were temporarily stressed due to dehydration.”
	•	Action items: “Drink more fluids; schedule a follow-up in 1 week.”
	•	Red flags: “Go to the ER if you stop urinating or feel faint.”
	•	Glossary:
	•	Creatinine: A chemical waste that indicates kidney health.
	•	Hypovolemia: Low fluid levels in your bloodstream.

⸻

🏆 Hackathon Value

Competes in multiple tracks:
	•	🌍 Social Good – Improves patient health literacy.
	•	📚 Education – Helps people learn about their conditions.
	•	💡 Entrepreneurial – Clear real-world market and B2B model.
	•	🤖 Best Use of Gemini & Snowflake – Deep sponsor API usage.
	•	🎨 Best UI/UX – Accessible, simple, calming interface.

⸻

🧭 Future Improvements
	•	📱 Mobile app support
	•	🔬 Integration with patient portals (FHIR, EHR)
	•	🩺 Real-time chatbot for “Ask a Doctor” follow-ups
	•	📊 Analytics dashboard for clinics and researchers

⸻

⚠️ Disclaimer

ClariMed is an educational tool and not a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider regarding any medical condition.

⸻

🧑‍💻 Authors

Built with ❤️ by a team passionate about healthcare accessibility, social good, and the future of AI in medicine.

⸻
