# Web Scraping + Vectorless RAG

## Overview

This project is an AI-powered **Website Scraper + Vectorless RAG (Retrieval-Augmented Generation)** system built using Python. It crawls websites, extracts meaningful content, generates AI-based summaries using a local LLM, and creates professional reports.

Unlike traditional RAG systems that depend on vector databases and embeddings, this project focuses on a **vectorless retrieval approach**, making it lightweight, simple, and easier to run locally.

The system uses:

- **Selenium** for dynamic website crawling
- **BeautifulSoup** for HTML parsing
- **Ollama + Llama3** for local AI summarization
- **ReportLab** for PDF report generation

---

# Features

- Crawl and scrape dynamic websites
- Automatically scroll pages to load hidden content
- Extract:
  - Titles
  - Headings
  - Paragraphs
  - Buttons and links
- AI-generated webpage analysis
- Professional PDF report generation
- Local LLM support using Ollama
- Works without paid APIs
- Lightweight Vectorless RAG pipeline

---

# Tech Stack

## Languages

- Python

## Libraries Used

- Selenium
- BeautifulSoup4
- Requests
- ReportLab
- webdriver-manager
- lxml

## AI Model

- Llama3 via Ollama

---

# Project Workflow

1. Start website crawling
2. Open webpage using Selenium
3. Scroll page dynamically
4. Extract webpage content
5. Clean unwanted HTML tags
6. Generate AI summaries locally
7. Store extracted data
8. Create final PDF report

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/web-scraping-vectorless-rag.git
cd web-scraping-vectorless-rag
```

---

## Install Dependencies

```bash
pip install selenium beautifulsoup4 requests reportlab webdriver-manager lxml
```

---

# Install Ollama

Download and install Ollama:

```bash
https://ollama.com/download
```

Pull the Llama3 model:

```bash
ollama pull llama3
```

Run Ollama locally:

```bash
ollama run llama3
```

---

# Usage

Run the notebook or Python script:

```bash
python app.py
```

or open the Jupyter Notebook:

```bash
jupyter notebook
```

---

# Example Output

The system generates:

- Structured webpage data
- AI-generated summaries
- Business insights
- PDF reports

---

# AI Summary Generation

The project sends webpage content to the local Ollama API:

```python
http://localhost:11434/api/generate
```

The AI analyzes:

- Main purpose
- Important information
- Products/services
- Technologies mentioned
- Business value
- Final summary

---

# Folder Structure

```text
project/
│
├── Web scraping + Vectorless RAG.ipynb
├── reports/
├── extracted_data/
├── README.md
└── requirements.txt
```

---

# Advantages of Vectorless RAG

- No vector database required
- Lower storage requirements
- Easier local deployment
- Faster setup
- Beginner-friendly architecture
- Cost efficient

---

# Future Improvements

- Add multi-threaded crawling
- Add chatbot interface
- Add semantic search
- Export data to JSON/CSV
- Add website screenshot capture
- Add chunk-based memory system
- Improve content filtering

---

# Use Cases

- Website analysis
- AI business intelligence
- Automated documentation
- Competitor research
- Content summarization
- AI-powered web research

---

# Disclaimer

This project is for educational and research purposes only. Always respect website terms of service and robots.txt policies before scraping websites.

---

# Author

Developed as an AI + Web Scraping + Vectorless RAG learning project.

