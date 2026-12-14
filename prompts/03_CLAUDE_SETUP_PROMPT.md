# 03. Claude Setup & Reel Generation Prompts

This document records the Claude Project configuration reference and the creative/production prompts used to develop and produce the final 30–45 second reel.

---

## 1. Claude Project Configuration

1. Paste the contents of [CLAUDE_PROJECT_INSTRUCTIONS.md](../claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md) into the Claude Project's **Custom Instructions** field.
2. Upload all Markdown files from `knowledge-base/` and [PROJECT_CONTEXT.md](../claude-setup/PROJECT_CONTEXT.md) into **Project Knowledge**.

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
