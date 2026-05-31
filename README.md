# Payer Policy Intelligence — PA Policy Extraction \& Access Scoring

A reproducible GenAI pipeline that reads payer Prior-Authorization (PA) policy PDFs, extracts the **12 business parameters**, derives a **0–100 Access Quality
Score**, and writes `result.xlsx` (one row per `Filename + Brand`).Built for the Groq free tier using **open-source Llama models only**
(`llama-3.1-8b-instant`, `llama-3.3-70b-versatile`).

\---

## How to run (the only steps an evaluator needs)

```bash

# 1. Open Google Collab (The syntax below is compatible with Google collab only, not checked on other platforms like terminal)



# 2. Upload the zip file in Google collab


# 3. Unzip the submission and enter it

!unzip /content/deepanshu_chachan_49132.zip


# 4. Enter the project folder

%cd /content/deepanshu_chachan_49132

# 5. install system OCR deps + Python deps
# Installs Tesseract (for OCR/reading images) and Poppler (for handling PDFs)
!apt-get update && !apt-get install -y tesseract-ocr poppler-utils

# Installs the specific Python libraries required for this project
!pip install -r requirements.txt

# 6. Plug in credentials

# Go to /content/deepanshu_chachan_49132/.env.example then edit .env by double-clicking and set GROQ_API_KEY then write below code

cp .env.example .env

# 7. Put the policy PDFs in input/pdfs/   (already included in this ZIP)

# 8. Run the driver file
# already uploaded result.xlsx in /output/result.xlsx for time saving otherwise it takes average 90 min to run fully. 
# It will skip the already uploaded data
# if you need the new output to get generated then first delete already existing output/result

!python run.py --rowplan ./input/PA_Business_Rules.xlsx



```

Output lands in **`output/result.xlsx`**.

`.env` is loaded automatically (via `python-dotenv`); if `GROQ_API_KEY` is unset
the pipeline runs in **offline/cache-only** mode and tells you so.

\---

## Repository layout

```
pa\_intelligence/
├── run.py                     # driver: ingest -> extract -> score -> write
├── requirements.txt
├── input/
│   ├── PA_Business_Rules.xlsx # eval row-plan + rules (auto-discovered by run.py)
│   └── pdfs/                  # <-- policy PDFs live here (relative path)
├── .env.example               # set GROQ\_API\_KEY here
├── config/
│   ├── parameters.yaml        # 12 params + retrieval routing + groups
│   ├── brands.yaml            # PsO market basket: branded vs generic, aliases
│   └── scoring.yaml           # Access Score rubric + FDA-label baselines
├── src/
│   ├── ingest.py              # PDF -> text/tables (+OCR fallback)
│   ├── segment.py             # deterministic section segmentation
│   ├── chunk_index.py         # chunking + hybrid (dense + BM25) retrieval
│   ├── brands.py              # brand/indication detection + row planning
│   ├── llm_client.py          # Groq client + rate/token governor + cache
│   ├── extract.py             # grouped, retrieval-fed LLM extraction
│   ├── step_logic.py          # deterministic step-count resolver (AND/OR/union)
│   ├── normalize.py           # validation + cross-field rules + FDA fallback
│   ├── scoring.py             # Access Quality Score (0-100)
│   └── assemble.py            # write result.xlsx
├── output/                    # result.xlsx
├── notebooks/PA_Pipeline_Colab.ipynb
└── docs/
    └── ACCESS_SCORE_FRAMEWORK.md   # Access Score logic / framework write-up
```

## Handling rate limits \& resuming

The Groq free tier is budget-constrained, especially the 70B model
(`RPD 1,000 / TPD 100,000`). The pipeline is built to cope:

* **Checkpointing**: `output/result.{xlsx,csv}` is rewritten after every file, so
a crash, disconnect, or rate-limit stop never loses completed work.
* **Resume**: just re-run `python run.py`. It reads the existing `result.xlsx`,
skips files already done, and continues. The on-disk LLM cache means redone
work costs \~0 tokens.
* **Smart retry**: on a per-minute 429 the client waits out the server's
`Retry-After` hint and retries; on a *daily* limit it checkpoints and stops
cleanly so you can resume later.
* **Model choice for step extraction** (the heaviest call):

```bash
  # default: 8B model (RPD 14,400 / TPD 500,000) -> a full 79-row run fits easily
  python run.py
  # use the 70B for step reasoning only if you have budget headroom:
  STEP_MODEL=large python run.py
  ```

Administrative + eligibility groups always run on the 8B.

If a run stops on a rate limit, wait for the per-minute window (or the next day
for a daily limit), then re-run the same command — it picks up where it left off.

## Reproducibility notes

* All paths are **relative**; nothing is hardcoded to a machine.
* LLM responses are **cached on disk** (`\cache`), so re-runs are deterministic
and cost \~0 tokens.
* Temperature is `0.0`; counting/scoring are pure-Python (not LLM arithmetic).
* The pipeline degrades gracefully: a file that errors still emits NA-filled
rows so the submission stays complete.

  See `docs/ACCESS_SCORE_FRAMEWORK.md` for the Access Score logic and framework.

