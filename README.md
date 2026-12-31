<div align="center">
  <img src="./site/logo/lumio-logo.svg" alt="Lumio Logo" width="220" />

  <h1>Lumio — Visual AI App &amp; Workflow Orchestration Studio</h1>

  <p>
    <strong>A visual AI orchestration platform unifying node-based workflows, stateful chatflows, autonomous sandboxed agents, hybrid RAG pipelines, chatbots, and a prompt IDE in a single workspace.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/lumio/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Flumio-6366F1?style=for-the-badge&labelColor=0D0F1A" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/lumio">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Flumio-10B981?style=for-the-badge&labelColor=0D0F1A" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-0D0F1A?style=for-the-badge&logo=nextdotjs&logoColor=F8FAFC" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/React-19-0D0F1A?style=for-the-badge&logo=react&logoColor=38BDF8" alt="React 19" />
    <img src="https://img.shields.io/badge/Python%20%2F%20Flask-3.12-3776AB?style=for-the-badge&logo=python&logoColor=F8FAFC" alt="Python / Flask" />
    <img src="https://img.shields.io/badge/Go-Sandbox%20Runtime-00ADD8?style=for-the-badge&logo=go&logoColor=F8FAFC" alt="Go Sandbox" />
    <img src="https://img.shields.io/badge/License-Apache%202.0-10B981?style=for-the-badge&labelColor=0D0F1A" alt="Apache 2.0 License" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/lumio/">
    <img src="./docs/lumio-demo.gif" alt="Lumio animated walkthrough of visual AI workflows, agents, and RAG pipelines" width="100%" />
  </a>
  <br />
  <sub><em>Interactive live showcase — <a href="https://annorisfdez.github.io/lumio/">open the Lumio studio preview</a>.</em></sub>
</div>

---

## What It Does

**Lumio** is an end-to-end visual AI application and workflow orchestration platform designed to take teams from rapid prototype to production. Its public showcase lets visitors interactively explore six core studio modules — **Workflow**, **Chatflow**, **Chatbot**, **Agent**, **RAG Pipeline**, and **Text Generator** — in both Dark and Light themes with bilingual **ES/EN** switching and a 60 FPS canvas background.

---

## What Problem It Solves

Building production AI apps usually means stitching together brittle scripts, separate vector databases, ad-hoc prompt notebooks, and disconnected chat interfaces with no unified observability. **Lumio** solves this by consolidating DAG orchestration, multi-turn memory, isolated Go agent execution, hybrid retrieval, and execution tracing into one coherent visual platform.

---

## Who It's For

- **Product and engineering teams** building AI copilots, internal automation pipelines, and RAG-powered assistants.
- **Small and medium businesses** automating customer support, lead qualification, and document processing workflows.
- **AI developers and architects** studying visual node-based DAG orchestration, sandboxed tool calling, and dual-theme static showcase engineering.

---

## Key Features

- **Visual Workflow Canvas (`Workflow`):** Node-based DAG editor for deterministic and LLM-assisted pipelines with branching, iteration, HTTP/tool calls, code execution, and structured JSON outputs.
- **Stateful Chatflow Orchestration (`Chatflow`):** Multi-turn conversational flows supporting session variables, dialogue memory, streaming SSE responses, and conditional routing.
- **Turnkey Chatbots (`Chatbot`):** Configurable conversational assistants connected to knowledge bases with custom system prompts, citation controls, and embeddable web widgets.
- **Autonomous Sandboxed Agents (`Agent`):** Reasoning agents backed by an isolated **Go execution sandbox**, file operations, tool calling, and MCP / custom API integrations.
- **Hybrid RAG Pipeline (`RAG Pipeline`):** End-to-end document ingestion, semantic chunking, vector + full-text hybrid search, reranking, and document lifecycle management.
- **Prompt IDE & Text Generator (`Text Generator`):** High-throughput single-turn studio for drafting, classification, extraction, translation, and side-by-side LLM evaluation.
- **Dual-Theme Bilingual Showcase (`site/`):** Zero-dependency static web preview featuring high-DPI (`@2x`) Dark and Light mode screenshots, smooth 60 FPS canvas visuals, and instant ES/EN switching.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Studio** | Next.js 16, React 19, TypeScript 5, Tailwind CSS 4 |
| **Orchestration Backend** | Python 3.12, Flask, REST & Streaming SSE APIs, Celery Workers |
| **Agent Execution Runtime** | Go Isolated Sandbox, Tool Calling & MCP Connectors |
| **Knowledge & Retrieval** | Hybrid Vector + Full-Text Search, Reranking, Document ETL |
| **Observability & LLMOps** | Execution Traces, Token & Latency Metrics, Prompt Versioning |
| **Live Showcase** | Static HTML5, CSS3, ES6+, 60 FPS Canvas on GitHub Pages |

