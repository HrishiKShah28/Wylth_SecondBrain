# Wylth AI Marketing Second Brain

A research-backed AI knowledge system for understanding Wylth, the Indian mutual fund distribution ecosystem, and creating product-led marketing content.

---

## 1. Project Overview

This repository contains the research, structured knowledge base, Claude Project configuration, prompt history, and final creative deliverable developed as part of the **Wylth AI Implementation Intern** assignment.

The objective was to build a small AI-powered second brain in Claude, following the knowledge-management approach demonstrated in the supplied Nate Herk references, and use that knowledge system to create a **30–45-second promotional reel** explaining how Wylth can improve the working experience of Mutual Fund Distributors (MFDs).

Rather than generating marketing content directly from scattered information, the project follows a structured workflow:

**Research → Knowledge Organisation → AI Knowledge Activation → Creative Development → Video Production → Quality Validation**

The second brain acts as a reusable source of truth for Wylth's positioning, product capabilities, MFD workflows, customer pain points, messaging opportunities, and marketing restrictions.

---

## 2. About the Assignment

The assignment provided by Wylth required three primary deliverables:

1. **Build a second brain in Claude:** Organise relevant company, product, industry, and marketing knowledge into a structured system.
2. **Create a promotional reel:** Develop a 30–45-second reel demonstrating how Wylth can improve an MFD's professional and day-to-day working life.
3. **Apply Kallaway's three-hook framework:** Open the reel using a visual hook, spoken hook, and text hook that work together to capture attention.

The supplied references included:
- Kallaway's video on creating effective hooks.
- Nate Herk's channel and second-brain examples.

This repository documents the research, knowledge architecture, prompts, creative decisions, and resulting deliverable.

---

## 3. Claude Project and Repository Access

The second brain was researched, organised, uploaded, and activated inside a Claude Project named:

**Wylth AI Marketing Second Brain**

The Claude Project contains the knowledge documents and project-level instructions used during the work.

### Why is the direct Claude Project link not included?

The Claude plan available to me does not support sharing the project directly through a public project link. Therefore, I have provided this GitHub repository as the accessible, documented version of the second brain.

The repository includes the organised Markdown knowledge base, Claude configuration and instructions, research documentation, and prompt history. It is intended to make the work transparent, reviewable, and reusable without requiring access to my private Claude account or conversation history.

The repository is not presented as a live Claude Project. It is the documented and portable representation of the knowledge system built and used within Claude.

---

## 4. Repository Structure

```text
wylth-ai-marketing-second-brain/
│
├── README.md
│
├── knowledge-base/
│   ├── SOURCE_REGISTER.md
│   ├── 01_WYLTH_COMPANY.md
│   ├── 02_WYLTH_PRODUCT_FEATURES.md
│   ├── 03_MFD_PERSONA_AND_WORKFLOWS.md
│   ├── 04_MFD_PAIN_POINTS.md
│   ├── 05_FEATURE_TO_PROBLEM_MAPPING.md
│   ├── 06_VALUE_PROPOSITION_AND_MESSAGING.md
│   ├── 07_CUSTOMER_LANGUAGE_AND_INSIGHTS.md
│   ├── 08_KALLAWAY_HOOK_FRAMEWORK.md
│   ├── 09_NATE_HERK_SECOND_BRAIN_METHOD.md
│   ├── 10_CONTENT_STRATEGY.md
│   └── 11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md
│
├── claude-setup/
│   ├── CLAUDE_PROJECT_INSTRUCTIONS.md
│   └── PROJECT_CONTEXT.md
│
├── prompts/
│   ├── PROMPTS_HISTORY.md
│   ├── 01_RESEARCH_PROMPTS.md
│   ├── 02_KNOWLEDGE_SYNTHESIS_PROMPTS.md
│   └── 03_CLAUDE_SETUP_PROMPT.md
│
├── deliverables/
│   └── Wylth_MFD_Reel_Final.mp4
│
└── BUILD_REPORT.md
```

---

## 5. Knowledge Base — What It Contains

The knowledge base is divided into modular Markdown documents inside `knowledge-base/` so that information can be retrieved, updated, and reused independently.

