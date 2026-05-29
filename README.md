# Mwalimu — Offline Edge AI Tutoring Platform

> A solar-powered, fully offline AI tutor for secondary-science students in the DR Congo — running air-gapped on edge hardware with zero internet dependency.

![Status](https://img.shields.io/badge/status-active%20research-blue) ![Edge AI](https://img.shields.io/badge/Edge%20AI-Jetson%20Orin%20Nano-success) ![License](https://img.shields.io/badge/license-MIT-green)

**Master's thesis project — Kobe Institute of Computing (KIC), Japan.** Targets TICAD 10 (2028) and UN SDG 4 (Quality Education).

## Overview

Mwalimu (Swahili for *teacher*) brings curriculum-aligned AI tutoring to classrooms with no reliable electricity or internet. The entire system runs locally on an NVIDIA Jetson Orin Nano powered by solar, so students in low-resource settings get high-quality, French-language science tutoring fully offline.

## Architecture

A **LangGraph multi-agent pipeline** orchestrates several local LLMs:

- **Lead Instructor** — delivers curriculum-aligned explanations and worked examples.
- **Evaluator** — checks student answers and the pedagogical soundness of responses.
- **French Language Monitor** — enforces correct, accessible French for the target audience.
- **Symbolic Solver** — handles exact mathematical reasoning (via Qwen2.5-Math).

A **RAG layer** retrieves over local curriculum content and French-language evaluation rubrics to keep tutoring grounded and on-syllabus.

## Tech Stack

NVIDIA Jetson Orin Nano · Gemma 3n · Qwen2.5-Math · LangGraph · Ollama · FastAPI · Docker

## Key Features

- Fully **offline / air-gapped** inference — no cloud calls.
- **Solar-powered** edge deployment for off-grid schools.
- Multi-agent orchestration of multiple local LLMs.
- Curriculum-aligned RAG with French-language rubrics.
- Secondary-science focus (DR Congo national curriculum).

## Getting Started

```bash
git clone https://github.com/PascalBurume/mwalimu-edge-ai-tutor.git
cd mwalimu-edge-ai-tutor
# Pull local models with Ollama
ollama pull gemma3n
ollama pull qwen2.5-math
# Launch the stack
docker compose up --build
```

## Roadmap

- [ ] Pilot deployment in Bukavu / Kinshasa secondary schools
- [ ] Offline analytics dashboard for teachers
- [ ] Expansion to additional subjects and Swahili/Lingala support

## Author

**Pascal Burume Buhendwa** — Microsoft MVP, AI Systems Engineer · [github.com/PascalBurume](https://github.com/PascalBurume)
