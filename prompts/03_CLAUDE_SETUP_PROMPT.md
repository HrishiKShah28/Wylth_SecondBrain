# 03. Claude Setup Prompt & Activation Workflow

This file records the exact setup prompt and activation workflow for configuring the **Claude Project** once you upload the knowledge base.

## 1. Custom Instructions Setup
Paste the contents of [CLAUDE_PROJECT_INSTRUCTIONS.md](../claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md) directly into the Claude Project's **Custom Instructions** box.

## 2. First Activation Prompt (To Use After Uploading Files)

Paste this prompt as your first message inside the new Claude Project to verify that Claude has indexed all files and understands the routing rules:

```text
Review all uploaded files in Project Knowledge. Confirm that you can access:
1. Wylth's verified product features (02_WYLTH_PRODUCT_FEATURES.md)
2. Indian MFD workflows and pain points (03_MFD_PERSONA_AND_WORKFLOWS.md, 04_MFD_PAIN_POINTS.md)
3. Kallaway's 3-hook framework (08_KALLAWAY_HOOK_FRAMEWORK.md)
4. Our strict verification and SEBI/AMFI restrictions (11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md)

Summarize in 5 bullet points the strongest evidence-backed angle for a 30–45 second reel on how Wylth changes an MFD's life, citing the exact source files. Do not write the final script yet—wait for my go-ahead.
```

## 3. Next-Phase Reel Generation Prompt (For Objective 2 — When Ready)

When you are ready to move to Objective 2 (creating the 30–45 second reel), use this prompt inside the Claude Project:

```text
Using 06_VALUE_PROPOSITION_AND_MESSAGING.md, 07_CUSTOMER_LANGUAGE_AND_INSIGHTS.md, 08_KALLAWAY_HOOK_FRAMEWORK.md, and 11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md, generate 3 distinct 30–45 second reel concepts for how Wylth changes an Indian MFD's life.

For each concept:
- Open with Kallaway's 3 synchronized hooks: Visual Hook, Text Hook, and Spoken Hook (0–3s).
- Include the body (3–35s) and CTA (35–45s) with beat-by-beat visual directions.
- Cite only verified Wylth capabilities and avoid any prohibited ROI numbers or SEBI/AMFI violations.
```
