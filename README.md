# CharleyAI — Veritas University Academic Advisor

A 100% frontend, single-file HTML university academic advisor powered by **WebLLM + WebGPU** (local in-browser GPU inference, no API key required) or **Groq LPU** (ultra-fast cloud streaming).

## Features
- **Dual AI Backends**: Switch seamlessly between local **WebLLM + WebGPU** (`@mlc-ai/web-llm`) and **Groq LPU** (`llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, `qwen/qwen3-32b`, `openai/gpt-oss-20b`, or custom model ID).
- **Live Student Dossier & Degree Audit**: Editable student profile, 4 built-in major curricula (CS, Data Science & Economics, Biomedical Engineering, Psychology & Cognitive Science), credit progress ring, and completed-course checklist.
- **4-Semester Planner & Prerequisite Validator**: Topological prerequisite checking, Fall/Spring term-offering alerts, credit-load warnings, and one-click AI schedule optimization.
- **GPA What-If Simulator**: Forecast term/cumulative GPA, honors tier, and target graduation GPA requirements.
- **Live Context Grounding & Course Catalog**: Inspect the exact structured student audit injected into the AI advisor's system prompt and export advising sessions as Markdown.

## Usage
Open `university_academic_advisor.html` over a local server (required by browsers for WebGPU):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/university_academic_advisor.html`.
