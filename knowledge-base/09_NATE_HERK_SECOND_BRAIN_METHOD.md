# 09. Nate Herk's Second Brain & AI OS Method

> **Verification Note:** Verified directly from the full transcript of Nate Herk's video (`https://www.youtube.com/watch?v=yysILVsfLFM`). Channel overview (`@nateherk`) and the second example video (`9KOtMsZ9I28`) remain summarized from indexed secondary sources.

## 1. Core Philosophy: From Chatbot to AI Operating System

Nate Herk's approach turns an AI workspace from a stateless chatbot into a persistent **Second Brain & AI Operating System (AI OS)** built on **local/portable Markdown files and folders**. Because the knowledge lives in structured files you own—rather than trapped inside chat history—you avoid vendor lock-in and every prompt starts with deep, reliable context.

## 2. The Four Cs Framework (Verified from Transcript)

Nate Herk divides the system into two halves across **Four Cs**:

### Part A — The Second Brain (`Context` + `Connections`)
1. **Context (Evergreen Knowledge):** Information about your business, background, target avatar, pain points, goals, voice, and rules that doesn't change day-to-day—stored in structured Markdown files (`about-business`, `priorities`, `voice`, etc.).
2. **Connections (Live, Changing Tools):** Daily operational tools where data constantly updates (e.g., Slack, email, calendar, CRM, Stripe) connected via APIs, MCP servers, or browser tools so the AI can pull live data just in time.

### Part B — The AI OS (`Capabilities` + `Cadence`)
3. **Capabilities (Skills & Workflows):** Reusable skills and prompts—such as `/onboard`, `/audit` (scoring the 4 Cs), `/level-up` (suggesting improvements), `grill-me` (interviewing you to extract tacit knowledge into files), `LLM wiki` (linking relationships across vaults), and `3D brain` visualization.
4. **Cadence (Automated Routines):** Scheduled/autonomous agents and recurring workflows. Crucially, Nate emphasizes that **Capabilities and Cadence are generic and low-value without Context and Connections first**.

## 3. `CLAUDE.md` / `AGENTS.md`: The Routing Map

A centerpiece of Nate Herk's method is the master instruction file (`CLAUDE.md` for Claude or `AGENTS.md` for Codex), which the AI reads **before** every user message:
- **Core Operating Rules:** Tone, formatting, accuracy, and style rules.
- **Routing Logic:** Explicit instructions telling the AI where every type of knowledge lives (*"If you need business structure, look here; if you need voice/style, look here; if you need product knowledge, look here"*).

## 4. Nate Herk's Three Tests of a Working Second Brain

1. **Better, Faster Sourced Answers:** The AI answers faster and more accurately with exact sources than a human searching manually.
2. **Context-Switching Reduction:** You work from one unified interface instead of opening 10 scattered tabs.
3. **Knowledge Leaves Your Head:** You stop trying to memorize every detail because you trust retrieval from the organized files.

## 5. How This Repository Implements Nate Herk's Method

| Nate Herk Layer | Implementation in This Repository |
| :--- | :--- |
| **Evergreen Context** | `knowledge-base/` (`01_` through `11_`, `SOURCE_REGISTER.md`) + `claude-setup/PROJECT_CONTEXT.md` |
| **Routing Map (`CLAUDE.md`)** | `claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md` (with explicit file-routing table & epistemic rules) |
| **Capabilities (Reusable Workflows)** | `prompts/` (`PROMPTS_HISTORY.md`, `01_`–`03_` prompt playbooks) |
| **Connections & Cadence (Future Scope)** | Because this assignment uses public Wylth research inside a Claude Project (without internal Wylth Slack/CRM access), live internal **Connections** and automated **Cadence** are out of scope here and represent the next step in a production implementation. |
