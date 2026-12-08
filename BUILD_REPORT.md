# Build Report: Wylth AI Marketing Second Brain

## 1. Audit Summary

All knowledge files in `knowledge-base/`, `claude-setup/`, `prompts/`, and the final deliverable in `deliverables/` have been organised, populated with source-backed research, and audited against the assignment requirements:
- **Completeness:** Every required document is populated with specific, non-generic content.
- **Source-Backed Claims:** All Wylth product claims are traced to `wylth.com`, official app listings, or explicitly flagged secondary/third-party sources.
- **MFD Persona Grounding:** Workflows and pain points are grounded in Indian mutual fund industry mechanics (CAMS/KFintech RTA mailbacks, BSE StAR MF / NSE / MFU, KRA/KYC statuses, SIP bounces, SEBI/AMFI rules).
- **Logical Consistency:** Feature-to-problem mappings align directly with verified capabilities; no contradictions across files.
- **Claude Readiness:** `CLAUDE_PROJECT_INSTRUCTIONS.md` is ready to paste, and all knowledge files are formatted in clean Markdown for Claude Project Knowledge upload.
- **Scope Discipline & Final Deliverable:** The knowledge base was kept strictly grounded during Objective 1, and the final exported reel is included at `deliverables/Wylth_MFD_Reel_Final.mp4`.

## 2. Files Created

- `README.md`
- `knowledge-base/SOURCE_REGISTER.md`
- `knowledge-base/01_WYLTH_COMPANY.md`
- `knowledge-base/02_WYLTH_PRODUCT_FEATURES.md`
- `knowledge-base/03_MFD_PERSONA_AND_WORKFLOWS.md`
- `knowledge-base/04_MFD_PAIN_POINTS.md`
- `knowledge-base/05_FEATURE_TO_PROBLEM_MAPPING.md`
- `knowledge-base/06_VALUE_PROPOSITION_AND_MESSAGING.md`
- `knowledge-base/07_CUSTOMER_LANGUAGE_AND_INSIGHTS.md`
- `knowledge-base/08_KALLAWAY_HOOK_FRAMEWORK.md`
- `knowledge-base/09_NATE_HERK_SECOND_BRAIN_METHOD.md`
- `knowledge-base/10_CONTENT_STRATEGY.md`
- `knowledge-base/11_VERIFIED_CLAIMS_AND_RESTRICTIONS.md`
- `claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md`
- `claude-setup/PROJECT_CONTEXT.md`
- `prompts/PROMPTS_HISTORY.md`
- `prompts/01_RESEARCH_PROMPTS.md`
- `prompts/02_KNOWLEDGE_SYNTHESIS_PROMPTS.md`
- `prompts/03_CLAUDE_SETUP_PROMPT.md`
- `deliverables/Wylth_MFD_Reel_Final.mp4`
- `BUILD_REPORT.md` (this report)

## 3. Sources Researched

- **Primary Wylth Sources:** `https://www.wylth.com/`, Wylth module pages (`Research 360`, `Place Order 2.0`, `Wylth Studio`, `Robo`, `Wylth AI`), and *Wylth Pro* App Store / Google Play listings (A3 Tech).
- **Corporate / Press:** Financial IT, Tracxn (Amit Shah, A3 Tech India Pvt. Ltd. / A3 Tech Pte. Ltd.).
- **Third-Party SaaS Directories:** Capterra.in, SoftwareSuggest, SoftwareAdvice, SaaSearch.
- **Indian Regulatory & Industry Sources:** AMFI (`amfiindia.com`), KFintech, Creso, Optimum Fintech, NJ Wealth, Wealthy.in, RedVision, RabbitInvest.
- **Reference Video Summaries:** Indexed breakdowns of Kallaway (`onQoYdxWXdA`) and Nate Herk (`@nateherk`, `yysILVsfLFM`, `9KOtMsZ9I28`).

## 4. Important Findings & Verified Wylth Capabilities

- **B2B Neutrality:** Wylth is strictly a B2B technology provider (A3 Tech, led by Amit Shah) and does **not** distribute mutual funds directly or compete with its partner MFDs.
- **Verified Product Suite:**
  - *Research 360* (MF Screener for 12,000+ schemes, Market Signals, MF Compare, Baskets).
  - *Place Order 2.0* (cart-based multi-client execution with upfront XIRR, LTCG, STCG previews).
  - *Exchange Integrations* (BSE Star MF, NSE, MFU).
  - *Wylth Studio & Robo Web/App* (white-label websites, portals, risk profiling, goal-planning apps).
  - *Wylth AI & Client Pulse* (custom-branded AI video assistant, AI CRM, automated WhatsApp/email campaigns, churn/risk scoring).
  - *Wylth Pro* (iOS/Android mobile app for MFDs and RMs).
  - *Multi-Asset Tracking* (mutual funds + FDs, corporate bonds, PMS, pre-IPO, global markets, insurance, loans against securities).

## 5. Main MFD Pain Points

1. **The "Human API" Trap:** Juggling Excel, daily CAMS/KFintech RTA mailback files, BSE StAR MF / NSE / MFU portals, KRA/KYC mismatches, and SIP bounce chasing.
2. **Capacity Ceiling:** Solo/small MFDs hit a service-quality wall (often ~100–150 clients) when operations are manual.
3. **Brand & Digital Credibility Gap:** Competing against slick B2C investing apps while wanting to keep 100% ownership of client relationships.
4. **Reactive Retention & Compliance Burden:** Missing early churn signals and managing strict SEBI/AMFI documentation and advertising rules.

## 6. Strongest Potential Marketing Angles

1. **"Stop Being a Human API" (Day-in-the-Life Contrast):** Trading 10 tabs, CAMS/KFintech files, and Excel chaos for one unified operating system.
2. **"Big-Tech App, Your Own Brand" (Zero Competition):** Giving clients a modern white-label app (*Wylth Studio / Robo*) while keeping 100% of your brand and client book.
3. **"Proactive Retention Over Firefighting":** Using *Client Pulse* and *Wylth AI* to spot churn early and handle routine queries automatically.

## 7. Information That Remains Unverified & Research Limitations

- **YouTube Videos Not Directly Watched:** Direct playback/transcripts of Kallaway (`onQoYdxWXdA`) and Nate Herk (`yysILVsfLFM`, `9KOtMsZ9I28`) were not accessible; framework details rely on secondary summaries.
- **Exact Current Pricing:** Wylth uses custom demo-based quotes; third-party directories only show historical baseline estimates.
- **No Quantitative ROI Metrics:** Exact hours saved, AUM % growth, or churn reduction percentages are not publicly verified and are strictly excluded from claims.
- **Technical Deep-Dives:** Exact CAMS/KFintech mailback ingestion cadence and Wylth AI's underlying LLM/language support are unverified.

## 8. Exact Next Steps for Setting Up the Claude Project

1. Open **Claude.ai** and create a new **Project** (e.g., `Wylth AI Marketing Second Brain`).
2. Open **Project Instructions** (Custom Instructions) and paste the text from `claude-setup/CLAUDE_PROJECT_INSTRUCTIONS.md`.
3. Upload all knowledge files from `knowledge-base/` (`SOURCE_REGISTER.md` and `01_` through `11_`) and `claude-setup/PROJECT_CONTEXT.md` into **Project Knowledge**.
4. Run the **First Activation Prompt** from `prompts/03_CLAUDE_SETUP_PROMPT.md` to confirm retrieval.
