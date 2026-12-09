# MP1 · Prompt Lab — Compare LLM Strategies

This project compares four prompting strategies for extracting a company name, job role, and minimum required years of experience from job postings.

## Project files

- `data/job_snippets.jsonl` — the job postings used for the comparison
- `data/golden_set.jsonl` — reference answers for scoring
- `learner/mp1_prompt_lab.ipynb` — the end-to-end notebook, including the comparison table
- `learner/mp1_writeup.md` — findings and recommendations
- `learner/mp1_results.json` — saved extraction results
- `learner/mp1_scored_results.json` — saved evaluation scores
- `learner/MP1_FAQ.md` — project FAQ
- `requirements.txt` — Python package requirements

## Run the project

1. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Set the `OPENAI_API_KEY` environment variable before running the notebook. Keep the key private; do not add it to the notebook or commit it to GitHub.

3. Open `learner/mp1_prompt_lab.ipynb` and run its cells in order. Run it with `learner/` as the working directory so the notebook can find the sibling `data/` folder.

The notebook compares zero-shot, few-shot, structured, and chain-of-thought prompting. It measures field accuracy, parse success, judge score, extraction cost, and median latency.

## Saved results and intermediate cells

Step 3 implements the extraction calls for all 10 snippets and four strategies. Its results cell loads `learner/mp1_results.json` when it exists; otherwise, it runs the calls and saves the responses there. The following Step 3 cells validate and inspect those saved results without making additional extraction calls.

In Step 4, accuracy and parse success are calculated locally from the saved extractions. The judge is called only for strategy/snippet pairs that do not already have a saved score. Scores are saved to `learner/mp1_scored_results.json` as the work proceeds, so completed pairs are reused if the cell is run again. This caching is intentional and keeps the notebook complete while avoiding unnecessary repeat API calls.

The comparison table's extraction cost covers extraction calls and excludes separate LLM judge calls.

To generate fresh extraction results, remove or rename `learner/mp1_results.json` before running the extraction cell. To obtain fresh judge scores, remove or rename `learner/mp1_scored_results.json` before running the scoring cell. Fresh runs make new API calls and may incur additional cost.

## GitHub repository

[week5-prompt-strategy-comparison](https://github.com/dvinothkumar86-create/week5-prompt-strategy-comparison)