# HelixCortex AI

Production-grade AI system (**multi-agent + RAG + LLM + lakehouse**) for intelligent healthcare decision support.

## Architecture & Repository Structure

```text
helixcortex-ai/
├── backend/
│   ├── server.py               # FastAPI application entrypoint
│   ├── orchestrator.py         # Multi-agent workflow orchestration
│   ├── agents.py               # Specialized AI agent definitions
│   ├── fhir_service.py         # FHIR data integration and service layer
│   ├── synthetic.py            # Synthetic healthcare data generation
│   ├── poc_core_flow.py        # Core proof-of-concept execution pipeline
│   └── requirements.txt        # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── App.js              # Root React application component
│   │   ├── components/ui/      # Reusable UI primitives (shadcn/ui & Tailwind CSS)
│   │   ├── hooks/              # Custom React hooks (e.g., use-toast)
│   │   └── constants/testIds/  # Standardized UI test identifiers
│   ├── plugins/health-check/   # Webpack health plugin & health endpoints
│   ├── craco.config.js         # CRACO build configuration
│   ├── tailwind.config.js      # Tailwind CSS configuration
│   └── package.json            # Node.js dependencies and scripts
├── tests/
│   └── test_poc_core.py        # Core flow unit/integration tests
├── memory/                     # Agent memory/state directory
├── test_reports/               # Pytest execution report output
├── design_guidelines.md        # UI/UX and system design specifications
├── plan.md                     # Implementation roadmap
└── test_result.md              # Recorded test verification results
```

## Tech Stack
- Backend: 
Python, FastAPI, Multi-Agent Orchestration (orchestrator.py, agents.py), FHIR Service (fhir_service.py), Synthetic Data (synthetic.py)

- Frontend: 
React, CRACO, Tailwind CSS, shadcn/ui component library (frontend/src/components/ui/)

- Testing & Observability: 
pytest, Webpack health-check plugin (frontend/plugins/health-check/)

## Getting Started
Prerequisites:
- Git
- Python 3.10+
- Node.js 18+

1. Clone the Repository
```
Bash
git clone [https://github.com/vidushichouksey8-ai/helixcortex-ai.git](https://github.com/vidushichouksey8-ai/helixcortex-ai.git)
cd helixcortex-ai
```
2. Backend Setup
```Bash
cd backend
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn server:app --reload
```
3. Frontend Setup
```Bash
cd frontend
npm install
npm start
```
4. Core PoC Flow & Testing
Run the test suite from the repository root:
```
Bash
pytest tests/test_poc_core.py
```
Recorded verification results and test artifacts are maintained in test_result.md and test_reports/pytest/.

## Documentation:
design_guidelines.md — UI/UX and visual design system guidelines

plan.md — Architecture and implementation roadmap

frontend/README.md — Frontend-specific setup and scripts
