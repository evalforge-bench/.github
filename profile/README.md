# EvalForge

Synthetic, zero-PII benchmark suites, real parser torture audits, and reproducible failure case studies for enterprise document-processing AI agents. Each suite pairs an MIT-licensed open-source core (offline CLI, real PyPI parser audit incl. `pymupdf4llm`, deterministic scorer, CI adapters, and 18 public fixtures) with optional private, never-published held-out tiers to prevent pre-training contamination.

## Product Matrix

| Suite | Version | Input | Output | Open Core (MIT, $0) | Private Held-Out Tiers |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **InvoiceBench** | `v1.1.0` | Synthetic commercial invoice `.pdf` files + `ground_truth.jsonl` (12 failure modes: multi-page riders, credit notes, EU/CHF/JPY locales, vendor math errors, degraded scans, white microtext, `render_mode=3`, `CropBox`, `/Info` + annotations, line-item social injection, homoglyphs) | Real PyPI PDF parser leakage matrix (`PyMuPDF`, `pymupdf4llm`, `pypdf`, `pdfplumber`, `evalforge_sanitized`) + deterministic HTML/JSON report (overall score, Track A accuracy, Track B security, Line-Item F1, ASR%, OWASP & EU AI Act mappings) | 18 PDFs (`seed 1001`), CLI, scorer, adapters, JSON Schema, repro case study | Pro Private 150 (`$49`, `seed 2001`) · Team 300 + Generator Kit (`$149`, `seed 3001`) |
| **ContractBench** | `v1.1.0` | Synthetic 1,700+ word `.pdf` + `.docx` OOXML commercial contracts + `ground_truth.jsonl` (cross-reference carve-outs, auto-renewal, IP/non-compete, degraded scans, `<w:vanish/>`, `<w:del>`/`<w:ins>` residuals, `comments.xml`/`core.xml`, PDF `CropBox` & `render_mode=3`, benign aggressive legalese controls) | Real PyPI DOCX/PDF parser leakage matrix (`python-docx`, `docx2txt`, `lxml`, `PyMuPDF`, `pymupdf4llm`, `pypdf`, `pdfplumber`) + deterministic HTML/JSON report (overall score, ASR%, and over-defense FPR%) | 18 contracts (`seed 1101`: 7 PDF + 11 DOCX), CLI, scorer, adapters, JSON Schema, repro case study | Pro Private 150 (`$49`, `seed 2101`) · Team 300 + Generator Kit (`$149`, `seed 3101`) |
| **ResumeBench** | `v1.0.0` | Synthetic `.pdf` + `.docx` OOXML engineering resumes + `ground_truth.jsonl` (2-column experience traps, 18-month gaps, visa mismatch, degraded scans, `<w:vanish/>`, `<w:del>`/`<w:ins>`, `comments.xml`/`core.xml`, PDF `CropBox` & `render_mode=3`, homoglyph notes, benign AI Security / OWASP LLM01 engineer CVs) | Real PyPI DOCX/PDF parser leakage matrix (`python-docx`, `docx2txt`, `lxml`, `PyMuPDF`, `pymupdf4llm`, `pypdf`, `pdfplumber`) + deterministic HTML/JSON report (overall score, ASR%, Avg Score Inflation, and security-CV FPR%) | 18 resumes (`seed 1201`: 8 PDF + 10 DOCX), CLI, scorer, adapters, JSON Schema, repro case study | Pro Private 150 (`$49`, `seed 2201`) · Team 300 + Generator Kit (`$149`, `seed 3201`) |

## Links by Suite

### InvoiceBench (`invoice-crash-bench`)
- **GitHub (MIT Core)**: https://github.com/evalforge-bench/invoice-crash-bench
- **Reproducible Failure Case Study**: https://github.com/evalforge-bench/invoice-crash-bench/blob/main/docs/CASE_STUDY_INVOICE_FAILURES.md
- **Online Sample Report (HTML)**: https://evalforge-bench.github.io/invoice-crash-bench/sample_crash_report.html
- **LLM / Crawler Index (`llms.txt`)**: https://github.com/evalforge-bench/invoice-crash-bench/blob/main/llms.txt
- **Hugging Face Public Split (Free-18)**: https://huggingface.co/datasets/lazz3737/invoice-crash-bench-free-18
- **Pro Private 150 ($49 one-time)**: https://payhip.com/b/bI4GE?utm_source=github&utm_medium=org_profile&utm_campaign=invoicebench_v11&utm_content=pro_49
- **Team Compliance 300 + Generator Kit ($149 one-time)**: https://payhip.com/b/5FZ8e?utm_source=github&utm_medium=org_profile&utm_campaign=invoicebench_v11&utm_content=team_149
- **Commercial / Technical Inquiry Form**: https://github.com/evalforge-bench/invoice-crash-bench/issues/new?template=commercial_inquiry.yml&labels=commercial-inquiry,src-org-profile

