# EU RED 3.3 d/e/f Compliance Report AI Review System

**Version:** 1.0.0 (Phase 1 POC)
**Status:** Proof of Concept
**Last Updated:** 2025-11-22

## Overview

An AI-powered validation system for EU Radio Equipment Directive (RED) Article 3.3 compliance reports. This system automates the validation of technical compliance reports against EN 18031 standards and RED requirements using advanced AI, RAG architecture, and multi-agent validation.

### Key Features

- **Multi-Format Support**: Upload and process PDF and DOCX compliance reports
- **AI-Powered Validation**: Uses Claude 3.5 Sonnet or GPT-4 for intelligent compliance checking
- **RAG Architecture**: Vector database with EN 18031 and RED directive knowledge
- **Comprehensive Checking**:
  - RED Article 3.3(d) - Network protection requirements
  - RED Article 3.3(e) - Personal data and privacy protection
  - RED Article 3.3(f) - Fraud protection measures
  - EN 18031 standard citation validation
  - Logic and consistency verification
  - Linguistic quality assessment
- **Interactive Web Interface**: Modern React frontend for easy document upload and results review
- **Detailed Reporting**: JSON and Markdown validation reports with actionable recommendations

## Project Structure

```
reportvalidate1/
├── backend/                    # Python FastAPI backend
│   ├── app/
│   │   ├── api/               # API routes and endpoints
│   │   │   └── routes.py      # Main API routes
│   │   ├── core/              # Core configuration
│   │   │   └── config.py      # Settings and environment config
│   │   ├── models/            # Pydantic data models
│   │   │   └── schemas.py     # Request/response schemas
│   │   ├── services/          # Business logic services
│   │   │   ├── document_processor.py   # PDF/DOCX processing
│   │   │   ├── knowledge_base.py       # RAG and vector DB
│   │   │   ├── compliance_agent.py     # AI validation agent
│   │   │   └── report_generator.py     # Report generation
│   │   ├── utils/             # Utility functions
│   │   │   └── file_utils.py  # File handling utilities
│   │   └── main.py            # FastAPI application entry point
│   ├── requirements.txt       # Python dependencies
│   └── .env.example          # Environment variables template
│
├── frontend/                  # React frontend
│   ├── src/
│   │   ├── components/       # React components
│   │   │   ├── FileUpload.jsx
│   │   │   ├── ProcessingStatus.jsx
│   │   │   └── ValidationResults.jsx
│   │   ├── App.jsx           # Main application component
│   │   ├── main.jsx          # React entry point
│   │   └── index.css         # Global styles
│   ├── package.json          # Node.js dependencies
│   ├── vite.config.js        # Vite configuration
│   └── tailwind.config.js    # Tailwind CSS configuration
│
├── uploads/                   # Uploaded documents (created automatically)
├── processed/                 # Processed documents (created automatically)
├── reports/                   # Generated validation reports (created automatically)
├── knowledge_base/            # Vector database storage (created automatically)
│   └── chroma_db/            # ChromaDB persistence
│
├── README.md                  # This file
├── SETUP.md                   # Detailed setup instructions
└── reportvalidateai.md        # Original PRD

```

## Technology Stack

### Backend
- **Framework**: Python FastAPI
- **AI/ML**: LangChain, Anthropic Claude / OpenAI GPT
- **Vector DB**: ChromaDB
- **Document Processing**: PyPDF2, pdfplumber, python-docx, camelot-py
- **Embeddings**: OpenAI text-embedding-3-small

### Frontend
- **Framework**: React 18 with Vite
- **UI**: Tailwind CSS
- **HTTP Client**: Axios
- **File Upload**: react-dropzone

## Quick Start

### Prerequisites

- Python 3.9+
- Node.js 18+
- API Keys:
  - Anthropic API key (for Claude) OR OpenAI API key (for GPT-4)
  - OpenAI API key (for embeddings)

### Installation

1. **Clone and navigate to the project:**
```bash
cd /mnt/d/phpstudy_pro/WWW/reportvalidate1
```

2. **Backend Setup:**
```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows WSL/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env and add your API keys
```

3. **Frontend Setup:**
```bash
cd ../frontend

# Install dependencies
npm install
```

### Configuration

Edit `backend/.env` file with your API keys:

```env
# Required: AI Provider API Key
ANTHROPIC_API_KEY=sk-ant-xxxxx
# OR
OPENAI_API_KEY=sk-xxxxx

# Required for embeddings
OPENAI_API_KEY=sk-xxxxx

# Optional: Adjust settings
LLM_PROVIDER=anthropic
LLM_MODEL=claude-3-5-sonnet-20241022
```

### Running the Application

1. **Start Backend (Terminal 1):**
```bash
cd backend
source venv/bin/activate  # Activate virtual environment
python -m app.main
```
Backend will run on http://localhost:8000

2. **Start Frontend (Terminal 2):**
```bash
cd frontend
npm run dev
```
Frontend will run on http://localhost:3000

3. **Access the Application:**
Open your browser to http://localhost:3000

## Usage

### Web Interface

1. **Upload Document**:
   - Drag and drop or click to browse for a PDF or DOCX file
   - Maximum file size: 50MB
   - Supported formats: PDF (text or scanned), DOCX

