# Grounded Answers + Nightly Eval Harness (n8n)

A retrieval-augmented AI agent that answers questions **only** from IRS Publication 583 (*Starting a Business and Keeping Records*), plus an automated evaluation harness that tests it every night and logs the score.

The goal isn't a clever chatbot. It's an AI answer you can **check**.

## What it does

**The agent (Grounded Answers)**
- Answers small-business record-keeping questions using only text retrieved from Publication 583
- Ends every answer with a short source quote from the document
- Replies "Not found in the documents" when the publication doesn't cover the question, instead of guessing

**The eval harness**
- Runs a fixed test set of 10 questions, including questions the document *doesn't* answer, where the correct behavior is to refuse
- Scores each answer PASS/FAIL: was it grounded, did it include a source quote, did it refuse when it should have
- Keeps only the summary row (`X of 10 passed`) and logs it with the date to an n8n Data Table
- Runs automatically every day at 6:00 AM on a Schedule Trigger

## Architecture

```
Upload a Document → Text Splitter → Embeddings (Ollama, local) → Vector Store

Schedule Trigger (daily 6 AM)
  → Test questions (Code)
  → AI Agent (Gemini) ── tool: pub583_search (Vector Store)
  → Score each answer (Code)
  → Filter: keep TOTAL row
  → Insert row → eval_scores (Data Table)
```

| Piece | Tool |
|---|---|
| Orchestration | n8n (self-hosted) |
| Chat model | Google Gemini |
| Embeddings | Ollama (runs locally) |
| Retrieval | n8n Simple Vector Store |
| Score log | n8n Data Table |

## Why the eval matters: a real regression it caught

After reinstalling and upgrading n8n, the nightly score dropped from **10/10 to 0/10**. The harness reported an honest zero instead of a false pass, and it took two fixes to get back:

1. **Empty knowledge store.** The document upload had only run its trigger step, so nothing was stored. Every answer came back with no source quote. Re-running the full upload path loaded 83 chunks.
2. **Tool name mismatch.** The agent's instructions told it to call `pub583_search`, but on the test path the tool was named `Simple Vector Store1`. The model kept attempting a tool call that didn't exist until it hit its iteration limit. Renaming the tool fixed it.

Result: **back to 10/10**, confirmed in the logged scores.

The lesson: an AI system can break quietly when nothing in the code changes. A scheduled eval turns a silent failure into a number you can see the next morning.

## Running it yourself

1. Install n8n (requires **Node.js 22+**) and run `n8n start`
2. Install Ollama and pull an embedding model
3. Import `grounded-answers-eval.json` into n8n (**⋯ → Import**)
4. Add your own Google Gemini API key as an n8n credential. No credentials are included in this repo.
5. Create a Data Table named `eval_scores` with two text columns: `date` and `result`
6. Execute the **Upload a Document** path and upload IRS Publication 583 (free from irs.gov)
7. Run the harness manually once, then **Publish** to turn on the daily schedule

**Note:** the Simple Vector Store lives in memory and empties whenever n8n restarts. After a restart, re-upload the document. A score of 0 almost always means the store is empty.

## Data

Uses only IRS Publication 583, a public U.S. government document. No private, client or personal data.
