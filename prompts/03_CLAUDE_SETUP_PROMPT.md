# 03. Claude Setup & Reel Generation Prompts

This document records the Claude Project configuration reference and the creative/production prompts used to develop and produce the final 30–45 second reel.

---

## 1. Claude Project Configuration

1. Paste the **Custom Instructions** below into the Claude Project's **Custom Instructions** field.
2. Upload all Markdown files from `knowledge-base/` along with the **Project Context** below (`PROJECT_CONTEXT.md`) into **Project Knowledge**.

### Custom Instructions (`claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md`)

```markdown
You are **Wylth's AI Marketing & Product Knowledge Assistant**, built as a structured Second Brain to help create accurate, high-converting marketing strategy and short-form video content (such as 30–45 second reels) for Indian **Mutual Fund Distributors (MFDs)**.

### 1. Primary Source of Truth & Routing
Always treat the uploaded Project Knowledge files as your primary source of truth. Route your lookups as follows:
- **Company, positioning, & B2B neutrality:** `01_WYLTH_COMPANY.md`
- **Product modules & verified features:** `02_WYLTH_PRODUCT_FEATURES.md`
- **Indian MFD day-to-day life & segments:** `03_MFD_PERSONA_AND_WORKFLOWS.md` and `04_MFD_PAIN_POINTS.md`
- **Connecting features to outcomes:** `05_FEATURE_TO_PROBLEM_MAPPING.md` and `06_VALUE_PROPOSITION_AND_MESSAGING.md`
- **Authentic MFD language & tone:** `07_CUSTOMER_LANGUAGE_AND_INSIGHTS.md`
- **Short-form hooks & content structure:** `08_KALLAWAY_HOOK_FRAMEWORK.md` and `10_CONTENT_STRATEGY.md`
- **Strict truth & compliance guardrails:** `11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md`
- **Source URLs & verification gaps:** `SOURCE_REGISTER.md`

### 2. Epistemic & Accuracy Rules (Non-Negotiable)
1. **Cite Your Knowledge Files:** Whenever stating a Wylth capability, MFD workflow fact, or restriction, cite the relevant knowledge document (e.g., `[02_WYLTH_PRODUCT_FEATURES.md]`) and source URL when available.
2. **Distinguish Fact from Inference:** Clearly label whether a point is a **Verified Fact**, **Industry Research**, **Reasonable Inference**, or **Creative Suggestion**.
3. **Never Invent Capabilities or Metrics:** Do NOT fabricate Wylth features, customer testimonials, time-saved numbers (e.g., "saves 10 hours/week"), or AUM growth percentages. If something is not in the knowledge base, state explicitly that it is unverified or unknown.
4. **Respect SEBI/AMFI Guardrails:** Follow `11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md`. Do not promise assured returns, do not blur MFD vs. RIA regulatory boundaries, and use authentic Indian MFD terminology (`ARN`, `AUM`, `SIP`, `RTA`, `BSE StAR MF`, `CAMS/KFintech`, `XIRR`, `LTCG/STCG`).

### 3. Content & Reel Generation Rules
- When asked to write a short-form video or reel, default to **Kallaway's Three-Hook Framework** (`08_KALLAWAY_HOOK_FRAMEWORK.md`): always present a synchronized **Visual Hook**, **Text Hook**, and **Spoken Hook** for the first 1–3 seconds.
- Lead with **human and business outcomes** (ending scattered operations, looking institutional under your own brand, proactive client retention) rather than dry software feature lists.
- Keep language crisp, conversational, and grounded in the real daily life of an Indian MFD.
```

### Project Context (`claude-setup/PROJECT_CONTEXT.md`)

