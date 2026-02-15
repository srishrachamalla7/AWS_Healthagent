# Healthcare AI Assistant
## AWS AI for Bharat Hackathon 2026 Submission

An intelligent AI-powered healthcare assistant that improves efficiency, patient understanding, and support within healthcare workflows.

---

## 🎯 Problem Statement

Design an AI solution that improves efficiency, understanding, or support within healthcare or life-sciences ecosystems.

---

## 💡 Our Solution

Healthcare AI Assistant provides:

- **Patient Education Chatbot**: Answer health questions in simple, understandable language
- **Clinical Summarization**: Automatically summarize lengthy patient medical records
- **Documentation Assistant**: Voice-to-text clinical note-taking with SOAP note generation
- **Clinical Decision Support**: Drug interaction checking and clinical guideline lookup

---

## 🏗️ Architecture

```
User Interface (React.js)
         ↓
API Gateway (FastAPI)
         ↓
Application Services
         ↓
AI/ML Layer (LLM + NER + Speech-to-Text)
         ↓
Data Layer (PostgreSQL + Vector DB)
```

---

## 🛠️ Technology Stack

**Frontend:**
- React.js
- Axios for API calls
- Material-UI / Tailwind CSS

**Backend:**
- Python 3.10+
- FastAPI
- Pydantic for data validation

**AI/ML:**
- OpenAI GPT-4o/GPT-4o-mini OR Open-source LLMs
- Llama 3.1 (8B/70B), Gemma 2 (9B/27B), Qwen 2.5
- Local testing: Ollama with Llama 3.1 8B
- Hugging Face Transformers (Medical NER)
- OpenAI Whisper (Speech-to-Text)
- LangChain (Orchestration)

**Database:**
- PostgreSQL (Structured data)
- Qdrant (Vector database for RAG)

---

## 📋 Key Features

### 1. Patient Education Chatbot
- Natural language Q&A about health conditions
- Multi-language support (English, Hindi)
- Evidence-based responses with disclaimers
- 24/7 availability

### 2. Clinical Summarization
- Automatically summarize patient records
- Extract key medical information (diagnoses, medications, allergies)
- Generate timeline of medical events
- Reduce reading time by 50%

### 3. Documentation Assistant
- Voice-to-text transcription
- Medical entity extraction
- SOAP note generation
- Save 30% of documentation time

### 4. Clinical Decision Support
- Drug interaction checking
- Clinical guideline lookup
- Evidence-based recommendations
- Source citations

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- Node.js 16 or higher
- PostgreSQL 14 or higher
- **Option A**: OpenAI API key (for GPT-4o)
- **Option B**: Ollama installed (for local LLM testing)

### Ollama Setup (For Local LLM)

```bash
# Install Ollama from https://ollama.ai

# Pull Llama 3.1 8B model
ollama pull llama3.1:8b

# Verify installation
ollama list

# Run Ollama server (runs on http://localhost:11434)
ollama serve
```

### Installation

#### Backend Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd healthcare-ai-assistant

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r backend/requirements.txt

# Set environment variables
cp backend/.env.example backend/.env
# Edit .env and add your API keys

# Run database migrations
cd backend
python init_db.py

