# Lesson 4: n8n + Ollama (free local AI)

Check free-text expense claims with a free AI model running on your own PC. No OpenAI key, no monthly bill.

## What it does
1. Reads `expenses-january.xlsx` (20 claims, free-text descriptions).
2. **Information Extractor + Ollama Chat Model** (`qwen2.5:3b`, temperature 0) returns a category (one of 7) and `contains_alcohol` (true/false).
3. **Prepare review** (Edit Fields) brings back Employee, Amount, Description and sets `Needs review` with a rule:
   `{{ $json.output.contains_alcohol || $json.output.category === 'Personal' }}`
4. **Needs review?** (If) writes `needs-review-january.xlsx` and `approved-january.xlsx`.

Tested result: 5 claims to review, 15 approved; 18 of 20 categories right, the same every run.

## Setup
1. Install Ollama from ollama.com, then run `ollama pull qwen2.5:3b` (1.9 GB).
2. Import `expense-check-ollama.json` into n8n v3.
3. Create the Ollama credential with Base URL **`http://host.docker.internal:11434`**.
   `localhost` fails when n8n runs in Docker, because localhost is the container itself.
4. Copy `expenses-january.xlsx` into your `.n8n-files` folder and click **Execute workflow**.

## If it crashes with "Model output doesn't fit required format"
Small models need clear instructions. Keep the system prompt in the Information Extractor (one line per category, and what counts as alcohol).
