# AI YouTube Video Analyzer

Streamlit web application and Agno AI agent that extracts YouTube transcripts and generates structured video overviews, timestamped segment breakdowns, and key learning takeaways using OpenAI.

---

## Architecture

```mermaid
flowchart LR
  A["YouTube Video URL (Streamlit UI app.py)"] --> B["Agno Agent (youtube_analyzer.py)"]
  B --> C["YouTubeTools (youtube-transcript-api & pytube)"]
  C --> D["OpenAI LLM (OpenAIResponses gpt-5.2)"]
  D --> E["Structured Analysis Report (Overview, Timestamps & Key Takeaways)"]
```

---

## Tech Stack

- **Frontend UI:** Streamlit (`streamlit`)
- **Agent Framework:** Agno (`agno`, `agno.tools.youtube.YouTubeTools`)
- **Language Model:** OpenAI (`openai>=1.0.0`, `OpenAIResponses`)
- **Video & Transcript Extraction:** `youtube-transcript-api`, `pytube`
- **Configuration:** `python-dotenv`

---

## Quickstart

### 1. Clone & Install

```bash
git clone https://github.com/AdarshVerma21/AI-YouTube-Video-Analyzer.git
cd AI-YouTube-Video-Analyzer
pip install -r requirements.txt
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
```

### 3. Run the App

```bash
streamlit run app.py
```

Open `http://localhost:8501`, paste a YouTube video URL, and click **Analyze Video**.

### Repository Structure

```text
AI-YouTube-Video-Analyzer/
├── app.py                 # Streamlit web application
├── youtube_analyzer.py    # Agno YouTube agent & prompt instructions
└── requirements.txt       # Python dependencies
```
