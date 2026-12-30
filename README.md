# EKAP Tender Agent

[![test](https://github.com/casablancool/EKAP/actions/workflows/test.yml/badge.svg)](https://github.com/casablancool/EKAP/actions/workflows/test.yml)

Finds Turkish public tenders a company can bid on and emails a short digest with the reasons. EKAP is Türkiye's public procurement platform.

🇹🇷 [Türkçe kurulum ve kullanım kılavuzu](README.tr.md)

## How it works

1. **Collect:** reads newly published tenders from EKAP's public JSON API, or from local files.
2. **Filter:** drops clear mismatches (tender type, province, deadline) without calling an LLM.
3. **Extract:** turns each tender text into structured requirements with an LLM. This happens once per tender and the result is stored.
4. **Match:** applies deterministic eligibility rules first. The LLM decides only what the rules cannot.
5. **Report:** emails each company the tenders it can bid on (✅) or could bid on after fixing a gap (⚠️), with reasons.

## Design choices

- **Cost control:** the tokens and cost of every LLM call are stored. Analysis stops at a daily budget, and digests that are ready are still sent.
- **Failure isolation:** an error on one tender or one email does not stop the rest of the run. The admin gets an email listing the errors.
- **Polite collection:** at least 2.5 seconds between requests. If the site returns 403 or 429, the collector stops and does not try to bypass the block.
- **Evaluation:** a script reports accuracy per class, a confusion matrix, missed tenders and cost per tender for any model or prompt change.

## Quick start

Requires Python 3.12.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
pytest                           # no API key needed
```

To analyse a sample tender, copy `.env.example` to `.env`, set `ANTHROPIC_API_KEY` and run:

```bash
python calistir.py ilanlar/spike-2026-1874068.json
```

This command calls the paid Claude API.

## Project structure

| Path | Contents |
|---|---|
| `src/` | Collection, filtering, extraction, matching and email |
| `yonet.py` | Command-line tool for companies, profiles and daily runs |
| `degerlendir/` | Evaluation script and labelled tenders |
| `dagitim/` | systemd service, timer and backup script |
| `tests/` | Automated tests, which make no real API calls |

Code, comments and emails are in Turkish because the users are Turkish companies.

## Limitations

- The evaluation set has only three labelled tenders so far, so no accuracy figure is claimed.
- The output supports a decision. Always check the official tender documents before bidding.
