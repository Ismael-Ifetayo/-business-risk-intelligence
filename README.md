# Business Risk Intelligence Claude Skill

A Claude skill that analyses any business and automatically generates a full cybersecurity checklist, risk management report, and visual risk matrix — saved directly to Notion, Google Drive, and Canva.

## What it does

Feed it any business content a plan, pitch deck, description, or document and it will:

1. **Analyse** the business type, industry, digital assets, and competition
2. **Generate** a tailored cybersecurity checklist (Essential vs Recommended)
3. **Generate** a full risk management report with recommendations
4. **Generate** a risk matrix scoring each risk by likelihood and impact
5. **Save** everything automatically to Notion, Google Drive, and Canva

## How to trigger it

Just talk to Claude naturally after installing the skill:

- *"Analyse my business"*
- *"What are my security risks?"*
- *"Create a risk matrix for my startup"*
- *"Do a security audit on my business plan"*
- Upload any business document and say *"check this"*

No special commands needed. Claude loads the skill automatically.

## Outputs

| Output | What it contains | Saved to |
|---|---|---|
| Cybersecurity checklist | Passwords, website security, data protection — tailored to your business | Notion |
| Risk management report | Business overview, top 5 risks, descriptions, recommendations, priority order | Google Drive |
| Risk matrix | Likelihood vs impact grid with colour coding and action labels | Canva |

## MCP Connections required

This skill connects to three external services via MCP:

- **Notion** — `https://mcp.notion.com/mcp`
- **Google Drive** — `https://drivemcp.googleapis.com/mcp/v1`
- **Canva** — `https://mcp.canva.com/mcp`

Make sure all three are connected in your Claude settings before running the skill.

## Installation

1. Download or clone this repo
2. ZIP the `business-risk-intelligence` folder (the folder must be at the root of the ZIP)
3. Go to **claude.ai → Customize → Skills**
4. Click **+** then **+ Create skill**
5. Upload the ZIP file
6. Make sure **Code execution** is enabled in settings

## Files

```
business-risk-intelligence/
├── SKILL.md       ← the full skill instructions
└── README.md      ← this file
```

## What I learned building this

This was my second Claude skill. The key things that make a skill work well:

- The `description` field in the frontmatter is everything it's what tells Claude when to load the skill. Pack it with real trigger phrases people would actually say
- Break the instructions into clear numbered steps Claude follows them in order
- Always add a Tips section for edge cases
- If an MCP connection fails, the skill should still deliver output in chat never let the user lose their work


## Built with

- [Claude Skills by Anthropic](https://claude.ai)
- Notion MCP
- Google Drive MCP
- Canva MCP

## Author

Built as part of learning Claude Skills by Anthropic.
Ifetayo
