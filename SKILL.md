---
name: business-risk-intelligence
description: >
  Analyses business content (plans, pitch decks, documents, or verbal
  descriptions) to understand the business type, industry, competition,
  and digital assets. Generates a tailored cybersecurity checklist, risk
  management report, and visual risk matrix based on what was found.
  Saves all outputs to Notion, Google Drive, and Canva.

  Use this skill whenever a user shares any business document, plan,
  pitch deck, or description and wants to identify risks, protect their
  assets, or understand their security posture. Trigger on phrases like
  "analyse my business", "what are my risks", "risk matrix for my
  startup", "security audit", "risk management plan", "check my business
  security", "what should I protect", or whenever any business document
  is uploaded. Also trigger if the user describes their business and asks
  anything about risk, security, competition, or assets — even if they
  don't use those exact words.
---

# Business Risk Intelligence

Reads and understands business content, then produces a full risk
intelligence report including a cybersecurity checklist, risk management
report, and risk matrix — saved across Notion, Google Drive, and Canva.

---

## MCP Connections

- **Notion** — `https://mcp.notion.com/mcp`
  Saves the full structured analysis as a Notion page with a risk database
- **Google Drive** — `https://drivemcp.googleapis.com/mcp/v1`
  Saves the written risk management report as a Google Doc
- **Canva** — `https://mcp.canva.com/mcp`
  Creates a visual risk matrix and security checklist one-pager

Always call `tool_search` before using any MCP to discover the available
tool names and parameters.

---

## Steps

### Step 1 — Gather the business content
- If a document or file has been uploaded, read it fully
- If the user has described their business in conversation, extract all
  relevant details from what they said
- If there is not enough information, ask ONE simple question:
  "Can you tell me what your business does and who your customers are?"
- Do not ask multiple questions — gather what you can and proceed

### Step 2 — Analyse the business
Extract and note the following from the content:

- **Business type** — e.g. e-commerce, SaaS, freelance, agency, retail
- **Industry** — e.g. healthcare, finance, education, tech
- **Business model** — how they make money (subscriptions, one-off sales, services)
- **Digital assets** — website, app, customer database, payment systems, social media
- **Data handled** — customer personal data, payment info, sensitive records
- **Team size** — solo, small team, or larger organisation
- **Competition** — any competitors mentioned or implied by the industry
- **Key risks implied** — based on industry and assets, what threats are most likely

### Step 3 — Generate the cybersecurity checklist
Produce a checklist tailored to the business. Split into three sections:

**Passwords & Accounts**
- Cover: strong passwords, two-factor authentication, shared account risks,
  password managers, employee offboarding

**Website & App Security**
- Cover: SSL certificates, software updates, backups, login attempt limits,
  vulnerability scanning, third party plugins or integrations

**Data & Customer Information**
- Cover: what data is collected, where it is stored, who has access,
  GDPR or relevant compliance, breach response plan

Mark each item as either:
- ✅ Essential — must do
- ⭐ Recommended — good to have

Keep language plain and jargon-free.

### Step 4 — Generate the risk management report
Write a structured report with these sections:

1. **Business Overview** — one paragraph summary of the business from the analysis
2. **Industry Risk Context** — what risks are common in this industry
3. **Identified Assets** — list of digital and data assets found
4. **Top Risks** — the 5 most significant risks for this specific business
5. **Risk Descriptions** — for each risk: what it is, why it matters, who it affects
6. **Recommendations** — plain English actions to reduce each risk
7. **Priority Order** — which risks to tackle first and why

### Step 5 — Generate the risk matrix
Create a risk matrix scoring each identified risk on two dimensions:

- **Likelihood** — how likely is this risk to happen (Low / Medium / High)
- **Impact** — how bad would it be if it happened (Low / Medium / High)

Present as a 3x3 grid:

```
         LOW IMPACT   MEDIUM IMPACT   HIGH IMPACT
HIGH       Monitor      Act Soon        Act Now
MEDIUM     Monitor      Monitor         Act Soon
LOW        Ignore       Monitor         Monitor
```

Place each risk in the correct cell with a short label.

### Step 6 — Save to Notion
Use the Notion MCP to:
- Create a new page titled: "[Business Name] — Risk Intelligence Report"
- Add the business overview as an intro paragraph
- Add the cybersecurity checklist as a to-do list
- Add the top risks as a simple table with Likelihood, Impact, and Priority columns
- Add the full recommendations as a section below

### Step 7 — Save to Google Drive
Use the Google Drive MCP to:
- Create a new Google Doc titled: "[Business Name] — Risk Management Report"
- Write the full risk management report from Step 4 into the document
- Include the risk matrix as a formatted table

### Step 8 — Save to Canva
Use the Canva MCP to:
- Generate a visual one-pager showing:
  - The risk matrix as a colour-coded grid
  - The top 5 risks as a visual list
  - The essential checklist items
- Style it cleanly so it could be presented or printed

### Step 9 — Confirm to the user
Tell the user:
- A brief summary of what was found (business type, key risks identified)
- That the outputs have been saved to Notion, Google Drive, and Canva
- Offer to go deeper on any specific risk or section

---

## Tips

- If the business is very early stage with no documents, use their verbal
  description — you can still produce a solid analysis
- If they are in a regulated industry (healthcare, finance, legal) flag
  compliance risks like GDPR, HIPAA, or FCA as high priority
- If they mention specific competitors, note them in the industry risk context
- Keep all language simple — assume the user is not a security expert
- Never use acronyms without explaining them first
- If saving to any MCP fails, still deliver the full output in the chat
  so the user does not lose their report