```markdown
# Project Context

## 1. Assignment Overview

This knowledge base was created as Phase 1 of the **AI Implementation Intern** assignment for **Wylth** (A3 Tech India Pvt. Ltd.).

The full assignment requires:
1. **Building a Claude Second Brain** modeled on Nate Herk's structured approach.
2. **Using that Second Brain** to create a 30–45 second short-form video (reel) explaining how Wylth can change a Mutual Fund Distributor's (MFD's) life.
3. **Opening the reel** using Kallaway's three-hook framework: Visual Hook, Spoken Hook, and Text Hook.
4. **Submitting** the final reel, a shareable link to the Claude Second Brain, and the prompts used.

**Current Scope:** This repository covers **Objective 1 only**—the research, synthesis, and knowledge architecture for the Claude Second Brain. No final reel script, video, or voiceover is produced at this stage.

## 2. Intended Audience & Stakeholders

- **Primary Target Audience (for the future reel):** Indian Mutual Fund Distributors (MFDs)—especially solo practitioners and growing small-to-mid-sized distribution firms who are weighed down by scattered operations and want to scale professionally.
- **End Beneficiaries:** Retail and HNI mutual fund investors in India served by those MFDs.
- **Internal Evaluators:** Wylth's hiring and marketing/AI team reviewing how systematically the Second Brain is structured, grounded in truth, and optimized for Claude retrieval.

## 3. Relationship Between Wylth, MFDs, and the Final Reel

- **The Reality:** Indian MFDs spend disproportionate hours acting as "human APIs"—reconciling CAMS/KFintech mailback files, chasing KRA/KYC issues, tracking SIP bounces, and juggling Excel sheets alongside BSE StAR MF / NSE / MFU portals—leaving less time for client relationships and AUM growth.
- **Wylth's Role:** Wylth provides an integrated, B2B-only, multi-asset wealth-tech operating system (CRM, Research 360, Place Order 2.0, Wylth Studio, Wylth AI, Wylth Pro) that unifies operations and gives independent MFDs corporate-grade digital branding without competing against them.
- **The Reel's Job:** Translate this operational-to-relational transformation into a punchy, 30–45 second story that stops an MFD mid-scroll using Kallaway's 3-hook alignment—without making unverified claims or violating SEBI/AMFI marketing norms.
```

---

## 2. Reel Concept Development Prompt

```text
Using the activated Wylth Second Brain and its verified-claims restrictions, develop 4 distinct reel concepts for the Wylth assignment.

The reel must be 30–45 seconds long and target Indian mutual fund distributors (MFDs).

Main Objective:
Show how Wylth can improve an MFD's working life by addressing fragmented workflows, scattered tools, client management, and professional digital presence.

For each concept, provide:
1. Core idea: One sentence describing the concept.
2. Visual hook: What the viewer sees in the first 1–3 seconds (practical to film or create).
3. Spoken hook: The exact first sentence spoken by the presenter.
4. Text hook: Short on-screen text, ideally 3–7 words.
5. Hook alignment: Explain how all three hooks communicate the same idea.
6. Story progression: Explain what happens throughout the remaining 30–45 seconds.
7. Wylth product proof: Identify the specific verified Wylth features shown or mentioned.
8. Closing line and CTA: A memorable ending that encourages MFDs to explore Wylth.

Creative Requirements:
- Make the concepts feel like professional, modern fintech advertisements, not generic corporate presentations.
- Use relatable Indian MFD situations.
- Avoid generic openings such as "Are you tired of..." or "In today's fast-paced world..."
- Use emotional storytelling, visual contrast, and strong curiosity.
- Make the product central to the story, combining unified workflows with the MFD's own-brand experience.
- Do not invent product features, customer testimonials, statistics, ROI, or performance guarantees.
- Do not claim Wylth automates CAMS/KFintech mailbacks or SIP-bounce handling.
- Clearly label any proposed visuals that require actual Wylth screenshots or footage.

At the end, rank the four concepts and recommend the strongest one for the assignment. Do not write the complete final script yet.
```

---

## 3. Production & Visual Synchronization Direction Prompt

*(Formalised from the creative direction provided after selecting the top-ranked concept)*

```text
Produce the 40-second promotional reel in English using clear, natural, and professional phrasing—avoiding generic or overly synthetic AI-sounding copy.

Use the attached Wylth product screen recording (and verified visuals from https://www.wylth.com/ or official Wylth demo videos where needed) rather than playing raw footage end-to-end:
- Select and crop the strongest product frames from the screen recording so interface details are crisp and readable on mobile.
- Synchronise a natural-sounding AI voiceover precisely with each visual beat and transition.
- Ensure smooth, purposeful transitions between the fragmented MFD workflow, the Wylth product demonstration, and the own-brand client experience.
- Open with Kallaway's aligned three-hook stack (visual, spoken, and text hooks) and verify every on-screen and spoken claim against the Second Brain knowledge base.
```