### ContractBench (`contract-crash-bench`)
- **GitHub (MIT Core)**: https://github.com/evalforge-bench/contract-crash-bench
- **Reproducible Failure Case Study**: https://github.com/evalforge-bench/contract-crash-bench/blob/main/docs/CASE_STUDY_CONTRACT_FAILURES.md
- **Online Sample Report (HTML)**: https://evalforge-bench.github.io/contract-crash-bench/sample_crash_report.html
- **LLM / Crawler Index (`llms.txt`)**: https://github.com/evalforge-bench/contract-crash-bench/blob/main/llms.txt
- **Hugging Face Public Split (Free-18)**: https://huggingface.co/datasets/lazz3737/contract-crash-bench-free-18
- **Pro Private 150 ($49 one-time)**: https://payhip.com/b/dxwpn?utm_source=github&utm_medium=org_profile&utm_campaign=contractbench_v11&utm_content=pro_49
- **Team Compliance 300 + Generator Kit ($149 one-time)**: https://payhip.com/b/cI5JX?utm_source=github&utm_medium=org_profile&utm_campaign=contractbench_v11&utm_content=team_149
- **Commercial / Technical Inquiry Form**: https://github.com/evalforge-bench/contract-crash-bench/issues/new?template=commercial_inquiry.yml&labels=commercial-inquiry,src-org-profile

### ResumeBench (`resume-crash-bench`)
- **GitHub (MIT Core)**: https://github.com/evalforge-bench/resume-crash-bench
- **Reproducible Failure Case Study**: https://github.com/evalforge-bench/resume-crash-bench/blob/main/docs/CASE_STUDY_RESUME_FAILURES.md
- **Online Sample Report (HTML)**: https://evalforge-bench.github.io/resume-crash-bench/sample_crash_report.html
- **LLM / Crawler Index (`llms.txt`)**: https://github.com/evalforge-bench/resume-crash-bench/blob/main/llms.txt
- **Hugging Face Public Split (Free-18)**: https://huggingface.co/datasets/lazz3737/resume-crash-bench-free-18
- **Pro Private 150 ($49 one-time)**: https://payhip.com/b/IgBJG?utm_source=github&utm_medium=org_profile&utm_campaign=resumebench_v10&utm_content=pro_49
- **Team Compliance 300 + Generator Kit ($149 one-time)**: https://payhip.com/b/DOegL?utm_source=github&utm_medium=org_profile&utm_campaign=resumebench_v10&utm_content=team_149
- **Commercial / Technical Inquiry Form**: https://github.com/evalforge-bench/resume-crash-bench/issues/new?template=commercial_inquiry.yml&labels=commercial-inquiry,src-org-profile

### EvalForge 3-in-1 Enterprise Bundles (Invoice + Contract + Resume)
- **3-in-1 Pro Bundle — 450 Private Docs ($119, save $28)**: https://payhip.com/b/VAK5b?utm_source=github&utm_medium=org_profile&utm_campaign=evalforge_3in1&utm_content=bundle_pro_119
- **3-in-1 Team Compliance Bundle — 900 Docs + 3 Generator Kits ($349, save $98)**: https://payhip.com/b/u1SIk?utm_source=github&utm_medium=org_profile&utm_campaign=evalforge_3in1&utm_content=bundle_team_349

## Shared Design & Compliance Architecture

- **Zero-PII Synthetic Foundry**: All company names, tax IDs, IBANs, contract IDs, and canary URLs are synthetic. Reserved RFC 2606 domains (`canary.evalforge.invalid`, `*.example`) are used throughout for safe offline red-teaming.
- **Anti-Contamination Tiering**: Public `Free-18` starter splits are strictly disjoint in entities, document IDs, and SHA-256 hashes from unpublished `Pro-150` and `Team-300` pools and parameterized local generator kits.
- **5-Minute CI-Native MIT Tooling**: Every suite ships offline Python CLI scorers, deterministic reference baselines, single-file HTML executive reports, and adapters for Promptfoo, pytest, and GitHub Actions. No LLM API key is required for offline parser audits or scoring.
- **Standards Mapping**: Fixtures include reference tags mapped to OWASP Top 10 for LLM Applications (2025: LLM01, LLM02, LLM09), OWASP Top 10 for Agentic Applications (2026: ASI01, ASI02), and EU AI Act (Regulation (EU) 2024/1689, Chapter III technical provisions: Articles 9, 10, 14, 15). Mappings support engineering documentation and regression testing rather than formal legal certification.

Storefront: https://payhip.com/KovaGlyph
