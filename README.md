![Football AI Analyst](docs/banner.jpg)

# Football AI Match Analyst + Performance Dashboard

**Live:** https://football-ai-analyst-v1.streamlit.app

> The free host puts the app to sleep when idle. If you see a wake-up button, click it and give it about 30 seconds.

![Picking a fixture, then the prediction, the team comparison and the fact-checked Arabic report](docs/demo.gif)

Pre-match analysis system: real match data → SQL → retrieval (SQL + RAG) → prediction model → LLM analyst → fact-checking agent → bilingual (English / Arabic) report, with a measurable evaluation.

**Leagues:** English Premier League (8,140 matches, 2005 → today) and Egyptian Premier League (4,764 matches, 2009 → today). Data refreshes every morning by a GitHub Action (Kooora for the current Egyptian season, football-data.co.uk for EPL results, openfootball for the EPL schedule).

**Performance dashboard:** current-season team analysis, league overview (attack vs defence) and strengths & weaknesses for every team in both leagues.

**AI writer:** Gemini Flash Lite (`GEMINI_API_KEY`, Flash as fallback) or Claude (`ANTHROPIC_API_KEY`); without a key an offline template writes the report. Data + model take under a second and the report a few seconds; the page shows the timing. Reports are cached and capped at 30 AI calls per day on the public site.

| Match Analyst | Performance Dashboard |
|---|---|
| ![Match analyst](docs/match_analyst.jpg) | ![Performance dashboard](docs/dashboard.jpg) |

**Fact-checked Arabic report** (every number is verified against the data before it is shown):

![Arabic report](docs/report_arabic.jpg)

```
football-data.co.uk + footballdatabase ─► pipeline.py ─► PostgreSQL / SQLite
                                                  │
                                  retrieval.py ◄──┘  SQL facts (table, form, home/away, head-to-head, xG)
                                                     + RAG over match documents (TF-IDF)
                                                     + team-strength prediction model
                                                  │
                                   agents.py ─────┤  AnalysisAgent (Gemini / Claude) ⇄ ValidationAgent (fact checker, retry loop)
                                                  │
                           Match_Analyst.py / main.py ┘  web page / CLI → reports/*.md + *.json
                                 evaluate.py         backtest of all models + hallucination tests
```

## Run

```bash
pip install -r requirements.txt
python fetch_egypt.py                                 # Egyptian results history 2009/10 -> 2025/26 (~5 min)
python fetch_kooora.py                                # current Egyptian season + upcoming fixtures (Kooora)
python pipeline.py                                    # load both leagues into SQL
streamlit run Match_Analyst.py                        # web app: match analyst + performance dashboard
python main.py "Arsenal" "Liverpool" --date 2026-11-01
python main.py "El Zamalek" "Al Ahly" --league EGY --season 2627 --date 2026-10-30
python evaluate.py
```

- **LLM mode:** set `ANTHROPIC_API_KEY` (model via `ANALYST_MODEL`, default `claude-sonnet-5-5`). Without a key, a template writer is used so the whole pipeline still runs.
- **PostgreSQL:** `DATABASE_URL=postgresql+psycopg2://user:pass@localhost:5432/football` (install `psycopg2-binary`). Default is SQLite.

## Prediction model

| Version | Idea |
|---|---|
| v1 | Average goals for/against over the last year, shrunk towards the league average |
| **v2 (used)** | Dixon-Coles style Poisson regression: `log(goals) = home advantage + attack[team] − defence[opponent]`, fitted on the last 4 years with time decay (half-life 240 days) |
| v2 + H2H | v2 blended with the average goals in recent head-to-head meetings |

## Evaluation (no data leakage: refit every week on matches played before)

**EPL, seasons 2024/25 + 2025/26 (760 matches)**

| Model | Accuracy | Brier ↓ | Log loss ↓ |
|---|---|---|---|
| League base rate | 0.417 | 0.657 | 1.083 |
| v1 | 0.496 | 0.607 | 1.013 |
| **v2** | **0.504** | **0.602** | **1.005** |
| v2 + H2H (0.15) | 0.504 | 0.603 | 1.007 |
| v2 + H2H (0.3) | 0.500 | 0.605 | 1.011 |

**Egyptian league, seasons 2016/17 + 2017/18 (612 matches, older Kaggle data)**

| Model | Accuracy | Brier ↓ | Log loss ↓ |
|---|---|---|---|
| League base rate | 0.379 | 0.665 | 1.096 |
| v1 | 0.493 | 0.605 | 1.007 |
| **v2** | **0.500** | **0.602** | **1.001** |
| v2 + H2H (0.15) | 0.497 | 0.601 | 0.999 |
| v2 + H2H (0.3) | 0.503 | 0.601 | 0.999 |

**Egyptian league, seasons 2024/25 + 2025/26 (546 matches)**

| Model | Accuracy | Brier ↓ | Log loss ↓ |
|---|---|---|---|
| League base rate | 0.341 | 0.667 | 1.099 |
| v1 | 0.436 | 0.622 | 1.032 |
| **v2** | 0.416 | **0.621** | **1.030** |

The recent Egyptian league is harder to predict (many draws, tighter league), but both models still beat the base rate by a wide margin.

**Finding:** v2 beats v1 in both leagues. Head-to-head history adds almost nothing once current team strength is known (slightly worse in England, slightly better in Egypt), so it is shown in the report but not used in the prediction.

**Can machine learning do better?** (`python improve.py` — Elo, rolling goals, shots on target and points + v2 probabilities; trained on 2018/19–2023/24, tested on 2024/25–2025/26, 760 matches)

| Model | Accuracy | Brier ↓ | Log loss ↓ | Accuracy when model ≥ 60% sure (share of matches) |
|---|---|---|---|---|
| **v2** | 0.504 | **0.602** | **1.005** | **0.662** (26%) |
| Logistic regression, Elo only | 0.511 | 0.605 | 1.008 | 0.623 (30%) |
| Logistic regression, all features | 0.495 | 0.604 | 1.009 | 0.646 (30%) |
| Gradient boosting, all features | 0.496 | 0.627 | 1.045 | 0.599 (31%) |

No. Extra features and ML models do not beat v2 on probability quality. Around 50% is close to the practical ceiling for home/draw/away (about a quarter of matches end in draws, which no model predicts well). When v2 is confident (≥ 60%), it is right 66% of the time.

The project uses match and performance data only — no betting odds.

Fact checker: clean report passes; injected fake stat, fake score, fake probability, missing Arabic section and a report cut off mid-way are all caught (5/5).

## How hallucinations are prevented

1. The analyst only sees a JSON context built from SQL + retrieved documents.
2. `ValidationAgent` checks every number, score, team name and section in the report against that context.
3. On failure, the issues go back to the analyst as feedback (up to 3 attempts).

## Limitations / next steps

- Egyptian data has results only (no shots/xG); without `fetch_egypt.py` the pipeline falls back to the Kaggle 2010–2018 dataset.
- Team-level data only — current-season player stats need an API (e.g. API-Football) and are the next step.
- TF-IDF retrieval → swap for embeddings + pgvector.

## License

The code is under the [MIT](LICENSE) license. The match data (`football.db`, `data/`) comes from the sources named above and stays under their own terms.
