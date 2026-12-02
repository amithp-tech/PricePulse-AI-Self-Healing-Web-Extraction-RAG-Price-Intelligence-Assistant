# PricePulse AI — Self-Healing Web Extraction & RAG Price Intelligence Assistant

## Project Overview

PricePulse AI is an automated e-commerce price tracker and Retrieval-Augmented Generation (RAG) shopping assistant that extracts product data semantically, normalizes global currencies into Indian Rupees (INR), tracks price history, sends target price-drop alerts, and answers user queries strictly grounded in tracked records.

---

## Problem Statement

Traditional web scrapers rely on brittle CSS selectors or XPath rules that break whenever an online store updates its page layout, while online shoppers struggle to track genuine price drops across currencies without manual monitoring. We built PricePulse AI to extract product prices reliably using AI and query historical snapshots through a grounded RAG assistant.

---

## Solution Summary

PricePulse AI renders dynamic e-commerce pages using Playwright, extracts clean text and price signals with Trafilatura and BeautifulSoup, and uses Groq LLM inference with strict JSON schema enforcement to extract structured product details and normalize prices into INR. All snapshots are saved in a local SQLite database (`pricepulse.db`), trigger automated SMTP email alerts on price drops, and serve as the knowledge base for a FastAPI + Streamlit RAG assistant.

---

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Pydantic  
- **Frontend:** Streamlit  
- **Database / Vector DB:** SQLite (`pricepulse.db`)  
- **LLM / AI Models:** Groq Cloud API (`openai/gpt-oss-120b` via OpenAI-compatible SDK)  
- **Web Extraction & Parsing:** Playwright (Headless Chromium), Trafilatura, BeautifulSoup4  
- **Notifications:** Python `smtplib` (SMTP Email Alerts)  
- **Cloud / Hosting:** Local MVP (FastAPI + Streamlit)  
- **Version Control:** Git + GitHub  

---

## Project Structure

```text
PricePulse-AI-Self-Healing-Web-Extraction-RAG-Price-Intelligence-Assistant/
├── app.py                  # Streamlit frontend dashboard & RAG chat UI
├── main.py                 # FastAPI backend server & REST endpoints
├── extractor.py            # Playwright fetcher, HTML cleaner & LLM JSON extractor
├── database.py             # SQLite schema & CRUD operations
├── rag_engine.py           # Retrieval-Augmented Generation query engine
├── notifier.py             # SMTP target price drop alert handler
├── schemas.py              # Pydantic data validation models
├── tests/                  # Automated unit tests
├── requirements.txt        # All Python dependencies
├── .env.example            # Environment variable template
└── README.md               # This file
```

---

## Setup Instructions (with Conda)

Follow these exact steps to run your project locally.

```bash
# 1. Clone the repository
git clone [https://github.com/amithp-tech/PricePulse-AI-Self-Healing-Web-Extraction-RAG-Price-Intelligence-Assistant.git](https://github.com/amithp-tech/PricePulse-AI-Self-Healing-Web-Extraction-RAG-Price-Intelligence-Assistant.git)
cd PricePulse-AI-Self-Healing-Web-Extraction-RAG-Price-Intelligence-Assistant

# 2. Create and activate a conda environment
conda create -n cloudcosmos python=3.10 -y
conda activate cloudcosmos

# 3. Install dependencies and Playwright browser
pip install -r requirements.txt
playwright install chromium

# 4. Configure environment variables
cp .env.example .env
# Edit .env and add your LLM_API_KEY, LLM_BASE_URL, LLM_MODEL, and SMTP credentials

# 5. Run the FastAPI backend
uvicorn main:app --reload
```

Start the Streamlit frontend in a second terminal (with the same `cloudcosmos` environment activated):

```bash
# For Streamlit frontend
streamlit run app.py
```

---

## Deployment

**Live Demo URL:**  
Not deployed — the app can be run locally using the setup steps above.

---

## Demo Video (Mandatory)

**YouTube Link:**  
`https://youtu.be/fDIA8jfzOTU?si=naD-DzAujnSpCWkm`

> The demo video (4:15 minutes) clearly shows:  
> - How the app works end-to-end  
> - Core functionality and flow (live URL tracking with INR price extraction, price history logging, and target alert setup)  
> - Unique features (self-healing LLM extraction and grounded RAG price comparison with retrieved sources)  

---

## Features

- End-to-end working web app (FastAPI backend + Streamlit browser dashboard)  
- Self-healing AI/LLM-based extraction that adapts to store layout changes without fixed CSS selectors  
- Automatic multi-currency detection (`₹`, `$`, `£`, `€`) and conversion into Indian Rupees (INR)  
- Real-world applicability with SQLite price history logging and automated SMTP email price-drop alerts  
- Grounded RAG Price Assistant with clear, maintainable modular code structure  

---

## 🧩 Technical Architecture

- User submits a product URL and optional target alert price via the Streamlit frontend (`localhost:8501`) → Backend API (FastAPI on `localhost:8000`)  
- Backend renders the webpage using Playwright (Headless Chromium) and extracts clean markdown + price signals via Trafilatura and BeautifulSoup4  
- Sends cleaned content to Groq LLM with strict JSON schema enforcement → extracts product metadata, normalizes currency to INR, saves snapshot to SQLite (`pricepulse.db`), and sends an SMTP email if price ≤ target  
- For chat queries, the RAG engine retrieves tracked snapshots from SQLite → sends context + user query to Groq LLM → displays grounded response and retrieved sources in the web interface  

---

## 🧪 Testing

Run the automated test suite to verify extraction parsing, database operations, and RAG retrieval:

```bash
pytest tests/
```

---

## 🧾 References

- [Groq Cloud API](https://console.groq.com/docs)  
- [OpenAI Python SDK](https://github.com/openai/openai-python)  
- [Playwright for Python](https://playwright.dev/python/)  
- [FastAPI Documentation](https://fastapi.tiangolo.com/)  
- [Streamlit Documentation](https://docs.streamlit.io/)  
- [Trafilatura Documentation](https://trafilatura.readthedocs.io/)  

---

## 🙌 Acknowledgements

- **Groq** for ultra-fast LLM inference powering real-time semantic extraction and RAG responses.  
- **Playwright, Trafilatura, and BeautifulSoup4** for reliable dynamic page rendering and HTML-to-Markdown parsing.  
- **FastAPI and Streamlit** for rapid backend REST API and interactive dashboard development.