---

## Live Demo

Explore the live interactive showcase here: **[https://annorisfdez.github.io/lumio/](https://annorisfdez.github.io/lumio/)**

**What to try:**
1. Switch between all six studio modules (**Workflow**, **Chatflow**, **Chatbot**, **Agent**, **RAG Pipeline**, and **Text Generator**) to inspect each interface at high DPI.
2. Toggle between **Dark** and **Light** obsidian glassmorphic themes to verify visual hierarchy across both modes.
3. Flip the language switcher between **EN** and **ES** to experience instant client-side localization.

---

## How to Install & Run Locally

This public repository hosts Lumio's curated documentation, brand assets, high-DPI screenshots, and the live static showcase inside `site/`.

```bash
git clone https://github.com/annorisfdez/lumio.git
cd lumio
npx serve site
```

Open `http://localhost:3000` in your browser to browse the interactive showcase locally.

---

## Key Screenshots

### Dark Theme Studio Modules

| Workflow Canvas (`Workflow@2x.png`) | Autonomous Sandboxed Agent (`Agent@2x.png`) |
| :---: | :---: |
| <img src="./site/screenshots/dark/Workflow@2x.png" alt="Lumio Dark Theme Workflow Studio" width="420" /> | <img src="./site/screenshots/dark/Agent@2x.png" alt="Lumio Dark Theme Autonomous Agent" width="420" /> |

| Chatflow Orchestration (`Chatflow@2x.png`) | Hybrid RAG Pipeline (`Pipeline@2x.png`) |
| :---: | :---: |
| <img src="./site/screenshots/dark/Chatflow@2x.png" alt="Lumio Dark Theme Chatflow" width="420" /> | <img src="./site/screenshots/dark/Pipeline@2x.png" alt="Lumio Dark Theme RAG Pipeline" width="420" /> |

| Turnkey Chatbot (`Chatbot@2x.png`) | Text Generator & Prompt IDE (`TextGenerator@2x.png`) |
| :---: | :---: |
| <img src="./site/screenshots/dark/Chatbot@2x.png" alt="Lumio Dark Theme Chatbot" width="420" /> | <img src="./site/screenshots/dark/TextGenerator@2x.png" alt="Lumio Dark Theme Text Generator" width="420" /> |

### Light Theme Studio Comparison

| Workflow Canvas (Light) | Autonomous Agent (Light) |
| :---: | :---: |
| <img src="./site/screenshots/light/Workflow@2x.png" alt="Lumio Light Theme Workflow Studio" width="420" /> | <img src="./site/screenshots/light/Agent@2x.png" alt="Lumio Light Theme Autonomous Agent" width="420" /> |

| Hybrid RAG Pipeline (Light) | Turnkey Chatbot (Light) |
| :---: | :---: |
| <img src="./site/screenshots/light/Pipeline@2x.png" alt="Lumio Light Theme RAG Pipeline" width="420" /> | <img src="./site/screenshots/light/Chatbot@2x.png" alt="Lumio Light Theme Chatbot" width="420" /> |

---

## What I Learned Building It

- **Designing coherent multi-mode UI systems:** Maintaining clear information density and visual rhythm across six distinct AI workflows in both Dark and Light palettes.
- **Curating public showcase repositories:** Packaging documentation, brand marks, and a fast static demo inside `site/` so visitors can explore the full product without cloning a heavy multi-service monorepo.
- **High-DPI responsive asset delivery:** Organizing `@2x` screenshots and lightweight SVG marks for sharp rendering on Retina displays with fast GitHub Pages load times.
- **Client-side internationalization:** Structuring zero-dependency ES/EN switching cleanly alongside theme persistence and smooth canvas animation.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages with automated workflow publishing, dual Dark/Light themes, ES/EN i18n, and all six studio modules documented.

**Planned improvements:**
- Interactive clickable node tooltips inside each module preview.
- Side-by-side Dark vs. Light image comparison slider inside the live showcase.
- Expanded sample workflow blueprints for support triage, lead qualification, and document Q&A.
- Enhanced keyboard shortcuts and reduced-motion preferences for the ambient canvas.
