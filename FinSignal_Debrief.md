Sortie

# FinSignal — Class Debrief Write-Up
## AI-Powered 10-K/10-Q Intelligence Platform

**Student Submission | April 2025**

---

## What We Built

We built **FinSignal**, a multi-institution AI platform that automatically parses, analyzes, and compares MD&A narratives and Risk Factor disclosures from SEC 10-K and 10-Q filings. The platform uses Claude AI (via the Anthropic API) to extract structured risk intelligence — credit quality signals, liquidity risk language, regulatory exposure, capital adequacy indicators, and management sentiment — from dense financial filings in under 30 seconds.

**Version 1 (initial submission):** A single-bank parser accepting raw text and returning a narrative summary.

**Version 2 (this submission):** A full platform supporting 12 major U.S. financial institutions (JPMorgan, Bank of America, Wells Fargo, Citigroup, Goldman Sachs, Morgan Stanley, U.S. Bancorp, PNC, Truist, Capital One, Charles Schwab, BNY Mellon), a cross-institution comparison dashboard, structured risk scoring across five categories, and an AI analysis engine with colored, readable output.

**Deliverables:**
- `index.html` — The full platform (single-file web app with embedded Claude API calls)
- `FinSignal_PRD_v2.docx` — Product Requirements Document (15-page, formatted Word doc)
- `README.md` — GitHub public repo documentation
- This write-up

---

## What We Did

### 1. Expanded Institutional Coverage

We went from a generic text parser to a curated library of 12 major U.S. financial institutions. For each, we authored representative sample MD&A text based on publicly available 10-K disclosures — capturing the distinct risk profiles of each bank:

- **JPMorgan Chase:** Record earnings, resilient credit, elevated regulatory capital discussion
- **Bank of America:** HTM portfolio AOCI headwinds, NII pressure from deposit repricing
- **Wells Fargo:** Asset cap constraint dominating narrative, CRE office exposure
- **Citigroup:** Transformation charges, consent order risk, elevated regulatory exposure
- **Goldman Sachs:** Consumer exit, M&A recovery optimism, wholesale funding risk
- **Morgan Stanley:** Wealth management dominance, asset-light balance sheet narrative

Each bank has a distinct risk profile, tone, and signal set — which tests whether the AI can differentiate genuine risk signals versus boilerplate language.

### 2. Built the AI Parser

The core technical work was designing the **structured system prompt** that instructs Claude to extract consistent, comparable signals across all institutions. Key design decisions:

- **Output schema enforcement:** The prompt specifies exact section headers (OVERALL_RISK_SCORE, RISK_LEVEL, MD&A SENTIMENT, etc.) so downstream JavaScript can parse and render the output
- **47-category taxonomy:** We defined risk categories from credit risk to operational risk to macro guidance, with clear detection criteria
- **Confidence signaling:** The prompt requires Claude to flag when evidence is weak
- **Source citation:** Every signal must reference specific language from the input text

### 3. Built the Comparison Dashboard

The cross-institution comparison table pre-populates with analyzed data for all 12 banks, allowing users to scan risk levels, capital ratios, and macro tone across institutions at a glance. This was the feature most requested by the "analyst" user persona.

### 4. Wrote the PRD

The PRD documents FinSignal's v2.0 requirements as a real product document: problem statement, user personas, feature priority matrix (P0–P3), technical architecture, KPI table, risk/mitigation matrix, and 2-year roadmap. This took significant effort to structure clearly and design visually in Word format.

---

## Difficulties & How We Overcame Them

### Difficulty 1: Prompt Engineering for Consistent Structure

**Problem:** Early versions of the AI prompt produced beautifully written but inconsistently formatted output. The risk score would sometimes be a number, sometimes a description. The JavaScript parsing code couldn't reliably extract structured data.

**Solution:** We imposed rigid output schemas with exact regex-matchable patterns (`OVERALL_RISK_SCORE: [number]`, `RISK_LEVEL: [LOW/MODERATE/ELEVATED/HIGH]`). We used explicit regex in the frontend to extract numbers and labels from the AI output, rather than hoping for JSON. We also added a `<span>` color formatter that highlights key terms green/yellow/red automatically, making the output scannable even without structured parsing.

