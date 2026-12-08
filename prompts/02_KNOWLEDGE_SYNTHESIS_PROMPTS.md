# 02. Knowledge Synthesis Prompts Used

This file records the synthesis rules and structuring prompts applied to convert raw research into the modular `WYLTH_SECOND_BRAIN/` knowledge base.

## 1. Master Synthesis & Epistemic Separation Directive

> **Purpose:** Ensure every knowledge file separates verified facts from industry research, reasonable inferences, and creative suggestions, with zero fabricated metrics.

**Directive Applied:**
- For every Wylth feature, document: (1) Feature name, (2) What it actually does, (3) Which MFD problem it addresses, (4) How the MFD benefits, (5) How the end investor/client benefits, (6) Source URL, and (7) Verification status (`Verified`, `Inferred`, or `Unclear`).
- Do not invent features, numerical ROI claims (hours saved, AUM % lift), or customer testimonials.
- Separate distributor operational problems, distributor business-growth problems, and end-investor experience problems.
- Do not generalize solo/small independent MFDs and large corporate distributors as identical.

## 2. Feature-to-Problem Mapping & Value Proposition Synthesis

> **Purpose:** Translate technical Wylth modules (`Research 360`, `Place Order 2.0`, `Wylth Studio`, `Robo Web & App`, `Wylth AI & Client Pulse`, `Wylth Pro`) into human and business outcomes for Indian MFDs.

**Directive Applied:**
- Map each verified feature across: `Problem Before Wylth` -> `Workflow With Wylth` -> `Practical Benefit to MFD` -> `Benefit to End Investor` -> `Honest Marketing Message`.
- Identify the top 3–5 most compelling problems Wylth solves and distill them into evidence-backed messaging pillars (`06_VALUE_PROPOSITION_AND_MESSAGING.md`).

## 3. Compliance & Claims Guardrail Synthesis

> **Purpose:** Create a single source of truth (`11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md`) so future Claude chats never hallucinate or violate SEBI/AMFI norms.

**Directive Applied:**
- Categorize all claims into: Safe/Verified, Requires Verification, Prohibited (invented ROI/testimonials/unverified features), and SEBI/AMFI Advertising Considerations.
