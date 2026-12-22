# Cynbit Blueprint AI

Turns a client's project enquiry into an editable draft blueprint: scope, architecture, milestones, estimate, risks and questions.

Built as a take-home task for the AI/ML Engineer Intern role at Cynbit. It is a prototype and not an official Cynbit product.

## How it works

Enquiry -> keyword check -> TF-IDF match against sample projects -> Gemini (structured JSON) -> Pydantic validation -> cost calculated in code -> human edit -> Markdown download.

## 🚀 Live Demo

[Try Cynbit Blueprint AI](https://cynbit-blueprint-ai-xjexxzhhwmibywm49rvbze.streamlit.app/)

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Create `.streamlit/secrets.toml` first:

```toml
GEMINI_API_KEY = "your-key"
GEMINI_MODEL = "gemini-3.5-flash-lite"
```

## Documents

- [Opportunity Report](docs/opportunity_report.md)
- [Technical Approach Report](docs/technical_approach.md)
- [Testing Report](docs/testing.md)

## Limitations

- Past projects and the INR 1,000 hourly rate are made-up sample data.
- The keyword check is a simple filter and can misjudge requests.
- Estimates are drafts and need an engineer's review.