2. **Validation Process**:
   - System automatically processes the document
   - Extracts text, tables, and metadata
   - Runs AI-powered compliance validation
   - Generates detailed validation report

3. **Review Results**:
   - View summary of issues by severity
   - Check RED Article 3.3 compliance status
   - Browse detailed issues with suggestions
   - Download JSON or Markdown reports

### API Endpoints

#### Upload Document
```bash
POST /api/v1/upload
Content-Type: multipart/form-data

Response:
{
  "success": true,
  "message": "File uploaded successfully",
  "report_id": "uuid-string",
  "filename": "report.pdf"
}
```

#### Validate Document
```bash
POST /api/v1/validate/{report_id}

Response:
{
  "success": true,
  "message": "Validation complete. Found X issues.",
  "report": {
    "report_id": "uuid",
    "document_name": "report.pdf",
    "summary": { ... },
    "issues": [ ... ],
    "red_article_checks": [ ... ]
  }
}
```

#### Download Report
```bash
GET /api/v1/report/{report_id}/json
GET /api/v1/report/{report_id}/markdown
```

## Validation Capabilities

### RED Article 3.3 Compliance Checks

#### Article 3.3(d) - Network Protection
- Network harm protection statement presence
- Network compatibility test documentation
- Network interface compliance declarations

#### Article 3.3(e) - Personal Data & Privacy
- Privacy impact assessment documentation
- Data protection measures descriptions
- GDPR compliance statements
- Encryption implementation details

#### Article 3.3(f) - Fraud Protection
- Fraud prevention measures documentation
- Security features descriptions
- Authentication mechanisms
- Authorization controls

### Standard Citation Validation
- EN 18031 version accuracy (detects outdated versions)
- Citation completeness (section numbers, clause references)
- Citation format validation

### Logic & Consistency
- Pass/Fail verdict consistency with test results
- Measured values vs. limit compliance
- Evidence sufficiency for conclusions

### Linguistic Quality
- Grammar and spelling errors
- Technical terminology accuracy
- Formatting consistency

## Knowledge Base

The system includes a built-in knowledge base covering:

- RED Directive 2014/53/EU Article 3.3 requirements
- EN 18031 series standards (simulated for POC)
- Compliance report structure guidelines
- Common validation errors database

**Note**: In Phase 1 POC, the knowledge base uses representative content. In production, this should be replaced with actual EN 18031 standard documents.

## Phase 1 POC Limitations

This is a Proof of Concept with the following limitations:

1. **Knowledge Base**: Uses simulated EN 18031 content (actual standards needed for production)
2. **Single Agent**: Only Compliance Agent implemented (Linguistic and Logic agents use rule-based validation)
3. **No OCR**: Scanned PDFs require Tesseract OCR (not fully integrated)
4. **In-Memory Storage**: Processing status stored in memory (use Redis for production)
5. **No Authentication**: No user authentication or authorization
6. **Basic Error Handling**: Production needs more robust error handling
7. **No Async Processing**: Validation is synchronous (implement Celery for production)

## Next Steps - Phase 2

Planned enhancements for Phase 2:

1. **Multi-Agent System**:
   - Dedicated Linguistic Agent with advanced NLP
   - Enhanced Logic & Narrative Agent
   - Agent orchestration and workflow

2. **Enhanced Knowledge Base**:
   - Integration with actual EN 18031 standards
   - Version management for standards
   - Laboratory SOP documents

3. **Advanced Features**:
   - Interactive issue correction UI
   - In-document highlighting
   - One-click correction acceptance
   - Batch processing

4. **Infrastructure**:
   - User authentication (OAuth 2.0)
   - Database for persistence (PostgreSQL)
   - Async task processing (Celery + Redis)
   - Improved security measures

## Troubleshooting

### Common Issues

1. **ModuleNotFoundError**: Ensure virtual environment is activated and dependencies installed
2. **API Key Error**: Verify .env file has correct API keys
3. **Port Already in Use**: Change ports in vite.config.js or main.py
4. **CORS Error**: Check CORS_ORIGINS in .env matches frontend URL
5. **ChromaDB Error**: Delete knowledge_base/chroma_db folder and restart

### Logs

Backend logs are printed to console. Check for errors during startup and validation.

## Development

### Running Tests
```bash
cd backend
pytest
```

### Code Quality
```bash
# Backend linting
cd backend
pylint app/

# Frontend linting
cd frontend
npm run lint
```

## Contributing

This is a POC project. For production deployment, consider:

- Comprehensive testing (unit, integration, E2E)
- Security audit and penetration testing
- Performance optimization
- Scalability improvements
- Documentation updates

## License

Proprietary - Internal use only

## Support

For questions or issues, contact the development team.

## Acknowledgments

- Built using Anthropic Claude 3.5 Sonnet
- Leverages LangChain framework for RAG
- Based on EU RED Directive 2014/53/EU and EN 18031 standards

---

**Version History**

- v1.0.0 (2025-11-22): Initial Phase 1 POC release
  - Document upload and processing
  - Compliance Agent with RAG
  - Basic web interface
  - JSON/Markdown report generation
"# reportvaildate" 
