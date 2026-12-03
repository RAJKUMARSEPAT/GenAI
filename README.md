# GenAI

GenAI Learning and Assignment Solutions

A collection of assignments, experiments, and notes from my Generative AI learning journey. It covers Python fundamentals, LLM APIs, prompt engineering, embeddings, RAG, agents, fine-tuning, and deployment.

## Table of Contents

- [Repository Structure](#repository-structure)
- [Topics Covered](#topics-covered)
- [Assignments](#assignments)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running an Assignment](#running-an-assignment)
- [Tech Stack](#tech-stack)
- [Learning Outcomes](#learning-outcomes)
- [Notes](#notes)

## Repository Structure
GenAI/
├── 01_python_basics/ # Modules, packages, OOP, file handling
├── 02_prompt_engineering/ # Zero-shot, few-shot, chain-of-thought
├── 03_llm_apis/ # OpenAI, Gemini, Claude, Hugging Face APIs
├── 04_embeddings_vector_db/ # Embeddings, FAISS, Chroma, Pinecone
├── 05_rag/ # Retrieval-Augmented Generation apps
├── 06_langchain_llamaindex/ # Chains, memory, tools, loaders
├── 07_agents/ # Tool-using and multi-agent workflows
├── 08_fine_tuning/ # LoRA, PEFT, dataset preparation
├── 09_image_audio_multimodal/ # Diffusion, vision, speech models
├── 10_projects/ # Capstone and mini projects
├── requirements.txt
├── .env.example
└── README.md

text

## Topics Covered

| Area | Key Concepts |
|---|---|
| Python for AI | Modules, packages, virtual environments, async |
| Prompt engineering | Roles, few-shot, chain-of-thought, structured output |
| LLM APIs | Chat completions, streaming, function calling |
| Embeddings | Semantic search, similarity, chunking |
| RAG | Loaders, splitters, vector stores, retrievers, evaluation |
| Agents | Tools, planning, memory, multi-agent orchestration |
| Fine-tuning | Dataset prep, LoRA/PEFT, evaluation |
| Multimodal | Text-to-image, image captioning, speech-to-text |
| Deployment | Streamlit, Gradio, FastAPI, Docker |
| Safety | Hallucinations, guardrails, bias, privacy |

## Assignments

| # | Assignment | Topic | Status |
|---|---|---|---|
| 1 | Modules and Packages | Python basics | Done |
| 2 | Prompt Techniques | Prompt engineering | Pending |
| 3 | Chatbot with an LLM API | LLM APIs | Pending |
| 4 | Semantic Search | Embeddings | Pending |
| 5 | Chat with PDF | RAG | Pending |
| 6 | Tool-Calling Agent | Agents | Pending |
| 7 | Fine-tune a Small Model | Fine-tuning | Pending |
| 8 | Capstone Project | End to end | Pending |

Each assignment folder contains:

- `README.md` with the problem statement and approach
- Source code (`.py` or `.ipynb`)
- Sample inputs and outputs
- Any extra requirements

## Getting Started

### Prerequisites

- Python 3.9 or later
- Git
- An API key for at least one LLM provider

### Installation

```bash
git clone [https://github.com/](https://github.com/)<your-username>/GenAI.git
cd GenAI

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

## Environment Variables

Copy `.env.example` to `.env` and add your keys. Never commit `.env`.


## Running an Assignment

```bash
# Python scripts
cd 01_python_basics
python main.py

# Notebooks
jupyter notebook

# Apps
streamlit run app.py
```

## Tech Stack

- Python, Jupyter
- OpenAI, Gemini, Claude, and Hugging Face APIs
- LangChain and LlamaIndex
- FAISS, ChromaDB
- Streamlit and Gradio
- PyTorch and Transformers

## Learning Outcomes

- Understand how LLMs work and how to call them.
- Write effective prompts and get structured outputs.
- Build RAG pipelines on your own data.
- Create agents that use tools.
- Evaluate, deploy, and secure GenAI apps.

## Notes

- Keep API keys out of the repo by using `.env` and `.gitignore`.
- API usage may cost money, so check your provider's pricing.
- Results from LLMs vary between runs.

## Author

**RAJKUMARSEPAT**
GitHub: [@RAJKUMARSEPAT](https://github.com/RAJKUMARSEPAT)

## License

This project is for learning purposes. Add a license such as MIT if you plan to share it.
