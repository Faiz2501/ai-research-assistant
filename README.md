# \# AI-Powered Academic Research Assistant \& Grant Proposal Generator

# 

# \## Overview

# 

# This project is an AI-powered academic research assistant designed to help researchers generate structured research insights and grant proposals from a given topic.

# 

# The system uses multiple AI agents coordinated through \*\*CrewAI\*\*, along with a \*\*Retrieval-Augmented Generation (RAG)\*\* pipeline to analyze research topics, summarize literature, identify research gaps, and produce a structured research proposal.

# 

# The model is run \*\*locally using Ollama\*\*, avoiding external API limitations.

# 

# \---

# 

# \## Features

# 

# \* Multi-agent AI system using CrewAI

# \* Research topic analysis

# \* Literature review generation

# \* Research gap identification

# \* Automated grant proposal generation

# \* Retrieval-Augmented Generation (RAG)

# \* Streamlit user interface

# \* Local LLM execution via Ollama

# 

# \---

# 

# \## System Architecture

# 

# User Input

# ↓

# Streamlit Interface

# ↓

# CrewAI Agents

# ↓

# RAG Retrieval (research papers from arXiv)

# ↓

# Local LLM via Ollama

# ↓

# Generated Research Proposal

# 

# \---

# 

# \## Agents in the System

# 

# 1\. \*\*Research Planner\*\*

# 

# &#x20;  \* Analyzes the research topic

# &#x20;  \* Generates keywords and research directions

# 

# 2\. \*\*Literature Review Specialist\*\*

# 

# &#x20;  \* Summarizes relevant research papers

# &#x20;  \* Identifies key methodologies and findings

# 

# 3\. \*\*Research Gap Analyst\*\*

# 

# &#x20;  \* Detects limitations and missing research areas

# 

# 4\. \*\*Grant Proposal Writer\*\*

# 

# &#x20;  \* Produces a structured academic research proposal

# 

# \---

# 

# \## Technologies Used

# 

# \* Python

# \* CrewAI

# \* Ollama (Local LLM)

# \* Streamlit

# \* Scikit-learn

# \* arXiv API

# \* RAG (Retrieval Augmented Generation)

# 

# \---

# 

# \## Installation

# 

# \### 1. Clone the repository

# 

# ```

# git clone https://github.com/yourusername/research-assistant.git

# cd research-assistant

# ```

# 

# \### 2. Create virtual environment

# 

# ```

# python -m venv venv

# ```

# 

# Activate it:

# 

# Windows

# 

# ```

# venv\\Scripts\\activate

# ```

# 

# Linux / Mac

# 

# ```

# source venv/bin/activate

# ```

# 

# \### 3. Install dependencies

# 

# ```

# pip install -r requirements.txt

# ```

# 

# \---

# 

# \## Install Ollama

# 

# Download and install Ollama:

# 

# https://ollama.com

# 

# Pull the model:

# 

# ```

# ollama pull llama3

# ```

# 

# Start the Ollama server:

# 

# ```

# ollama serve

# ```

# 

# \---

# 

# \## Running the Application

# 

# Start the Streamlit app:

# 

# ```

# streamlit run ui/app.py

# ```

# 

# Open in browser:

# 

# ```

# http://localhost:8501

# ```

# 

# \---

# 

# \## Example Input

# 

# ```

# Multimodal Sentiment Analysis using Audio and Text

# ```

# 

# \---

# 

# \## Example Output

# 

# \* Research Keywords

# \* Literature Review

# \* Research Gaps

# \* Grant Proposal

# 

# &#x20; \* Abstract

# &#x20; \* Methodology

# &#x20; \* Expected Results

# &#x20; \* Impact

# 

# \---

# 

# \## Project Structure

# 

# ```

# research-assistant

# │

# ├── agents

# │   └── agents.py

# │

# ├── tasks

# │   └── tasks.py

# │

# ├── rag

# │   ├── ingest.py

# │   └── retriever.py

# │

# ├── ui

# │   └── app.py

# │

# ├── config.py

# ├── main.py

# ├── requirements.txt

# └── README.md

# ```

# 

# \---

# 

# \## Future Improvements

# 

# \* Add citation generation

# \* Improve RAG with vector databases

# \* Add PDF export for proposals

# \* Improve UI visualization

# \* Integrate additional datasets

# 

# \---

# 

# \## License

# 

# This project is developed for academic and educational purposes.



