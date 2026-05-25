# Anthropic Skilljar Training

Personal learning project following Anthropic Skilljar courses (learn.anthropic.com).

## Stack

- Python 3.x
- Anthropic SDK (`anthropic` package)
- Jupyter Notebooks for exploration

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # add ANTHROPIC_API_KEY
```

## Structure

- `notebooks/` — Jupyter notebooks for experimentation
- `src/` — reusable Python utilities and helpers
- `exercises/` — course exercises and solutions
- `notes/` — course notes in Markdown

## Notes

- Never commit `.env` — API key goes there only
- Notebooks go in `notebooks/`, one subfolder per course if needed
