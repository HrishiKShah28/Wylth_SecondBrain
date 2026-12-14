# Wylth AI Marketing Second Brain — Prompt History & Workflow

This document is the complete chronological record of all prompts used across the project—combining the full prompts from [01_RESEARCH_PROMPTS.md](01_RESEARCH_PROMPTS.md), [02_KNOWLEDGE_SYNTHESIS_PROMPTS.md](02_KNOWLEDGE_SYNTHESIS_PROMPTS.md), and [03_CLAUDE_SETUP_PROMPT.md](03_CLAUDE_SETUP_PROMPT.md) into one unified walkthrough.

---

## Stage 1 — Research & Second-Brain Knowledge Base Creation

**Objective:** Research Wylth (`https://www.wylth.com/`), Indian Mutual Fund Distributor (MFD) workflows, Kallaway's three-hook framework, and Nate Herk's second-brain methodology, then organise the findings into a modular, source-backed Markdown knowledge base.

### Prompt 01 — Primary Research & Architecture Prompt

```markdown
# PROJECT: WYLTH AI MARKETING SECOND BRAIN

## Objective

We have to:
1. Build a small second brain in Claude, following the approach demonstrated by Nate Herk.
2. Use that second brain to create a 30–45 second reel explaining how Wylth can change a Mutual Fund Distributor's (MFD's) life.
3. Open the reel using Kallaway's three-hook framework: visual hook, spoken hook and text hook.
4. Submit the reel, a shareable link to the Claude second brain, and the prompts used.

Current scope: Build the research and knowledge foundation for the Claude second brain only. Do not create the reel yet.

## Role

Act as a senior AI researcher, knowledge-management architect, financial-services product researcher, and marketing strategist. Create a well-researched, structured, source-backed knowledge base about Wylth, its products, Indian mutual fund distributors, their workflows, challenges, motivations, and the value Wylth provides.

## Phased Research Requirements

- **Phase 1 — Reference Material:** Inspect Kallaway's video on hooks (`onQoYdxWXdA`) and Nate Herk's second-brain methodology (`@nateherk`, `yysILVsfLFM`, `9KOtMsZ9I28`). Record what could and could not be verified directly.
- **Phase 2 — Wylth Product Research:** Research `https://www.wylth.com/` using primary sources. For every feature, document: feature name, what it does, MFD problem addressed, MFD benefit, investor benefit, source URL, and verification status (`verified`, `inferred`, or `unclear`). Do not invent features, ROI metrics, or testimonials.
- **Phase 3 — Indian MFD Research:** Document day-to-day workflows (onboarding, portfolio tracking, transactions, servicing, compliance), differentiating operational problems, business-growth problems, and investor problems, as well as small/independent MFDs vs. large distributors.
- **Phase 4 — Feature-to-Problem Mapping:** Connect each verified Wylth feature to genuine MFD problems and derive honest, outcome-led marketing messages.
- **Phase 5 — Knowledge Base Structure:** Build modular Markdown files (`01_` through `11_`, `SOURCE_REGISTER.md`, `PROJECT_CONTEXT.md`, `CLAUDE_PROJECT_INSTRUCTIONS.md`, and `PROMPTS/`).
- **Phase 6 & 7 — Quality & Audit:** Separate verified facts, industry research, reasonable inferences, and creative suggestions; audit all files and produce `BUILD_REPORT.md`.
```

### Web Research Queries Executed

1. **Reference Frameworks:**
   - `"onQoYdxWXdA" OR "Kallaway" "visual hook" "spoken hook" "text hook" youtube`
   - `"yysILVsfLFM" OR "9KOtMsZ9I28" "Nate Herk" Claude second brain`
   - `"Nate Herk" "second brain" Claude Project workflow youtube`
2. **Wylth Official & Ecosystem Sources:**
   - `site:wylth.com`
   - `site:wylth.com features OR portfolio OR onboarding OR transactions OR white-label OR AI`
   - `site:wylth.com "Research 360" OR "Place Order" OR "Wylth Studio" OR "Robo" OR "AI"`
   - `site:wylth.com "BSE Star MF" OR "NSE" OR "MFU" OR "KYC" OR "CAS" OR "RTA"`
   - `"Wylth" mutual fund distributor platform features "A3 Tech"`
   - `"wylth.com" about OR company OR founded OR Mumbai OR Singapore OR "A3 Tech"`
3. **Indian MFD Workflows & Regulatory Guidelines:**
   - `Indian "mutual fund distributor" MFD day to day workflow challenges pain points AMFI SEBI`
   - `Indian "mutual fund distributor" MFD scattered tools Excel CAMS KFintech BSE Star MF operational problems`
   - `small independent MFD IFA vs large mutual fund distributor India challenges AUM scale`
   - `SEBI AMFI advertising guidelines mutual fund distributor marketing rules`

---

## Stage 2 — Claude Knowledge Activation & Validation

**Objective:** Upload the research documents into the Claude Project (`claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md` + `knowledge-base/`) and validate that Claude retrieves, cites, and respects all claim restrictions before generating any creative work.

### Prompt 02 — Knowledge Activation & Validation Prompt

```text
Your role is to operate as the Wylth AI Marketing Second Brain.

