# LabelBudget

Use active learning to choose which text examples a human should label next.

Seed each class with labeled text. Pool entries include hidden labels to simulate an annotator. Each round retrains a multinomial naive Bayes classifier, queries the smallest top-two log-score gap, then reveals that label. The budget counts queries.

## Run locally

From this folder with Python 3.8 or newer, run the included synthetic example and tests. Only the standard library is required.

```bash
python3 app.py
python3 -m unittest -v
```

Copy sample.json and edit its values, then run `python3 app.py your-input.json`.

## Sample output

```json
{
  "queries": [
    {
      "index": 0,
      "text": "storm rain",
      "margin": 0.6931471805599454,
      "revealed": "weather"
    },
    {
      "index": 1,
      "text": "bass solo",
      "margin": 0.4462871026284194,
      "revealed": "music"
    }
  ],
  "training_size": 4
}
```

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["LabelBudget"]
    root --> n0["app.py: Application entrypoint"]
    root --> n1["sample.json: Structured JSON data / confi"]
    root --> n2["test_project.py: Automated test module"]
    root --> tests["Tests & Verification"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `LabelBudget` |
| **Status** | Active repository |
| **Files (tracked scope)** | 5 |
| **Primary Languages** | Python (2) |
| **Tests** | Included |
| **CI / Workflows** | Not configured |
| **License** | Not specified |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.gitignore` | File | 1 | Git ignore rules |
| `app.py` | File | 1 | Application entrypoint |
| `README.md` | File | 1 | Project documentation |
| `sample.json` | File | 1 | Structured JSON data / config |
| `test_project.py` | File | 1 | Automated test module |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Run tests** | `python3 -m unittest discover -p 'test*.py'` |
