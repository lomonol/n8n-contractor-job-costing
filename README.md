# Case Study: Contractor Job Costing

**Supplier invoices arrive by email, get read, matched to the purchase order and the delivery record, and post to QuickBooks as bills tagged to the right job; anything that does not match waits for a person to approve or decline it in Discord.**

![n8n](https://img.shields.io/badge/n8n-7_workflows,_97_nodes-EA4B71) ![LLM](https://img.shields.io/badge/LLM-invoice_extraction-blue) ![QuickBooks](https://img.shields.io/badge/QuickBooks_Online-bills-2CA01C) ![Discord](https://img.shields.io/badge/approval-Discord-5865F2) ![status](https://img.shields.io/badge/status-tested_on_30_synthetic_invoices-lightgrey)

| | |
|---|---|
| **Type** | Portfolio build (reference implementation, not a client engagement) |
| **My role** | Sole designer and builder: invoice extraction, three-way match rules, approval flow, QuickBooks bill posting, job budget tracking and reporting |
| **Scale** | 7 workflows, 97 nodes (sticky notes excluded), 5 n8n Data tables, 6 external services |
| **Stack** | n8n, Gmail, an OpenAI-compatible LLM (NVIDIA NIM), QuickBooks Online (sandbox), Discord, Google Sheets, Microsoft Excel (OneDrive), n8n Data tables |
| **Status** | Tested end to end on 30 labeled synthetic invoices (results below). Not run on real supplier mail or a live QuickBooks company. |
| **Results** | 30 of 30 invoices routed as labeled; 4 of 4 job totals exact to the cent; 2 of 2 duplicates caught (synthetic) |

---

## The problem
A small trade contractor runs several jobs at once and buys parts for all of them from a handful of suppliers. Invoices come in by email as PDFs. Someone has to key each one into the accounting system, check it against what was ordered and what actually arrived, and remember which job it belongs to. Mistakes are expensive in both directions: paying for parts that never arrived or at a higher price than agreed, or charging a part to the wrong job so nobody sees a job going over budget until it is too late. Auto-posting everything the AI reads is worse than doing it by hand, because a wrong read becomes a wrong bill.

## Outcome
- Every invoice email is read once and ends in exactly one state: posted, waiting for approval, rejected, timed out, duplicate, or needs manual handling.
- A bill is posted only when every line matches a purchase order line at the agreed price (within a set tolerance), the goods were received, and the total is under the auto-approve limit. Everything else asks a person first.
- Every bill line carries its job, so job spend is updated as bills post, and the owner gets one alert at 80% and one at 100% of each job's budget.
- The same invoice sent twice is never posted twice.
- On the 30-invoice synthetic test set: 30 of 30 invoices routed as labeled, and all 4 job totals matched the expected figures to the cent.

---

## Architecture

```mermaid
flowchart LR
  A["Gmail: invoice label"] --> B["JC 01 Inbox Watcher"]
  B -->|"one call per email"| C["JC 02 Process Invoice"]
  C --> D{"Clean match?"}
  D -->|"yes"| E["JC 03 Post Bill and Job Cost"]
  D -->|"needs a person"| F["Discord approve / decline"]
  F -->|"approved"| E
  C -->|"duplicate / unreadable / no PO"| G[("jc_invoices")]
  E --> H["QuickBooks bill"]
  E --> I[("jc_jobs spend")]
  E --> J["Owner Google Sheet"]
  E --> K["Discord budget alerts"]
  L["JC 04 delivery form"] --> M[("jc_po_lines qty received")]
  N["JC 05 weekly schedule"] --> O["Excel history + Gmail draft"]
  P["JC 99 Errors"] --> Q["jc_errors + Discord"]
```

### Stage by stage
| # | Stage | What it does | Why it is built this way |
|---|---|---|---|
| 1 | JC 01 Inbox Watcher | Polls one Gmail label every minute and calls JC 02 once per new email, passing only the message ID. | One run per invoice keeps failures isolated and makes each invoice traceable to one execution. |
| 2 | JC 02 read | Downloads the email, extracts the PDF text, checks the sender is a known supplier, then asks the LLM for a fixed schema (supplier, invoice number, date, PO, lines, subtotal, tax, total). | Image-only scans and unknown senders are stopped before the LLM is called. |
| 3 | JC 02 check | Normalizes the invoice number, checks for a duplicate key (supplier + invoice number), checks the lines add up, then looks up every line on its PO. | The model only reads; every decision is made by plain rules on the data it returned. |
| 4 | JC 02 decide | Auto-approves when all lines match within the price tolerance, are fully received, and the total is under the limit. Otherwise posts an approve/decline message in Discord that waits up to 48 hours. | A person sees the exact reason ("price above PO (+5%)", "6 billed, 3 received", "over auto-approve limit"). |
| 5 | JC 03 post | Builds a QuickBooks bill with a customer/job on every line (tax on the first line's job), posts it with 3 tries, marks the invoice posted. | Job tagging happens at line level, so one invoice can cost two jobs. |
| 6 | JC 03 job cost | Sums spend per job, updates `jc_jobs`, sends the 80% and 100% alerts once each, and updates the owner's Google Sheet. | Alert flags on the job row stop repeat alerts. |
| 7 | JC 04 Log Delivery | A form for the site crew: PO, SKU, quantity; adds to the quantity received on the matching PO line. | Receiving data is what makes the three-way match possible. |
| 8 | JC 05 Weekly report | Every Monday 07:00: one row per job appended to the Excel history, the owner Sheet re-synced, and a Gmail **draft** with both links. | The accountant gets a history; nothing is emailed without a person. |
| 9 | JC 99 Errors | Error workflow for JC 01-05: logs the failed node and message to `jc_errors` and posts it to Discord with a link to the run. | Failures are visible, never silent. |

---

## Deep dives

### The LLM contract
The Information Extractor node asks for one invoice in a fixed schema: supplier name, invoice number, invoice date, PO number, subtotal, tax, total, and lines (SKU, description, quantity, unit price, line total, and the PO number printed on the line if any). Temperature is 0. The output then goes through a `Normalize` step that trims and upper-cases the invoice number and SKUs, builds the duplicate key, and checks that the line totals add up to the subtotal (`math_ok`).

### The rule that decides
Each line is looked up on `jc_po_lines` by PO number + supplier + SKU and gets one status: `ok`, `price above PO`, `not fully received`, or not on the PO. The `Decide` node collects the problems into one readable string and sets `over_limit` when the total is above `auto_approve_limit`. No problems and not over the limit → auto-approve. Anything else → Discord. Both thresholds live in one `Settings` node (`price_tolerance_pct` 2, `auto_approve_limit` 5000).

### Job costing
Every bill line carries a QuickBooks customer reference for its job (jobs are sub-customers). After the bill posts, the lines are grouped by job, the job's spend is updated, and a Switch node checks `pct >= 100` and `pct >= 80` against the job's alert flags, so each alert fires once per job.

---

## Decision log

### Decision 1: the model reads, rules decide
- **Options:** let the LLM judge whether an invoice is OK, or only extract fields.
- **Chose:** extraction only; matching, tolerance and limits are plain node logic.
- **Safeguard:** a wrong read shows up as a mismatch and goes to a person instead of becoming a bill.

### Decision 2: approval in Discord, with a timeout
- **Options:** email approval, a web form, or a chat button.
- **Chose:** Discord approve/decline buttons that wait up to 48 hours, then mark the invoice `timed_out`.
- **Cost:** the approver needs Discord; swappable for Slack or email (see Configuration).

### Decision 3: one run per invoice
- **Options:** process a whole poll as a batch, or one sub-workflow run per email.
- **Chose:** one run per email, called with only the message ID.
- **Cost:** see the pacing note in Configuration.

---

## Failure modes I designed for
| What goes wrong | What happens |
|---|---|
| Same invoice sent twice | Second copy is logged as `duplicate`, Discord is told, nothing is posted. |
| Image-only scan or no PDF | `needs_manual` "No readable PDF", the LLM is not called. |
| Sender not in the supplier list | `needs_manual` "Unknown sender". |
| No PO number or no invoice number | `needs_manual` with the reason. |
| Price above PO, short delivery, over the limit | Waits for a person in Discord with the reason. |
| Nobody answers in 48 hours | `timed_out`, not posted, Discord is told. |
| QuickBooks rejects the bill | 3 tries, then the failure reason is stored and posted to Discord. |
| Any node fails | JC 99 logs it to `jc_errors` and posts it to Discord. |

## Data model
| Table | Purpose / fields used |
|---|---|
| `jc_suppliers` | Supplier name, sender email, QuickBooks vendor ID. |
| `jc_po_lines` | PO number, job, QuickBooks job ID, supplier, SKU, description, quantity ordered, unit price, quantity received. |
| `jc_invoices` | One row per invoice email: key, supplier, invoice no., PO, status, reason, approved by, QuickBooks bill ID, Gmail message ID, total, timestamps. |
| `jc_jobs` | Job number and name, QuickBooks job ID, budget, spent, 80% and 100% alert flags. |
| `jc_errors` | Workflow, node, message and execution link for every failure. |

Seed data for the first three is in [`samples/`](samples).

## Testing and verification

**How it was tested.** 30 synthetic invoice PDFs from three fictional suppliers, made by a script with the expected result for each written into [`samples/answer-key.csv`](samples/answer-key.csv) before any were sent. Mix: 13 clean, 1 over the auto-approve limit, 2 within the 2% price tolerance, 3 above it, 3 short deliveries, 2 split across two jobs, 2 without a PO, 2 image-only scans, 2 duplicates. Each was emailed into the watched label one at a time about 75 seconds apart, through the real chain: Gmail → LLM read (`nvidia/nemotron-3.5-bolt-e4b` on NVIDIA NIM) → QuickBooks Online **sandbox** → Discord, where a person answered the 7 approval prompts as the answer key says (6 approve, 1 decline). Single run.

| Measure | Result |
|---|---|
| Invoices routed as labeled | 30 of 30 |
| Readable invoices extracted correctly (supplier, invoice no., PO, total) | 28 of 28 |
| Image-only scans sent to manual handling | 2 of 2 |
| Duplicates caught, none posted twice | 2 of 2 |
| Job totals equal to the expected figures, to the cent | 4 of 4 |
| Budget alerts | the one job that crossed 80% and 100% got each alert once; no other job alerted |
| Weekly report | 4 rows (one per job) in the Excel history, owner Sheet matching `jc_jobs` |
| Time from JC 02 start to posted bill (auto-approved) | about 7 seconds, plus up to 60 seconds waiting for the Gmail poll |

### What did not go perfectly
- **Same-job race.** Spend is read, added to and written back per run. Two invoices for the same job processed at the same moment could overwrite each other's update, so the test run sent invoices one at a time and approvals were answered a few seconds apart. Fixable with a queue or a single-writer step per job.
- **Model choice.** The first models tried were retired or hung on the provider during testing; the exported model is the one that passed a probe of the same prompts. Any OpenAI-compatible model can be swapped in.
- **QuickBooks error branch.** Not triggered in this run (the sandbox accepted every bill).
- **Scope.** Synthetic data, one run, one approver: a regression baseline, not production accuracy.

## Configuration and swap-ins
Everything below is a setting or a node swap, not a rewrite. The defaults are what I used because they are free or cheapest, not because the design needs them.

| What | Default here | Change it to |
|---|---|---|
| LLM | `nvidia/nemotron-3.5-bolt-e4b` via NVIDIA NIM (OpenAI-compatible credential) | Any OpenAI-compatible chat model; keep temperature 0. |
| Price tolerance | 2% (`Settings` in JC 02) | Your purchasing policy. |
| Auto-approve limit | 5,000 (`Settings` in JC 02) | Your approval threshold. |
| Approval channel | Discord approve/decline, 48 h wait | Slack, Teams or Gmail send-and-wait nodes. |
| Accounting | QuickBooks Online sandbox | Your QuickBooks company (realm ID and accounts in JC 03 `Settings`). |
| Owner view | Google Sheet | Any sheet or dashboard fed from `jc_jobs`. |
| Accountant history | Excel in OneDrive | Google Sheets or a database table. |
| Pacing | One invoice email per Gmail poll in tests | Keep same-job invoices apart, or add a queue (see the race note above). |

## Skills used
- **Document AI extraction:** LLM structured output from invoice PDFs with a fixed schema and code-side validation.
- **Three-way match:** PO, receiving and invoice checks with price tolerance and limits.
- **Human-in-the-loop approval:** Discord send-and-wait with timeout handling.
- **Accounting integration:** QuickBooks Online bills with line-level job (customer) tagging via the REST API.
- **Workflow architecture in n8n:** sub-workflows, Data tables, error workflow, idempotent duplicate keys.
- **Reporting:** live Google Sheet, weekly Excel history, Gmail drafts.

## Repository
| File | Purpose |
|---|---|
| `workflows/00-quickbooks-setup.json` | One-off helper that creates the sandbox vendors and jobs (two nodes disabled on purpose). |
| `workflows/01-inbox-watcher.json` | Gmail trigger, one JC 02 call per email. |
| `workflows/02-process-invoice.json` | Read, check, match, decide, approval. |
| `workflows/03-post-bill-and-job-cost.json` | QuickBooks bill, job spend, alerts, owner Sheet. |
| `workflows/04-log-delivery.json` | Delivery form for the site crew. |
| `workflows/05-weekly-job-cost-report.json` | Weekly Excel history, Sheet re-sync, Gmail draft. |
| `workflows/99-errors.json` | Error workflow. |
| `samples/seed-*.csv` | Seed rows for `jc_suppliers`, `jc_jobs`, `jc_po_lines`. |
| `samples/answer-key.csv`, `samples/expected-job-costs.csv` | The labeled test set and expected job totals. |
| `samples/invoices/` | Four example invoice PDFs: clean, split across two jobs, price above PO, image-only scan. |

### Run it yourself
1. Import the workflows into n8n. All are exported **inactive**.
2. Replace every placeholder (`REPLACE_ME`, `YOUR_*`, `WORKFLOW_ID_*`), re-select credentials, re-link the Execute Workflow nodes and set JC 99 as the Error workflow on JC 01-05.
3. Create the five Data tables (fields above) and load the seed CSVs; point every Data table node at your tables.
4. Connect a QuickBooks Online sandbox and create the vendors and jobs (JC 00 helps); put their IDs in the seed rows.
5. Create a Gmail label for invoices and a filter that applies it without skipping the inbox, then email one sample PDF from an address listed in `jc_suppliers`.

Brand names, people and addresses are fictional demo data. MIT licensed.