# Start the backend server
uvicorn main:app --reload --port 8000
```

#### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm start
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Documentation: http://localhost:8000/docs

---

## 📁 Project Structure

```
healthcare-ai-assistant/
├── backend/
│   ├── app/
│   │   ├── services/
│   │   │   ├── chatbot.py
│   │   │   ├── summarization.py
│   │   │   ├── documentation.py
│   │   │   └── clinical_support.py
│   │   ├── models/
│   │   ├── routes/
│   │   └── main.py
│   ├── tests/
│   ├── requirements.txt
│   └── README.md
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   ├── package.json
│   └── README.md
├── data/
│   └── synthetic_patients.json
├── docs/
│   ├── requirements.md
│   └── design.md
├── ppt_content/
│   ├── slide_content.md
│   └── architecture_diagram.txt
├── .gitignore
└── README.md
```

---

## 🧪 Testing

### Backend Tests

```bash
cd backend
pytest tests/
```

### Frontend Tests

```bash
cd frontend
npm test
```

---

## 📊 Demo Scenarios

### Scenario 1: Patient Education
```
Input: "What is diabetes and how do I manage it?"
Output: Clear explanation + management tips + disclaimer
```

### Scenario 2: Document Summarization
```
Input: 5-page patient medical record
Output: 1-page summary with key findings
```

### Scenario 3: Voice Documentation
```
Input: Audio recording of consultation
Output: Transcription + SOAP note + extracted entities
```

### Scenario 4: Drug Interaction Check
```
Input: ["Warfarin", "Aspirin"]
Output: Interaction warning + severity + recommendations
```

---

## 🔒 Data Privacy & Security

- **Synthetic Data Only**: All demonstrations use generated synthetic data
- **No Real Patient Information**: No PII or real patient data is used
- **Secure APIs**: API key authentication
- **Privacy-First Design**: Data minimization principles

---

## ⚠️ Limitations & Disclaimers

### AI Limitations
- **Not a medical device**: Prototype for demonstration purposes only
- **Not for diagnosis**: Cannot diagnose diseases or prescribe medications
- **Requires human oversight**: All AI suggestions must be reviewed by healthcare professionals
- **Potential errors**: AI may make mistakes or provide incomplete information

### Data Limitations
- **Synthetic data only**: Uses generated data for demonstration
- **Not clinically validated**: Requires clinical validation before real-world use
- **Limited scope**: Focused on common scenarios for hackathon demonstration

### Regulatory Disclaimer
- **Not FDA approved**: Not a medical device
- **Not for clinical use**: Prototype for educational and demonstration purposes only
- **Requires regulatory approval**: Would need appropriate approvals before clinical deployment

---

## 📈 Impact & Benefits

**For Patients:**
- Better understanding of health conditions
- 24/7 access to health information
- Reduced anxiety through education

**For Healthcare Professionals:**
- 50% faster patient record review
- 30% time saved on documentation
- Quick access to clinical guidelines

**For Healthcare System:**
- Improved efficiency
- Better resource utilization
- Enhanced patient satisfaction

---

## 🛣️ Roadmap

### Phase 1: Hackathon Prototype (Current)
- ✅ Core chatbot functionality
- ✅ Document summarization
- ✅ Voice documentation
- ✅ Drug interaction checking

### Phase 2: MVP Development 
- Clinical validation with doctors
- Enhanced medical knowledge base
- Mobile app development
- More regional languages

### Phase 3: Pilot Deployment 
- Partner with hospitals
- Real-world testing
- Performance optimization
- Regulatory compliance preparation

### Phase 4: Scale 
- EHR system integrations
- Multi-hospital deployment
- Advanced features
- Commercial launch

---

## 👥 Team

- **Srish Rachamalla** - AI/ML Engineer
- **Naman Jaiswal** - Full-Stack Developer
- **Sai Teja Pallerla** - UI/UX implementation

---

## 📄 Documentation

- [Requirements Document](docs/requirements.md)
- [Design Document](docs/design.md)
- [API Documentation](http://localhost:8000/docs) (when running)

---



## 📜 License

This project is created for the AWS AI for Bharat Hackathon 2026.

---

## 🙏 Acknowledgments

- AWS for organizing the AI for Bharat Hackathon
- OpenAI for GPT-4 API
- Hugging Face for medical NLP models
- Open-source community for various tools and libraries

---

## 📞 Contact

For questions, feedback, or collaboration opportunities:

- **Email**: itsme@srish.site
- **LinkedIn**: [My Profile](https://linkedin.com/in/srishrachamalla)

---

**Built with ❤️ for AWS AI for Bharat Hackathon 2026**


