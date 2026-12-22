# Course Advisor - AI Course Recommender

AI web app that recommends CS courses using OpenAI GPT models, grounded on an Excel course catalog.

Group project, Computer Science Technology, Chiang Mai University, 4-person team, Oct 2025.

Original repository by [Eakkapoom-Name](https://github.com/Eakkapoom-Name).

## My part (Jakkarin Haisok)

- Compiled the CS course catalog into cs_coursedata.xlsx, the dataset the RAG pipeline searches

## Tech stack

- App: Python, Streamlit
- LLM: OpenAI GPT models through LiteLLM, with function calling
- Retrieval: FAISS, sentence-transformers, RapidFuzz
- Data: pandas and openpyxl, reading `cs_coursedata.xlsx`

## How to run

You need Python 3 and an OpenAI API key.

1. Create the virtual environment, install dependencies and create `.env`: `bash setup.bash`
2. Edit `.env` and set `OPENAI_API_KEY`. `MODEL` and `EMBED_MODEL` already have defaults.
3. Activate the environment: `source .venv/bin/activate`
4. Start the app: `streamlit run app.py`

---

The original team README follows.

# 🎓 Course Advisor

Course Advisor is an AI assistant that helps Computer Science students discover and plan courses. It centralizes curriculum knowledge and answers planning questions so students can make confident, up‑to‑date decisions.

## Overview
- **What it is:** an AI helper that recommends and explains courses for Computer Science students.  
- **Why it’s needed:** students face fragmented, hard‑to‑find information across syllabi, study plans, and registration pages; and generic AI often misses curriculum‑specific, up‑to‑date details.  
- **How it works:** builds a structured table from the official curriculum, course descriptions, and study plan, and uses an LLM with `RAG`, `Function Calling`, and careful `Prompt Design` to retrieve the right facts and answer questions accurately.  

## Members & Roles
- **Eakkapoom Mapeng (686)** `Backend` — `Prompt design` `debugging(backend)` `backend ↔ frontend integration`  
- **Komphon Burutsri (691)** `Backend` — `RAG implementation` `function calls`  
- **Jakkarin Haisok (693)** `Frontend` — `UX design` `debugging(frontend)` `frontend ↔ backend integration`  
- **Natthanicha Sompao (705)** `Frontend` — `Data collection` `UI design`  

## Setup

### Clone/Download this repository to your device
```bash
git clone <this-repo-url>
# or download the ZIP and extract it
```

### Open your terminal and move to the project directory
```bash
cd <path-to-repo-folder>
```

### Run `setup.bash` and follow on‑screen instructions
```bash
bash setup.bash
```

### Activate the virtual environment
`If it’s already active, you can skip this step.`
```bash
source .venv/bin/activate
```

### Run the app with Streamlit
```bash
streamlit run app.py
```
