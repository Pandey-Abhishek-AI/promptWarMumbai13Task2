# Mental Wellness Tracker

A Generative AI-powered mental wellness tracker for Indian students preparing for high-stakes exams (NEET, JEE, CUET, CAT, GATE, UPSC). Built with Python and Streamlit, powered by [xAI Grok](https://docs.x.ai/).

## Important Safety Notice

**This app is not a substitute for professional mental health care, diagnosis, or treatment.**

If you are in crisis, contact:

| Helpline | Number |
|----------|--------|
| Tele-MANAS | 14416 / 1-800-891-4416 |
| iCall (TISS) | +91-9152987821 |
| Vandrevala Foundation | 1860-2662-345 / 1800-233-3330 |

## Features

- Daily mood check-in (mood, energy, sleep, tags)
- Open-ended journaling with crisis detection
- AI-powered wellness insights (stress triggers, patterns, themes)
- Empathetic companion chat with session limits
- Coping toolkit (breathing exercises, reframing, micro-breaks)
- Wellness history and local data management

## Tech Stack

- **Frontend:** Streamlit
- **Backend:** Python 3.10+
- **Database:** SQLite (local-first)
- **LLM:** xAI Grok via OpenAI-compatible API
- **Testing:** pytest, ruff, mypy

## Setup

```bash
cd mental-wellness-tracker
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
copy .env.example .env   # Windows
# cp .env.example .env   # macOS/Linux
```

Add your xAI API key to `.env`:

```
XAI_API_KEY=your_key_here
```

Get a key at [accounts.x.ai](https://accounts.x.ai). New accounts receive promotional API credits.

## Run

```bash
streamlit run app/main.py
```

Without `XAI_API_KEY`, mood/journal logging works; AI features use mock responses.

## Testing

```bash
pytest
ruff check .
```

### Dependency audit

```bash
pip install pip-audit
pip-audit -r requirements.txt
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `XAI_API_KEY` | — | xAI API key (required for live AI) |
| `XAI_MODEL_CHAT` | `grok-4.1-fast` | Chat/coping model |
| `XAI_MODEL_INSIGHT` | `grok-4.1-fast` | Insight model |
| `DATABASE_URL` | `sqlite:///./data/wellness.db` | Database connection |
| `LOG_LEVEL` | `INFO` | Logging level |
| `MIN_JOURNAL_CHARS` | `10` | Minimum journal length |
| `MAX_JOURNAL_CHARS` | `5000` | Maximum journal length |
| `MAX_CHAT_TURNS` | `5` | Max user messages per chat session |
| `LLM_TIMEOUT_SECONDS` | `30` | API timeout |

## Accessibility

- Color-blind-safe mood palette (blue/teal/orange, not red/green only)
- Text summaries alongside charts
- Visible labels and help text on all inputs
- High-contrast CSS theme
- Manual WCAG 2.1 AA checklist (see docs/prd.md A11Y section)

## Limitations

- Local single-user MVP; data stored on your device
- AI responses may be inaccurate; not medical advice
- Streamlit has inherent accessibility constraints
- Requires internet for live Grok API calls
- English-only UI in MVP

## Project Structure

```
app/          Streamlit UI
src/          Models, services, LLM, safety
tests/        Unit and integration tests
docs/         PRD, technical design, tasks
```

## Documentation

- [Product Requirements](docs/prd.md)
- [Technical Design](docs/technical-design.md)
- [Task List](docs/tasks.md)

## License

Internal/educational use. Review xAI API terms before production deployment.
