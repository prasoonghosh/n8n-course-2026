# Lesson 6: Invoice PDFs to Excel with n8n and free local AI

Read a folder of supplier invoice PDFs, let a free AI model on your own PC pull out six fields, check the maths, and write an Excel file. Scanned PDFs go to a separate manual list instead of breaking the run.

## What it does
1. **Read invoice PDFs** reads every file matching `/home/node/.n8n-files/invoices/*.pdf` (one item per file).
2. **Extract from File** (Extract From PDF) gets the text layer of each PDF.
3. **Has text?** (If, `{{ $json.text }}` is not empty) sends real-text PDFs to the AI and scanned PDFs (no text layer) to the manual list.
4. **Information Extractor + Ollama Chat Model** (`qwen2.5:3b`, temperature 0) returns `vendor`, `invoice_number`, `invoice_date`, `subtotal`, `tax`, `total` from a JSON Schema.
   System prompt extra line: *For vendor, return only the company name, exactly as printed. Never add the city, state or address after it.*
5. **Invoice row** (Edit Fields) brings back the file name and adds `Maths OK`:
   `{{ Math.abs($json.output.subtotal + $json.output.tax - $json.output.total) < 0.01 }}`
6. **Convert to XLSX + Write** creates `invoices.xlsx` (good rows) and `needs-manual.xlsx` (scans).

Tested result on the 10 sample invoices: 60 of 60 fields right with the vendor rule (58 of 60 without it: two vendor names came back with the city added). About 16 seconds per invoice on a normal CPU. `invoice_11_scanned.pdf` lands in `needs-manual.xlsx`.

## Setup
1. Install Ollama from ollama.com and run `ollama pull qwen2.5:3b`.
2. Import `invoices-to-excel-ollama.json` into n8n v3.
3. Create the Ollama credential with Base URL `http://host.docker.internal:11434` (see lesson 4).
4. Copy `sample-invoices/*.pdf` into `.n8n-files/invoices/` and click **Execute workflow**.

## Why the scanned PDF broke the first version
A scan has no text layer, so Extract from File returns empty text and the Information Extractor stops the whole run with `Text for item 10 is not defined`. The If rule before the AI fixes it. Reading scans needs OCR, which is a separate tool.

All sample invoices are made up.
