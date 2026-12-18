# HelixCortex AI

Production-grade AI platform combining **multi-agent orchestration**, **biomedical RAG**, **LLMs**, and a **lakehouse architecture** for intelligent healthcare decision support.

---

## Architecture Overview

HelixCortex AI separates concerns across a Python-based backend service, a JavaScript web frontend, persistent agent memory, and automated verification artifacts:

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | Python (32.5%), FastAPI | Multi-agent orchestration, RAG pipeline, LLM routing, and lakehouse integration |
| **Frontend** | JavaScript (60.9%), HTML (4.7%), CSS (1.9%) | Interactive clinical decision-support interface |
| **Memory** | File/state store (`memory/`) | Context retention and session state across agent workflows |
| **Testing** | Automated suite (`tests/`, `test_reports/`) | Validation reports and end-to-end verification |

---

## Repository Structure

```text
helixcortex-ai/
├── backend/                # FastAPI server, multi-agent logic, RAG & LLM pipelines
├── frontend/               # JavaScript UI, HTML templates, and CSS styling
├── memory/                 # Agent state and persistent conversation/context memory
├── tests/                  # Unit and integration test suites
├── test_reports/           # Generated test execution reports
├── .emergent/              # Workspace and agent-tooling metadata
├── design_guidelines.md    # UI/UX and architectural design standards
├── plan.md                 # Project roadmap and implementation milestones
├── test_result.md          # Summary of validation and test outcomes
├── .gitconfig              # Local Git configuration
├── .gitignore              # Ignored files and build artifacts
└── README.md               # Project documentation
```

Prerequisites:
- Python 3.10+ (for backend/ and tests/)

- Node.js 18+ & npm (for frontend/)

- Git (for version control)
