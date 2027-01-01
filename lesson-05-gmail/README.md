# Lesson 5: Gmail automation with n8n and free local AI

Read your Gmail, sort the obvious emails with plain rules, let a free AI model on your own PC sort the rest, add Gmail labels and a star, and save draft replies for support emails. **Nothing is ever sent.**

## Files
| File | What it is |
|---|---|
| `workflows/0-seed-test-inbox.json` | Puts the 34 practice emails into a Gmail inbox with the Gmail API `messages.insert` call (it **sends nothing**). Change the `To:` line to your own address first. |
| `workflows/1-read-and-filter.json` | Example 1: Gmail **Get Many** with Simplify off and the search `is:unread from:example`. |
| `workflows/2-rules-before-ai.json` | Example 2: a **Switch** with two rules (List-Unsubscribe header → Newsletter, known supplier → Invoice) and a fallback output **Needs AI**, plus Add Label nodes. |
| `workflows/3-ai-sorts-the-rest.json` | Example 3: the **Text Classifier** + Ollama `qwen2.5:3b` (temperature 0) on the Needs AI output, with the improved system prompt, *Output on Extra Other Branch*, one Add Label node per branch and Starred on Support. |
| `workflows/4-draft-replies.json` | Example 4: a **Basic LLM Chain** writes a reply for each support email and **Gmail Draft → Create** saves it in the same thread. |
| `workflows/practice-solution-receipts.json` | Practice solution: receipts → Information Extractor → If (amount above 0) → Excel file + Receipts label, or a Check label. |
| `test-emails.json` | The 34 made-up emails (24 for the lesson, 10 receipts for the practice) and the label a person would give each one. |

## Setup
1. n8n v3 and Ollama from lesson 4 (`ollama pull qwen2.5:3b`, Ollama credential Base URL `http://host.docker.internal:11434`).
2. A Google Cloud project with the Gmail API on and an OAuth client of type *Web application*. The redirect URI is the one shown in n8n's Gmail credential window (for example `http://localhost:5678/rest/oauth2-credential/callback`).
3. In n8n create a **Gmail OAuth2** credential, paste the client ID and secret, sign in and allow the scopes.
4. In Gmail create the labels Invoices, Support, Sales leads, Newsletters, Other, Sorted, Receipts and Check.
5. Import a workflow, then **re-pick the Gmail credential and the labels in every Gmail node** (label IDs are different in every inbox).

## Results we measured (24 lesson emails, CPU only)
| Setup | Right |
|---|---|
| AI alone, default prompt | 14 of 24 |
| AI alone, improved prompt | 17 of 24 |
| Rules + AI (full workflow) | 21 of 24 |

About 4 seconds per email. With the default prompt, 5 emails went to the no-clear-match output and 3 went down two branches at once, because the small model marked a category *and* the extra `fallback` key as true.

Practice run: 9 receipts to Excel, 1 flagged Check. The first version invented an amount ("Alibaba Cloud 75.99") for the email whose amount is only in an attachment; the system prompt line *Only extract values that are written in the email text... Never guess.* fixed it.

## Troubleshooting
| Problem | Fix |
|---|---|
| `redirect_uri_mismatch` | The redirect URI in Google Cloud must match n8n's exactly, slash included. |
| Works for 7 days, then an authorization error | The Google app is still in **Testing**: refresh tokens expire after 7 days. Publish the app (Audience → Publish app), or sign in again. |
| "Google hasn't verified this app" | Normal for your own app: click **Continue**. |
| No `headers` / `text` in the Gmail output | Turn **Simplify** off. Simplify only returns metadata and a snippet. |
| Emails disappear after the Text Classifier | *When No Clear Match* is on **Discard Item**. Set it to **Output on Extra Other Branch**. |
| One email goes down two branches | Use the improved system prompt (name the business, ask for all five keys, exactly one true). |
| `ECONNREFUSED` on the Ollama credential | Use `http://host.docker.internal:11434`, not `localhost` (lesson 4). |
| Old emails processed again | Add `-label:Sorted` to the Gmail search. |

## Links
- n8n Gmail node docs: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/
- n8n Google OAuth setup: https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/
- Gmail search operators: https://support.google.com/mail/answer/7190
- Text Classifier node: https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.text-classifier/

All emails, names and companies in the test data are made up (`.example` domains).