| Document | Purpose |
| :--- | :--- |
| [SOURCE_REGISTER.md](knowledge-base/SOURCE_REGISTER.md) | Research sources, URLs, reliability ratings, and verification gaps |
| [01_WYLTH_COMPANY.md](knowledge-base/01_WYLTH_COMPANY.md) | Company background, positioning, and target ecosystem |
| [02_WYLTH_PRODUCT_FEATURES.md](knowledge-base/02_WYLTH_PRODUCT_FEATURES.md) | Research on Wylth's product modules and capabilities |
| [03_MFD_PERSONA_AND_WORKFLOWS.md](knowledge-base/03_MFD_PERSONA_AND_WORKFLOWS.md) | MFD roles, responsibilities, and working patterns |
| [04_MFD_PAIN_POINTS.md](knowledge-base/04_MFD_PAIN_POINTS.md) | Operational and business challenges faced by MFDs |
| [05_FEATURE_TO_PROBLEM_MAPPING.md](knowledge-base/05_FEATURE_TO_PROBLEM_MAPPING.md) | Mapping of MFD problems to relevant Wylth capabilities |
| [06_VALUE_PROPOSITION_AND_MESSAGING.md](knowledge-base/06_VALUE_PROPOSITION_AND_MESSAGING.md) | Value propositions and communication opportunities |
| [07_CUSTOMER_LANGUAGE_AND_INSIGHTS.md](knowledge-base/07_CUSTOMER_LANGUAGE_AND_INSIGHTS.md) | Relevant customer language and industry insights |
| [08_KALLAWAY_HOOK_FRAMEWORK.md](knowledge-base/08_KALLAWAY_HOOK_FRAMEWORK.md) | Three-hook framework for short-form content |
| [09_NATE_HERK_SECOND_BRAIN_METHOD.md](knowledge-base/09_NATE_HERK_SECOND_BRAIN_METHOD.md) | Second-brain methodology and workflow references |
| [10_CONTENT_STRATEGY.md](knowledge-base/10_CONTENT_STRATEGY.md) | Content directions and marketing recommendations |
| [11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md](knowledge-base/11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md) | Verified claims, limitations, and statements requiring further evidence |

The purpose of this structure is to prevent the AI from treating every piece of information as equally reliable. For example, an officially documented product capability is distinguished from an industry observation or a creative marketing suggestion.

---

## 6. Research and Knowledge-Validation Methodology

Research focused on two connected areas.

### A. Wylth and its product ecosystem
The research examined Wylth's official website, product information, available demonstrations, app listings, and relevant industry resources.

The knowledge base covers product areas including:
- Research 360
- Place Order 2.0
- Wylth Studio
- Wylth Robo (Robo Web & App)
- Wylth AI
- Client Pulse
- Multi-asset portfolio visibility
- Relevant exchange integrations and distributor-facing capabilities

### B. Indian Mutual Fund Distribution Ecosystem
The research also examined the working environment of an Indian MFD, including:
- Mutual fund research and comparison
- Client portfolio monitoring
- Order-management workflows
- Client communication and servicing
- Digital presence and professional branding
- The fragmented tools and platforms involved in managing a distribution practice

### Research Accuracy Principles
The following principles were used throughout:
- Official Wylth sources were prioritised for product claims.
- Industry observations were not presented as Wylth product features.
- Assumptions and creative recommendations were separated from verified facts.
- Unsupported statistics, testimonials, ROI claims, and performance guarantees were excluded.
- Unverified functionality was explicitly documented rather than assumed.

The [SOURCE_REGISTER.md](knowledge-base/SOURCE_REGISTER.md) and [11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md](knowledge-base/11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md) documents provide additional research traceability and claim-validation context.

---

## 7. Claude Project Configuration

The `claude-setup/` directory contains the instructions and context used to configure the Claude Project.

- **[CLAUDE_PROJECT_INSTRUCTIONS.md](claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md):** Defines how Claude should operate as the Wylth AI Marketing Second Brain—establishing the purpose of the knowledge system, how uploaded knowledge should be used, source and evidence requirements, product-claim restrictions, the distinction between verified information and assumptions, and guidelines for generating marketing content.
- **[PROJECT_CONTEXT.md](claude-setup/PROJECT_CONTEXT.md):** Provides the project-level context needed to understand the assignment, the target audience, the research objectives, and the intended use of the knowledge base.

Together, these documents help make the system reproducible rather than dependent on an isolated conversation.

---

## 8. Prompt History and Workflow

The `prompts/` directory documents the prompts used throughout the project.

The workflow is organised chronologically:

