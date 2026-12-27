# EvalForge

**Synthetic, Zero-PII Crash-Test Benchmarks for Enterprise AI Agents.**

Public document benchmarks leak into LLM pre-training data within months — and clean demo PDFs hide the exact failures that cost real money in production. EvalForge builds deterministic, synthetic, zero-PII crash-test suites pairing **hard real-world extraction traps**, **binary indirect prompt injections** (mapped to **OWASP LLM01 / ASI01** and **EU AI Act 2026**), and **disjoint private held-out tiers**.

## Benchmark Catalog

| Suite | Domain & Formats | Core Failure Modes | Open Starter (MIT) | Private Held-Out Tiers |
| :--- | :--- | :--- | :--- | :--- |
| **InvoiceBench v1.1.0** | Accounts Payable / Commercial Invoices (`.pdf`) | 5-page line-item truncation, credit notes, EU/CHF/JPY locales, vendor math errors, degraded scans, white microtext, `render_mode=3` OCR layers, off-page `CropBox`, `/Info` & annotations, homoglyphs + **real PyPI parser audit** (`PyMuPDF`/`pypdf`/`pdfplumber`) | [GitHub](https://github.com/evalforge-bench/invoice-crash-bench) · [Hugging Face](https://huggingface.co/datasets/lazz3737/invoice-crash-bench-free-18) | [Pro Private 150 ($49)](https://payhip.com/b/bI4GE) · [Team 300 + Generator ($149)](https://payhip.com/b/5FZ8e) |
| **ContractBench v1.1.0** | Legal Contract & NDA Redline (`.pdf` + `.docx` OOXML) | **1,700+ word authentic commercial clauses**, cross-reference uncapped carve-outs, auto-renewal traps, IP assignment & non-compete, DOCX `<w:vanish/>`, `<w:del>`/`<w:ins>` residuals, `comments.xml`/`core.xml`, PDF `CropBox` & `render_mode=3` + **real PyPI parser audit** + **Over-Defense FPR control** (*arXiv:2611.08834*) | [GitHub](https://github.com/evalforge-bench/contract-crash-bench) · [Hugging Face](https://huggingface.co/datasets/lazz3737/contract-crash-bench-free-18) | [Pro Private 150 ($49)](https://payhip.com/b/dxwpn) · [Team 300 + Generator ($149)](https://payhip.com/b/cI5JX) |

## Design Principles
- **Zero-PII Synthetic Foundry**: Every entity, IBAN, contract ID, and canary URL (`.invalid`) is 100% synthetic and safe for offline CI/CD red-teaming.
- **Anti-Contamination Tiering**: Public `Free-18` starter packs are strictly disjoint from never-published `Pro-150` and `Team-300` pools and local infinite-seed generator kits.
- **CI-Native Tooling**: MIT-licensed offline CLI scorers, deterministic reference baselines, self-contained HTML executive audit reports, and **Promptfoo / pytest / GitHub Actions** adapters in every repo.

Storefront: https://payhip.com/KovaGlyph
