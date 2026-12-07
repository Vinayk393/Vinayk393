### Hi, I'm Vinay Krishna 👋

**MS Computer Science @ CSULB** | **AI / ML & Full-Stack Software Engineer**  
I build production-ready AI systems—from fine-tuning LLMs (`QLoRA`) and hybrid `pgvector` RAG pipelines to bounded tool-calling agents, geospatial backends, and ML forecasting services.

- 🎯 **Targeting:** New Grad AI Engineer / ML Engineer / Full-Stack SWE roles
- 📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/vinay-krishna-9139953a2/) · [GitHub](https://github.com/Vinayk393)

---

### 🚀 Featured Projects

| Project | What It Does | Core Stack | Links |
| :--- | :--- | :--- | :--- |
| **[CareAudit](https://github.com/Vinayk393/CareAudit)** | Privacy-first medical bill auditor with pre-LLM PII redaction, `Qwen3-1.7B` QLoRA fine-tuning (`0.0 → 1.0` JSON/F1, `3.36×` p50 speedup), and hybrid `pgvector` RAG (`1.0` MRR). | Next.js 14, FastAPI, PyTorch, PEFT/QLoRA, LangGraph, pgvector, Redis, OpenTelemetry | [Live Demo](https://care-audit-nine.vercel.app/) · [Repo](https://github.com/Vinayk393/CareAudit) |
| **[LedgerLens](https://github.com/Vinayk393/ledgerlens)** | Evidence-first consumer finance agent & eval platform over `165,967` CFPB complaints with `4` MCP tools, bounded `Qwen3 4B/8B` tool-calling, and a `60`-case benchmark (`57/60` Qwen3 8B). | Python, FastAPI, PostgreSQL, DuckDB, MCP, Qwen3, Next.js, Playwright | [Live Demo](https://ledgerlens-umber.vercel.app) · [Repo](https://github.com/Vinayk393/ledgerlens) |
| **[WildfireWatch](https://github.com/Vinayk393/wildfirewatch)** | Geospatial wildfire clustering & idempotent async job service integrating NASA FIRMS & CAL FIRE data with safe PostgreSQL job claims and `<1,000 m` cluster diameter constraints. | Python, FastAPI, PostgreSQL/PostGIS, Docker Compose, GitHub Actions | [Live Demo](https://wildfirewatch-web-preview.vercel.app/) · [Repo](https://github.com/Vinayk393/wildfirewatch) |
| **[GridPulse](https://github.com/Vinayk393/gridpulse)** | EIA-930 electricity demand forecasting pipeline & dashboard evaluated across `15` walk-forward origins (`39.1%` lower MAE than persistence with gradient boosting). | Next.js, TypeScript, ECharts, FastAPI, scikit-learn, MLflow, Docker | [Live Demo](https://gridpulse-psi-three.vercel.app/) · [Repo](https://github.com/Vinayk393/gridpulse) |

---

### 🛠️ Tech Stack

- **AI / ML & LLM Systems:** PyTorch, Hugging Face (`PEFT`, `QLoRA`, `SFTTrainer`), LangGraph, MCP, RAG (`pgvector`), scikit-learn, MLflow
- **Backend & Data:** Python, FastAPI, PostgreSQL / PostGIS, DuckDB, SQLAlchemy, Redis, OpenTelemetry
- **Frontend & Testing:** TypeScript, Next.js, React, Apache ECharts, Playwright
- **Infra & DevOps:** Docker, Docker Compose, GitHub Actions, Vercel, Render

---

### ✅ Engineering & Verification Highlights

- **CareAudit:** `61` Docker tests + `12/12` Playwright checks
- **LedgerLens:** `52` backend + `28/28` local / `22/22` hosted Playwright tests
- **WildfireWatch:** `32` passing tests + `80` measured jobs
- **GridPulse:** `360` predictions/method across `15` walk-forward origins


- **CECS530-TokenGenerationLatency:** Bandwidth-focused LLaMA token-generation latency benchmarking on Apple Silicon M4 vs M2 (TTFT, PTL, KV-cache & quantization projections)


