# MovieMate: Conversational AI for Intelligent Movie Search

## Overview
This project implements a conversational AI system that helps users explore movie information through natural language interactions. It combines Natural Language Processing (NLP), SentenceTransformer-based embeddings, FAISS vector similarity search, and Large Language Models (LLMs) to create an intuitive, retrieval-augmented generation (RAG) movie discovery system.

## Project Deliverables Included
- **Dataset Exploration:** SQLite movie database connection and sanity checks
- **Exploratory Data Analysis (EDA):** Insights on ratings, distribution, genres, and directors
- **Data Preprocessing:** Consolidation of metadata into dense text strings
- **Embedding & Retrieval (Hybrid Search):** FAISS logic layered with explicit metadata rule filters (for genre, actor, and release year constraints)
- **Conversational Chatbot:** LLM prompt engineering, turn-by-turn memory, and standalone query generation
- **Interactive Interface:** Gradio web UI
- **Evaluation & Reflection:** Metric overview and comprehensive reflection on project limitations and future enhancements

## File Structure
- `MovieMate_Assignment_Final.ipynb`: The main, assignment-submission-ready Jupyter Notebook. Contains the full data pipeline, chatbot code, and evaluation.
- `movies.db`: SQLite database filled with movie metadata.
- `emb.faiss` & `emb_index_meta.json`: Pre-computed FAISS vector index and metadata maps.


## Prerequisites & Installation
You must have Python 3.9+ installed. You can install all needed libraries using `pip` or `uv`:

```bash
pip install pandas numpy faiss-cpu sentence-transformers gradio openai python-dotenv matplotlib seaborn
```

## Setup & API Keys
To use the conversational part of this project, you need an API key. We recommend using **OpenRouter** or **OpenAI**. 

Create a `.env` file in this directory and include:
```env
OPENAI_API_KEY="sk-..."
```
*(The system is built to safely fall back to static suggestions if an API connection isn't available.)*

## Running Locally
1. Run `jupyter notebook` or open VS Code.
2. Open `MovieMate_Assignment_Final.ipynb`.
3. Simply select **"Run All"**.
4. The Gradio interface will launch at the bottom of the notebook (or on `http://127.0.0.1:7860`).

### Caching and Re-runs
This notebook relies on local file caching to make reruns extremely fast.
- Variables `REUSE_EMBED_CACHE` and `REUSE_FAISS_INDEX` are set to `True` at the top of the notebook.
- The pipeline will bypass the heavy `.encode()` step and load directly from `emb.faiss` and `embeddings_e5.npy`. 
- If you ever wish to re-compute all embeddings entirely from scratch, simply delete these files. 