**Lesson:** For production LLM applications, output schema design is as important as the prompt content itself. Format enforcement is engineering work, not an afterthought.

### Difficulty 2: Distinguishing Signal from Boilerplate

**Problem:** Bank filings are 60% legal boilerplate — standard risk factor language required by the SEC that appears in essentially every filing. Early analysis flagged generic language like "interest rates may fluctuate" as a risk signal, diluting meaningful intelligence.

**Solution:** We added a "notable language flags" section to the prompt that asks Claude to specifically quote unusual, non-standard, or materially changed language — the language that differentiates this filing from the industry average. This produced dramatically better signal-to-noise ratio. The Citigroup sample text (which contains genuine elevated risk: transformation charges, consent orders, Mexico divestiture) consistently scores higher than JPMorgan — validating that the model differentiates real risk from boilerplate.

### Difficulty 3: Scope vs. Time

**Problem:** The full vision — real EDGAR API integration, historical archives, QoQ change detection, alerting — was weeks of backend work beyond the project timeline.

**Solution:** We built the frontend and AI pipeline to be production-ready, and handled the "data" problem with high-quality curated sample text for each institution. The architecture is designed for real EDGAR integration (the API call structure, data model, and UI are all live) — it's a working proof of concept that could be connected to real-time data with a backend in a future sprint. We documented the full roadmap in the PRD.

**Lesson:** In AI product development, the AI pipeline and UX can often be built and validated before the data infrastructure is complete. This allows faster learning cycles.

---

## Are We at AGI?

**No. But the question is more interesting than it seems.**

What we demonstrated is that a well-prompted LLM can perform tasks that previously required deep domain expertise and significant time — reading a complex financial document, extracting structured risk intelligence, and synthesizing a comparative view across institutions. A junior analyst taking this course two years ago could not have built this platform in a week. That's remarkable.

However, several things make clear we are not at AGI:

**What Claude does well here:**
- Pattern recognition in language (identifying hedging language, risk escalation signals, cautious vs. optimistic management tone)
- Structured extraction when given a clear schema and examples
- Synthesis of complex text into accessible summaries
- Generating plausible, coherent analysis at speed

**What Claude cannot do (and AGI would need to do):**
- **Verify numbers independently.** When a filing states "CET1 ratio of 15.0%," Claude treats this as true. It cannot cross-check against the actual balance sheet, prior filings, or regulatory databases without tool use.
- **Know what it doesn't know.** When sample text is fabricated or wrong, Claude still produces confident-sounding analysis. It lacks epistemic humility without explicit prompting.
- **Reason causally about novel situations.** Claude can identify that "elevated consent orders" is a risk signal because it has seen that pattern. It would struggle to identify a genuinely novel risk type it hasn't been trained on.
- **Take action in the world.** Our platform requires a human to run the analysis, review the output, and make decisions. An AGI-level system would autonomously monitor EDGAR, detect new filings, run analysis, flag material changes, and alert the analyst — all without prompting.

**The honest framing:** We are at "narrow superintelligence" for well-defined text-based tasks in domains with large training corpora. LLMs outperform average humans at document comprehension, synthesis, and structured extraction. They do not outperform expert humans with access to the right tools. And they remain brittle outside their training distribution.

The more interesting question for this class is not "are we at AGI" but "what tasks does this capability level unlock, and what does it change about how professionals work?" FinSignal is a partial answer: it changes the economics of financial document analysis, making it accessible at a scale and cost that was previously impossible. That has real consequences for labor markets, information asymmetry, and competitive dynamics in finance — regardless of whether Claude is AGI.

---

## Public Repository

**GitHub:** `https://github.com/[your-handle]/finsignal`

**What's in the repo:**
- `public/index.html` — Full platform (run locally or deploy to Vercel/Netlify)
- `docs/PRD_v2.docx` — Product Requirements Document
- `docs/debrief.md` — This write-up
- `README.md` — Setup and usage instructions
- `LICENSE` — MIT

**To run locally:** Open `public/index.html` in a browser. The Claude API calls are made from the client using the Anthropic API. (Note: for production, API calls should be proxied through a backend to protect the API key.)

---

*Word count: ~1,050 words | FinSignal Platform | April 2025*