I have uploaded the research and knowledge documents into this project's knowledge base.
Before we create any marketing content, perform a knowledge activation and validation exercise.

Complete the following:
1. Explain what Wylth does and its positioning in the Indian mutual fund distribution ecosystem.
2. Describe the ideal Mutual Fund Distributor (MFD) customer persona.
3. Identify the five most important day-to-day problems faced by MFDs.
4. Map each problem to the relevant verified Wylth product capability.
5. Identify the three strongest emotional and business outcomes Wylth can communicate.
6. List all product claims that are verified and all claims that must not be made without further evidence.
7. Explain Kallaway's three-hook framework using the knowledge available.
8. Explain the second-brain workflow documented in the reference material.
9. Identify any contradictions, missing information or unsupported claims in the uploaded knowledge.

IMPORTANT:
- Use the uploaded project knowledge as your primary source.
- Reference the relevant document for each important finding.
- Never invent product features, customer testimonials, statistics or business outcomes.
- Clearly distinguish verified facts from assumptions and creative recommendations.

Do not generate the final reel script yet.
At the end, give me a knowledge-readiness assessment and identify what additional information would improve the final reel.
```

---

## Stage 3 — Reel Concept Development & Ranking

**Objective:** Generate and rank four distinct 30–45 second reel concepts grounded in the validated Second Brain.

### Prompt 03 — Develop Four Distinct Reel Concepts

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

**Outcome:** Concept 1 (*"Ten Tabs Behind One Clean App"*) was ranked #1 because it combines operational fragmentation with the own-brand client experience.

---

## Stage 4 — Language, Footage & Production Direction

**Objective:** Finalise language/tone decisions and direct the production of the ~40-second vertical reel using real Wylth screen-recording footage.

### Prompt 04 — Production & Visual Synchronization Direction Prompt

*(Formalised from the creative direction provided after selecting the top-ranked concept)*

```text
Produce the 40-second promotional reel in English using clear, natural, and professional phrasing—avoiding generic or overly synthetic AI-sounding copy.

Use the attached Wylth product screen recording (and verified visuals from https://www.wylth.com/ or official Wylth demo videos where needed) rather than playing raw footage end-to-end:
- Select and crop the strongest product frames from the screen recording so interface details are crisp and readable on mobile.
- Synchronise a natural-sounding AI voiceover precisely with each visual beat and transition.
- Ensure smooth, purposeful transitions between the fragmented MFD workflow, the Wylth product demonstration, and the own-brand client experience.
- Open with Kallaway's aligned three-hook stack (visual, spoken, and text hooks) and verify every on-screen and spoken claim against the Second Brain knowledge base.
```

---

## Workflow Summary

| Stage | Activity | Output |
| :--- | :--- | :--- |
| 01 | Research & knowledge organisation | Modular Markdown knowledge base (`knowledge-base/`) |
| 02 | Claude knowledge activation | Validated understanding & gap assessment |
| 03 | Creative concept development | 4 ranked reel concepts; selection of *"Ten Tabs Behind One Clean App"* |
| 04 | Footage selection & reel production | Synchronised ~40s vertical reel (`deliverables/Wylth_MFD_Reel_Final.mp4`) |