| Stage | Prompt Activity | Objective |
| :--- | :--- | :--- |
| 01 | Research and knowledge-base creation | Gather and organise Wylth and MFD ecosystem knowledge |
| 02 | Knowledge activation | Test Claude's understanding and identify information gaps |
| 03 | Reel concept generation | Develop and rank four creative directions |
| 04 | Footage analysis | Inspect supplied product footage and identify useful shots |
| 05 | Reel production | Develop the script, voiceover, visuals, and transitions |
| 06 | Reel quality review | Evaluate storytelling, product accuracy, audio, and presentation |
| 07 | Final refinement | Correct claims and improve script, delivery, and editing |
| 08 | Submission validation | Check the final assignment deliverables |

[PROMPTS_HISTORY.md](prompts/PROMPTS_HISTORY.md) contains the consolidated chronological workflow. The other files in `prompts/` record the specific search queries, synthesis directives, and setup prompts used during Phase 1.

---

## 9. Final Creative Deliverable

**Wylth — How It Can Change an MFD's Working Life**

The final video is located at: [deliverables/Wylth_MFD_Reel_Final.mp4](deliverables/Wylth_MFD_Reel_Final.mp4)

The reel is designed as a 30–45-second vertical promotional advertisement for Indian Mutual Fund Distributors.

### Creative Direction
The central narrative focuses on the contrast between a fragmented MFD workflow and a more organised, digitally enabled working experience. The story moves through:
- **The problem:** Multiple tools, screens, research workflows, and client-related activities.
- **The solution:** Wylth's research, order-management, and portfolio-related capabilities.
- **The differentiator:** A professional client-facing digital experience under the distributor's brand.
- **The closing message:** Wylth as technology designed to support the MFD's business and client relationships.

### Hook Framework
The opening uses Kallaway's three-hook approach:
- **Visual hook:** Rapid, attention-grabbing visuals representing a fragmented MFD workflow.
- **Spoken hook:** A question designed to make MFDs reflect on how much time they spend managing tools instead of client relationships.
- **Text hook:** `"10 TABS. ONE MFD."`

All three hooks communicate the same central problem.

### Production Approach
The video uses selected product footage, purposeful cuts, motion, transitions, typography, music, and voiceover to create a cohesive advertisement. The objective was to demonstrate relevant product capabilities through actual interface footage rather than relying entirely on generic promotional visuals. The final script and product messaging are subject to the restrictions documented in the knowledge base.

---

## 10. How to Reuse This Second Brain

The repository can be used as a starting point for future Wylth-related research and marketing workflows.

To reproduce the setup:
1. Create a new **Claude Project**.
2. Upload the Markdown files from `knowledge-base/`.
3. Add `claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md` as the **Project Instructions**.
4. Provide `claude-setup/PROJECT_CONTEXT.md` as supporting context.
5. Start with a knowledge-activation prompt (`prompts/03_CLAUDE_SETUP_PROMPT.md`) to test understanding.
6. Use the validated knowledge to develop content concepts.
7. Verify all product claims against `knowledge-base/SOURCE_REGISTER.md` and `knowledge-base/11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md` before publishing.

The same knowledge base can support future content such as product explainers, short-form videos, MFD-focused campaigns, feature announcements, educational content, and marketing research. Any new product information should be verified and incorporated into the relevant knowledge document before being used in generated content.

---

## 11. Key Project Principles

The project was built around five principles:
1. **Knowledge before content:** Understand the product and audience before generating marketing material.
2. **Evidence before claims:** Do not turn assumptions into product promises.
3. **Structured context:** Organise knowledge into reusable, focused documents.
4. **Human-directed AI:** Use AI for research, synthesis, ideation, and production assistance while retaining editorial judgement.
5. **End-to-end execution:** Connect research and knowledge management to an actual creative deliverable.

---

## 12. Assignment References

- Wylth official website: https://www.wylth.com/
- Kallaway — Hook Framework: https://www.youtube.com/watch?v=onQoYdxWXdA
- Nate Herk — Second Brain Example 1: https://www.youtube.com/watch?v=yysILVsfLFM
- Nate Herk — Second Brain Example 2: https://www.youtube.com/watch?v=9KOtMsZ9I28
- Nate Herk's YouTube Channel: https://www.youtube.com/@nateherk

---

## Closing Note

This project demonstrates an end-to-end application of AI-assisted research, structured knowledge management, context engineering, creative ideation, and multimedia content production.

The second brain was built to serve as a reusable knowledge system, while the promotional reel demonstrates how that knowledge can be translated into a concrete marketing deliverable. The goal was not simply to generate a reel using AI, but to build a structured system that understands the product, understands its audience, respects factual boundaries, and uses that understanding to create better marketing content.
