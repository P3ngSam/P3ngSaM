# Hi, I'm Sam Peng (`P3ngSaM`)

Full-stack engineer building **100% browser-local, zero-upload bookkeeping, tax-prep & PDF privacy utilities** — disconnect your Wi-Fi to prove 0 bytes leave your machine.

### Live Product Suite

- **[LocalStatement](https://localstatement.p3ngsam.com/)** — 5 offline-ready browser tools built for tax season (`$12` early-bird one-time, no subscription):
  - **[1099-K & Payout Reconciler](https://localstatement.p3ngsam.com/reconcile/)** — bridges IRS Form 1099-K Box 1a vs Stripe, Shopify & PayPal payouts with balanced double-entry clearing journals (`$0.00` residual) and 4-tab live-formula CPA Excel workpapers
  - **Bank Statement PDF -> CSV / Excel / QuickBooks (`.qbo`)** with integer-cent running balance checks
  - **[True Irreversible PDF Redactor](https://localstatement.p3ngsam.com/redact/)** — physically overwrites canvas pixels and strips all `/Info` & XMP metadata
  - **[Bank CSV Cleaner & Deduplicator](https://localstatement.p3ngsam.com/csv-to-qbo/)** — merges overlapping months, fixes `DD/MM` vs `MM/DD` & credit card sign flips, exports QuickBooks / Xero / QBO
  - **[Batch Invoice PDF Extractor](https://localstatement.p3ngsam.com/invoices/)** — extracts vendor, invoice #, tax & total to live-formula `.xlsx`

### Open-Source CLI Tools (MIT, Zero Dependencies)

- **[stripe-1099k-reconcile](https://github.com/P3ngSaM/stripe-1099k-reconcile)** — Local Node CLI reconciling Stripe, Shopify & PayPal CSVs against bank deposits and Form 1099-K Box 1a with integer-cent conservation proofs.
- **[contract-redline-audit](https://github.com/P3ngSaM/contract-redline-audit)** — Zero-dependency Node CLI auditing freelance SOWs, NDAs & leases for 12 common red-flag clauses + HTML/formula-safe redline memos ([browser UI](https://localstatement.p3ngsam.com/contract-check/))
- **[pdf-redaction-audit](https://github.com/P3ngSaM/pdf-redaction-audit)** — Local Node + Python checker detecting whether "black-boxed" PDFs still leak hidden text, sensitive patterns, or metadata (never prints raw matched values).
- **[bank-csv-to-qbo](https://github.com/P3ngSaM/bank-csv-to-qbo)** — Offline Node CLI to clean, merge, deduplicate, and convert messy bank CSVs into QuickBooks Online (3/4-col), Xero CSV, or OFX 1.02 / `.qbo`.

### Technical Write-Ups

- [How I Built a Zero-Upload Bank Statement PDF Parser in the Browser with pdf.js and Integer-Cent Verification](https://dev.to/sam_peng/how-i-built-a-zero-upload-bank-statement-pdf-parser-in-the-browser-with-pdfjs-and-integer-cent-1b4e)
- [Reconciling Amazon Seller Central Flat File V2 Settlement TSVs in Pure JS (24 Columns, Reserves & $0.00 Residual)](https://dev.to/sam_peng/reconciling-amazon-seller-central-flat-file-v2-settlement-tsvs-in-pure-js-24-columns-reserves--4m4a)
- [Reconciling Form 1099-K Box 1a Against Stripe & Shopify Payouts with Integer-Cent Double-Entry Math (Zero Uploads)](https://dev.to/sam_peng/reconciling-form-1099-k-box-1a-against-stripe-shopify-payouts-with-integer-cent-double-entry-math-162e)
- [Why Black Boxes Don't Redact PDFs (and How I Built a 60-Line Pure-JS PDF 1.4 Flattener + Zero-Dep Leak Auditor)](https://dev.to/sam_peng/why-black-boxes-dont-redact-pdfs-and-how-i-built-a-60-line-pure-js-pdf-14-flattener-zero-dep-3b9c)
