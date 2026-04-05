# LLM-Based Request Classification with Prompt Engineering

## Overview

This project builds and evaluates an LLM-powered text classification system that routes homeowner service requests into one of three categories: **plumbing**, **electrical**, or **roofing**. It uses Google's Gemini API and structured prompt engineering to compare a minimal baseline prompt against a detailed, rules-based prompt — and tests the limits of each through adversarial examples.

---

## Problem Statement

Home services companies receive unstructured requests by phone, email, and web form. Manually triaging these requests is time-consuming and error-prone. This project explores whether a language model can reliably classify these requests with minimal supervision, and how prompt design affects accuracy and robustness.

---

## Approach

### Part 1 — Short Prompt (Baseline)
A compact prompt under 200 characters asks the model to classify each query using only a brief instruction. No examples or decision rules are provided.

```
Classify this home service query into one of: electrical, plumbing, roofing.
Respond with only the category. Query: {query}
```

### Part 2 — Adversarial Failure Analysis
Five ambiguous queries were crafted to expose weaknesses in the short prompt. Each query mixes keywords from multiple categories, causing the model to latch onto the wrong signal and misclassify.

Examples:
- *"Lights flicker every time I flush the toilet"* → target: plumbing, predicted: electrical
- *"Pipe burst and now my breaker box is sparking"* → target: plumbing, predicted: electrical

### Part 3 — Long Prompt (Structured)
A detailed prompt under 5000 characters adds:
- **Category definitions** with keywords for each service type
- **Decision rules** for ambiguous cross-category cases (e.g., root cause analysis)
- **Labeled examples** demonstrating correct reasoning

This structured approach is designed to reduce the ambiguity that caused failures in Part 1.

---

## Files

| File | Description |
|------|-------------|
| `project.ipynb` | Main notebook — all code, prompts, and results |
| `queries.txt` | 50 labeled homeowner service requests |
| `short-prompt.txt` | Baseline prompt template (Part 1) |
| `short-output.tsv` | Model predictions using the short prompt |
| `long-prompt.txt` | Structured prompt template (Part 3) |
| `long-output.tsv` | Model predictions using the long prompt |
| `mistakes.tsv` | 5 adversarial queries with target vs. predicted categories |
| `acknowledgements.txt` | Collaborators and AI tool usage disclosure |

---

## Tech Stack

- **Python 3.12**
- **Google Gemini API** (`gemini-2.5-flash`) via `google-genai`
- **pandas** — data handling and TSV output
- **python-dotenv** — secure API key loading

---

## Results

The short prompt correctly classified straightforward queries but failed consistently on ambiguous inputs that mixed keywords from multiple categories. The long prompt's decision rules and examples directly address these failure modes by requiring the model to reason about root cause rather than surface-level keywords.

> No aggregate accuracy metrics are reported — the dataset is not publicly labeled for scoring purposes.

---

## Why This Matters for Real AI Systems

In production AI systems — support routing, triage tools, safety-critical workflows — prompt quality directly determines reliability. This project demonstrates:

- How a naive prompt can be systematically fooled by keyword overlap
- How structured prompts with explicit rules improve decision quality
- How adversarial testing surfaces failure modes before deployment

These are core concerns in **AI assurance**, **model evaluation**, and the design of **trustworthy AI systems**.

---

## Connection to AI Security / AI Assurance

This project mirrors real-world challenges in:
- **Prompt injection awareness** — understanding how input phrasing can manipulate model outputs
- **Failure mode analysis** — systematically identifying and documenting model weaknesses
- **Output control** — enforcing structured, single-label responses for downstream system reliability

---

## How to Run

1. Clone this repo
2. Install dependencies:
   ```bash
   pip install google-genai pandas python-dotenv
   ```
3. Create a `.env` file with your Gemini API key:
   ```
   GOOGLE_API_KEY=your_key_here
   ```
4. Open and run `project.ipynb` top to bottom

---

## Lessons Learned

- **Short prompts are brittle.** Without explicit rules, models default to the most prominent keyword rather than reasoning about intent.
- **Adversarial testing is essential.** Failure cases that seem obvious in hindsight are easy to miss without systematic probing.
- **Prompt structure matters.** Adding category definitions, decision logic, and examples significantly narrows the model's ambiguity.
- **Root cause vs. surface keywords.** For mixed-signal queries, the correct answer depends on identifying *why* the problem is happening — not just *what* is mentioned.
