### Hi, I'm Vinay Krishna

**MS Computer Science @ CSULB** · Targeting **New Grad AI / ML & Backend Systems** roles  
I build evidence-first AI applications, reproducible ML forecasting pipelines, and high-throughput backend inference systems.

[LinkedIn](https://www.linkedin.com/in/vinay-krishna-9139953a2/) · [GitHub](https://github.com/Vinayk393)

---

### Portfolio Map

<p align="center">
  <img src="assets/portfolio-map.svg" alt="Vinay Krishna Applied AI and Backend Systems Portfolio Map" width="100%" />
</p>

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Vinayk393/ledgerlens">
        <img src="https://raw.githubusercontent.com/Vinayk393/ledgerlens/main/outputs/explore-revised-1440.png" alt="LedgerLens Data Explorer" width="100%" />
      </a>
      <br />
      <strong>1. <a href="https://github.com/Vinayk393/ledgerlens">LedgerLens</a></strong> — <em>AI &amp; Evidence</em>
      <br />
      Evidence-first finance agent over <code>165,967</code> CFPB complaints with DuckDB reconciliation, <code>4</code> MCP tools, and <code>57/60</code> Qwen3 8B automatic checks.
      <br />
      <code>Python · FastAPI · PostgreSQL · DuckDB · MCP · Qwen3 · Next.js</code>
      <br />
      <a href="https://ledgerlens-umber.vercel.app">Live Demo</a> · <a href="https://github.com/Vinayk393/ledgerlens">Repo</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Vinayk393/CareAudit">
        <img src="https://raw.githubusercontent.com/Vinayk393/CareAudit/main/docs/assets/care-audit-demo.gif" alt="CareAudit Walkthrough" width="100%" />
      </a>
      <br />
      <strong>2. <a href="https://github.com/Vinayk393/CareAudit">CareAudit</a></strong> — <em>Privacy-Aware AI</em>
      <br />
      Medical bill auditor with pre-LLM PII redaction, <code>Qwen3-1.7B</code> QLoRA (<code>0.0 → 1.0</code> F1, <code>3.36×</code> p50 speedup), and hybrid <code>pgvector</code> RAG.
      <br />
      <code>Next.js · FastAPI · PyTorch · QLoRA · LangGraph · pgvector · Redis</code>
      <br />
      <a href="https://care-audit-nine.vercel.app/">Live Demo</a> · <a href="https://github.com/Vinayk393/CareAudit">Repo</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Vinayk393/gridpulse">
        <img src="https://raw.githubusercontent.com/Vinayk393/gridpulse/main/outputs/gridpulse-1440.png" alt="GridPulse Dashboard" width="100%" />
      </a>
      <br />
      <strong>3. <a href="https://github.com/Vinayk393/gridpulse">GridPulse</a></strong> — <em>ML Forecasting</em>
      <br />
      EIA-930 CISO demand forecasting across <code>15</code> walk-forward origins (<code>57.9%</code> lower MAE than persistence; <code>72.5%</code> vs <code>80%</code> interval coverage).
      <br />
      <code>Next.js · TypeScript · ECharts · FastAPI · scikit-learn · MLflow</code>
      <br />
      <a href="https://gridpulse-psi-three.vercel.app/">Live Demo</a> · <a href="https://github.com/Vinayk393/gridpulse">Repo</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Vinayk393/wildfirewatch">
        <img src="https://raw.githubusercontent.com/Vinayk393/wildfirewatch/main/docs/wildfirewatch-saved-run-demo.gif" alt="WildfireWatch Map Demo" width="100%" />
      </a>
      <br />
      <strong>4. <a href="https://github.com/Vinayk393/wildfirewatch">WildfireWatch</a></strong> — <em>Geospatial Systems</em>
      <br />
      NASA FIRMS &amp; CAL FIRE clustering (<code>&lt;1,000 m</code> diameter) with <code>100k</code>-row PostGIS GIST indexing (<code>1845 → 3.6 ms</code>) and <code>SKIP LOCKED</code> DLQ workers.
      <br />
      <code>Python · FastAPI · PostgreSQL/PostGIS · Docker Compose · Locust</code>
      <br />
      <a href="https://wildfirewatch-web-preview.vercel.app/">Live Demo</a> · <a href="https://github.com/Vinayk393/wildfirewatch">Repo</a>
    </td>
  </tr>
</table>

> **5. [InferGate](https://github.com/Vinayk393/infergate)** — *C++20 Inference Systems*: Bounded MPMC gateway (`8,191.6 RPS`, `346.91 ms` p99, `0` timeouts at 500 VUs vs. `2,715.24 ms` p99 & `1,314` timeouts on FastAPI against a 15 ms mock upstream), SQS/Postgres async worker, OpenTelemetry/Jaeger, Helm, and cost-safe AWS Terraform.

---

### Tech Stack

- **AI / ML & LLM Systems:** PyTorch, Hugging Face (`PEFT`, `QLoRA`, `SFTTrainer`), LangGraph, MCP, RAG (`pgvector`), scikit-learn, MLflow
- **Systems & Backend:** C++20 (`CMake`, `GoogleTest`, `ASan`/`TSan`), Python, FastAPI, PostgreSQL / PostGIS, DuckDB, SQS, Redis, OpenTelemetry
- **Frontend & Testing:** TypeScript, Next.js, React, Apache ECharts, Playwright, `k6`, Locust
- **Infra & DevOps:** Docker, Kubernetes (`kind` / Helm), Terraform, GitHub Actions, Vercel

---

### Verification Highlights

- **LedgerLens:** [`52` backend + `28/28` local / `22/22` hosted Playwright tests](https://github.com/Vinayk393/ledgerlens#verification)
- **CareAudit:** [`71` Python tests + `138` synthetic eval cases + Kaggle T4 QLoRA benchmark](https://github.com/Vinayk393/CareAudit#verified-project-signals)
- **GridPulse:** [`360` predictions/method across `15` walk-forward origins + JSON/Playwright CI](https://github.com/Vinayk393/gridpulse#walk-forward-backtest--interval-coverage)
- **WildfireWatch:** [`6` Testcontainers PostGIS checks + `507 jobs/s` Locust load test](https://github.com/Vinayk393/wildfirewatch#clustering-comparison--postgis-indexing)
- **InferGate:** [`7/7` C++20 ASan/TSan tests + `3/3` Postgres/LocalStack tests + `3` failure drills](https://github.com/Vinayk393/infergate#operational-evidence)
- **CECS530-TokenGenerationLatency:** [Apple Silicon M4 vs. M2 LLaMA memory-bandwidth & TTFT/PTL benchmarking](https://github.com/Vinayk393/CECS530-TokenGenerationLatency)
