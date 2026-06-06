# GHL AI CRM Agent

I built an AI agent that takes a raw CSV of leads, scores and qualifies each one using AI reasoning, and automatically places them into the right GoHighLevel pipeline stage — hot, warm, or cold — complete with a scoring rationale for every decision.

---

## Features

- **Bulk CSV Import** — Process hundreds of leads at once
- **AI Lead Scoring** — Scores each lead on fit, intent, and priority (0–100)
- **Automatic Pipeline Placement** — Moves leads to the correct GHL stage based on score
- **Custom Qualification Criteria** — Configure scoring rules per niche or campaign
- **Audit Log** — Full record of every scoring decision with reasoning

---

## Architecture

```
CSV Upload → Parser → AI Scoring Engine → Score Router
                                            ├── GHL Pipeline (Hot)
                                            ├── GHL Pipeline (Warm)
                                            ├── GHL Pipeline (Cold)
                                            └── Audit Log
```

---

## Prerequisites

- Python 3.10+
- GoHighLevel account with API access
- AI provider API key

---

## Setup

```bash
git clone https://github.com/ranamahmod/ghl-ai-crm-agent.git
cd ghl-ai-crm-agent
pip install -r requirements.txt
cp .env.example .env
# Fill in your credentials in .env
python main.py --csv leads.csv
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `AI_API_KEY` | AI provider API key |
| `GHL_API_KEY` | GoHighLevel API key |
| `GHL_LOCATION_ID` | GHL location/sub-account ID |
| `HOT_PIPELINE_ID` | GHL pipeline ID for hot leads |
| `WARM_PIPELINE_ID` | GHL pipeline ID for warm leads |
| `COLD_PIPELINE_ID` | GHL pipeline ID for cold leads |

---

## CSV Format

Your CSV should include at minimum:

```
first_name, last_name, email, phone, company, source, notes
```

Additional columns are passed to the AI as context for scoring.

---

## Scoring Logic

| Score Range | Label | Action |
|-------------|-------|--------|
| 80–100 | Hot | Priority outreach pipeline |
| 50–79 | Warm | Nurture sequence |
| 0–49 | Cold | Long-term drip |

Scoring rules are fully configurable in `config/scoring_rules.yaml`.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## Security

See [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE) © 2026 Rana Mahmod
