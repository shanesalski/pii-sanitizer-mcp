# PII Redaction & Document Sanitizer (MCP Server)

Public guide for the PII Redaction & Document Sanitizer. The source code is private. This repo holds the public guide, the benchmark results and a short visual page.

- Run it on Apify: https://apify.com/saucys/pii-sanitizer-mcp
- Benchmark page: https://shanesalski.github.io/pii-sanitizer-mcp/

The Actor is public on the Apify Store and priced per event. You need an Apify account and your own Apify API token to use it. It is All Rights Reserved. See [Licence](#licence).

Mask **personal data, API keys and secrets** in text, JSON, PDFs, DOCX files and scanned images **before** you send them to Claude, ChatGPT, Gemini or another AI. Then **restore** the real values in the AI's reply.

```text
You send:     Contact Jane Doe at jane.doe@example.com about SSN 123-45-6789.
The AI sees:  Contact [person·1] at [email·1] about SSN [ssn·1].
You get back: the AI's answer, with the real values restored.
```

- **Works where you work:** AI agents over MCP (Claude, Cursor, ChatGPT) and automations (n8n, Make, Zapier, REST API).
- **Pay per use:** from $0.001 per call. No subscription.
- **No AI model sees your data:** masking uses fixed rules plus a local language model inside the Actor. Nothing is sent to an outside AI service.

## What it does

- **Mask and restore.** Choose standard tokens (`<EMAIL_ADDRESS_1>`) or short readable ones (`[email·1]`). The returned `token_map` restores them later.
- **Tolerates AI edits.** `rehydrate_text` still works if the AI changes brackets, spacing, case or separators (`< email_address_1 >`, `[email-1]`).
- **Finds secrets.** OpenAI, Anthropic, AWS, Stripe, GitHub, Slack, Google, SendGrid, Twilio, NPM, PyPI and Hugging Face keys, JWTs, full private key blocks, and Postgres, MySQL, MongoDB, Redis and AMQP connection strings.
- **Reads documents.** PDF, DOCX, PNG, JPEG and TIFF become clean Markdown, then get masked. Up to 20 MB. Digital PDFs can have up to 100 pages. Scans take much longer, so send a few pages at a time.
- **Catches disguised values.** Look-alike Unicode letters, full-width digits, odd separators, common typos and OCR slips such as `S` for `5`.
- **Reads labels.** A value next to a label such as `SSN:`, `Card:`, `Password:` or `PIN:` is masked, even when a scan garbled it.
- **Avoids false alarms.** Order numbers, SKUs, invoice numbers, employee IDs and version numbers are left alone when they are labelled.

### Entity profiles

| Profile | Masks |
| :--- | :--- |
| `default` | Names, emails, phone numbers, US SSNs, payment cards, IBANs, IP addresses |
| `strict` | Everything in `default`, plus locations, dates, URLs, street addresses, postcodes, bank routing numbers, SWIFT codes, IPv6 and MAC addresses |

Pass `entities` to choose your own list. It replaces the profile.

## How accurate is it?

The numbers below are from build 1.2.2, measured on 20 December 2026. Per-page PDF routing was added in build 1.2.3. It changes which pages go to OCR, not the masking rules. We re-ran the Gretel and handwriting tests on build 1.2.6, also on 20 December 2026, and the counts did not change. Later builds, including the current build 1.2.15, have not had a full accuracy re-run.

We publish the hard results next to the easy ones. The developers ran every test, and no independent audit has been done. The source code and test scripts are private, so you cannot rerun these tests from this repo.

### Independent industry dataset

**Gretel Synthetic PII Finance** (Apache-2.0, 500 English test records, 3,396 labelled items, `strict` profile):

| Metric | All labelled types | Types this Actor supports |
| :--- | :--- | :--- |
| Recall (share of items fully masked) | 58.13% | **75.50%** |
| Precision | 59.10% | 57.84% |
| F2 score (favours recall) | 58.32% | **71.16%** |

Recall by type on the same records:

| Strong | Partial | Weak or not supported |
| :--- | :--- | :--- |
| IBAN 100%, SWIFT 100%, IPv4 100%, IPv6 97%, emails 95%, phones 95% | Date of birth 84%, SSN 82%, dates 78%, full names 73%, street addresses 63% | Card numbers 57%, routing numbers 50%, time 44%, passwords 30%, passports 17%, company names 3%, customer IDs 0%, driver licences 0% |

`strict` deliberately masks more than the dataset labels, which lowers precision.

### Our own regression suites

These small suites cover formats the Actor was built to handle. They show that known cases keep working. They do not predict accuracy on your data.

| Suite | Found / missed | False alarms | F2 | Restore accuracy |
| :--- | :--- | :--- | :--- | :--- |
| Offline baseline (16 records) | 19 / 0 | 0 | 100% | 100% |
| Showcase (27 records) | 37 / 0 | 0 | 100% | 100% |
| Simulated OCR errors (16 records) | 19 / 0 | 0 | 100% | 100% |

These suites run without name detection.

### Scans and handwriting

**Handwriting is the weakest area. Have a person check handwritten documents before you share the output.**

We ran two separate tests through the full document pipeline. We do not average them together.

**Test 1: real handwritten digits.** SSNs, phone numbers and card numbers built from digits that real people wrote by hand (MNIST), 360 values:

| Scan level | Fully masked (95% range) | Still visible | Unreadable | False alarms |
| :--- | :--- | :--- | :--- | :--- |
| Clean | **93.3%** (87.4 to 96.6) | 0.0% | 6.7% | 4 of 120 |
| Moderate scan | **89.2%** (82.3 to 93.6) | 2.5% | 8.3% | 5 of 120 |
| Heavy fax | **89.2%** (82.3 to 93.6) | 4.2% | 6.7% | 14 of 120 |
| All levels | **90.6%** (87.1 to 93.2) | 2.2% | 7.2% | 23 of 360 |

Up from 67.8% fully masked in v1.2.1. Real digits still visible: down from 25.0% in v1.2.1.

**Test 2: handwriting-style fonts.** Full forms set in six fonts, 1,440 values. This is not human handwriting. A font draws each letter the same way every time, so it is easier to read:

| Scan level | Fully masked (95% range) | Still visible | Unreadable | False alarms |
| :--- | :--- | :--- | :--- | :--- |
| Clean | **91.0%** (88.2 to 93.3) | 2.7% | 6.2% | 27 of 180 |
| Moderate scan | **91.5%** (88.6 to 93.6) | 2.3% | 6.2% | 25 of 180 |
| Heavy fax | **68.8%** (64.5 to 72.7) | 19.0% | 12.3% | 65 of 180 |
| All levels | **83.8%** (81.8 to 85.6) | 8.0% | 8.3% | 117 of 540 |

Up from 77.4% fully masked in v1.2.1.

Results vary by font: Caveat 99.6%, Dancing Script 91.7%, Shadows Into Light 87.9%, Cedarville Cursive 76.7%, Homemade Apple 73.8%, Reenie Beanie 72.9%.

**How we score it**

- **Fully masked:** every letter and digit that OCR read is hidden.
- **Still visible:** OCR read a recognisable version, and at least part of it was not hidden.
- **Unreadable:** OCR produced nothing recognisable. We do not count this as a success.
- Every value stays in the total, so poor OCR cannot raise the score.
- **False alarms** are harmless order, invoice and ticket numbers that were masked by mistake.

The label rules work best when a printed label such as "SSN:" sits beside each value. Fields with no label are not helped as much.

**What this does not show:** no test here uses a real form filled in by one person. The digits come from different writers and are evenly spaced. Joined-up human writing is not tested. The 95% range covers sample size only, not how different your documents are.

## Limits to know about

- No automatic tool finds everything. Review the output when a miss would cause harm.
- Name detection is tuned for English.
- This is a masking utility. It is not a HIPAA-compliant service and does not come with a BAA.
- The `token_map` contains the original values. Keep it private and never send it to the AI.

## Pricing

| Event | Price | When you pay |
| :--- | :--- | :--- |
| `text-sanitized` | **$0.003** | Per 10,000 characters of text |
| `document-page-sanitized` | **$0.020** | Per page. A DOCX file counts as one page |
| `text-rehydrated` | **$0.001** | Per restore call |
| `apify-actor-start` | $0.00005 per GB of memory | Once each time a run starts. About $0.0002 at the default 4 GB |

Failed requests and empty text are not charged, apart from the small start fee. If your spending limit cannot cover a request, it stops without charging.

## Connect over MCP

### Server address

```text
URL:    https://saucys--pii-sanitizer-mcp.apify.actor/mcp
Header: Authorization: Bearer <YOUR_APIFY_TOKEN>
```

Use your own Apify API token in the header. Never put it in the URL. Each client needs the URL and that header. The step-by-step guides are in [Connect your AI](#connect-your-ai).

Every request needs the token, including the health check. With it, `GET /health` returns `{"status": "ok", "service": "pii-mask"}`.

| Tool | Main inputs |
| :--- | :--- |
| `sanitize_text` | `text` |
| `sanitize_document` | `document_url` or `document_base64` |
| `rehydrate_text` | `text`, `token_map`, `fuzzy` |
| `check_document` | `document_url` or `document_base64`. No event charge. Says which PDF pages need OCR |
| `start_document_job` | `document_url` or `document_base64`. Starts a background scan and returns a `job_id` |
| `get_document_job` | `job_id`. Returns the status, then the result once |

`sanitize_text` and `sanitize_document` also accept the options below. `start_document_job` accepts only `mode`, `entity_profile` and `token_style`.

| Option | Values | Default |
| :--- | :--- | :--- |
| `mode` | `mask_reversible`, `redact_permanent`, `hash` | `mask_reversible` |
| `entity_profile` | `default`, `strict` | `default` |
| `entities` | Your own list of types | Uses the profile |
| `token_style` | `standard`, `readable` | `standard` |
| `include_secrets` | `true`, `false` | `true` |
| `allowlist` | Exact strings to never mask | None |
| `score_threshold` | 0.0 to 1.0 | 0.45 |
| `hash_salt` | Private text for `hash` mode | Random for each call |

`sanitize_text`, `sanitize_document` and `rehydrate_text` accept an `idempotency_key`. Repeating an identical request with the same key within an hour is not charged again.

## Run it from n8n, Make, Zapier or the API

```json
{
  "action": "sanitize_text",
  "text": "Contact Jane Doe at jane.doe@example.com about SSN 123-45-6789.",
  "entity_profile": "default",
  "token_style": "readable"
}
```

The result is saved to the run's default dataset.

## Connect your AI

This server speaks the standard MCP protocol over HTTP. Any AI app that supports remote MCP servers with a header can connect. Apps change fast, so check the app's own help page if a menu name differs.

If an app cannot send a header, use the REST route below. It works with any tool that can make a web request.

### Claude Desktop

1. Open Customize, then Connectors.
2. Choose Add custom connector and paste the server URL.
3. Add the `Authorization` request header with `Bearer <YOUR_APIFY_TOKEN>`. Type the word `Bearer` yourself. The app sends the value exactly as you type it.

Header support for custom connectors is in beta and only some organisations can see it. If you do not see a Request headers section, use another client or the REST route.

### LM Studio (local models)

LM Studio runs models on your own computer and supports remote MCP servers from `mcp.json`. Use LM Studio 0.3.17 or newer.

1. Open the Program tab, then Install, then Edit mcp.json.
2. Add this entry and save:

```json
{
  "mcpServers": {
    "pii-mask": {
      "url": "https://saucys--pii-sanitizer-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

3. In Server Settings, turn on "Allow calling servers from mcp.json". If the server is not called, check this setting first.

### Ollama and other local tools

Ollama runs local models but has no built-in MCP client. Use a client that sits in front of it. Common options are `ollmcp` (a terminal client), Open WebUI, and `ollama-mcp-bridge`. Each one takes the same URL and header. These are third-party projects. Check their own docs for the current setup.

### Other AI apps and automations

- **n8n, Make and Zapier:** use the Apify integration, or call the REST route from an HTTP step. Send the token in the `Authorization` header.
- **REST API:** call the Actor with your token in the header. The result comes back as JSON.
- **Other MCP clients:** set the URL and the `Authorization` header. The server uses the Streamable HTTP transport.

### Keep your AI local

The language model can run on your own computer. Your model then never sees the raw personal data. The masking step runs on Apify, so the text you sanitize leaves your computer for that one call. Keep the `token_map` on your side. It holds the real values, so never send it to the model.

If you need the whole chain on your own machine, do not use this Actor. Use a local masking tool instead.

### Troubleshooting

- **401 Unauthorized:** the token is missing, wrong, or lacks access to the Actor. Check the `Authorization: Bearer` header.
- **Connection fails with a header set:** update your client. Some older LM Studio versions had a bug with headers on remote servers.
- **Tools do not appear:** make sure the URL ends in `/mcp` and the app has refreshed its server list.
- **Scanned documents are slow:** that is expected. Send one to five pages at a time.
- **Background scans:** a scan starts a job and returns a job ID at once. Check it with the job ID. A job is kept for at most 10 minutes, and its result is handed over once. At most 2 scans run at once. You are charged once, when the result is ready. A failed job is not charged.

## FAQ

**Does it keep my data?** MCP calls are processed in memory and not stored. Actor runs keep their input and output in your Apify account until you delete them.

**Which AI models work?** Any model. The server does not depend on the model. It only needs a client that can call MCP tools or a web API.

**Why do scanned pages cost more?** Scanned pages need OCR, which takes more compute time. Digital PDFs with a text layer skip OCR.

## Privacy and security

- **MCP calls:** text and documents are processed in memory. The Actor does not save them or write them to its logs.
- **Actor runs:** Apify stores the run's input and its result, including the `token_map`, in the Apify account that runs it. Delete the run's storage if you do not want that.
- **Document links:** private, internal and cloud-metadata addresses are blocked, including through redirects.
- **Scan jobs:** only the same credential that started a scan can check it. Anyone else gets `unknown`. A scan with no credential is refused, and nothing is started or charged.

## Support

Questions, bug reports and billing help: **support@sidelineshift.com**. Please do not send personal data or real documents by email. Describe the problem and the action you used instead.

## Licence

All Rights Reserved. Copyright (c) 2026 Shane Salski. You can use the hosted Actor through your own Apify account. You may not copy, host or redistribute the software without written permission from the owner. See [LICENSE](LICENSE).
