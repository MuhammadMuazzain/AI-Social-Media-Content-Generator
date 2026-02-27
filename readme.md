# 🤖 Social Media AI Content Pipeline

A fully automated, end-to-end social media content production system built with **n8n**, **Claude Sonnet**, **Perplexity AI**, and **HeyGen**. One trigger generates researched topics, writes all content, produces an AI avatar video, and delivers everything to Slack — organized in Google Sheets.

---

## 📸 Workflow Preview

![Social Media AI Content Pipeline](./Social%20Media%20AI%20Content%20Pipeline.png)

---

## ⚙️ What It Does

```
TRIGGER (Daily 8am auto OR manual webhook)
        ↓
① RESEARCH      — Perplexity finds top 5 trending topics in your niche
        ↓
② GUARDRAIL     — Token budget check before any expensive API call
        ↓
③ CONTENT GEN   — Claude Sonnet generates in one batch:
                    • Short-form video script (55 sec)
                    • 5 hook variants
                    • Twitter/X thread
                    • LinkedIn post
                    • Instagram caption + hashtags
                    • 3 CTA variants
        ↓
④ VIDEO         — HeyGen avatar video (1080×1920 portrait, auto-captioned)
        ↓
⑤ ORGANIZE      — Google Sheets logs all content, status, cost, video URLs
        ↓
⑥ DELIVER       — Full package sent to Slack in threaded messages
```

---

## 🔌 Tech Stack

| Tool | Purpose |
|---|---|
| [n8n](https://n8n.io) | Workflow automation engine |
| [Claude Sonnet](https://anthropic.com) | Script, captions, hooks, threads |
| [Perplexity Sonar](https://perplexity.ai) | Real-time trend research |
| [HeyGen](https://heygen.com) | AI avatar video generation |
| [Slack](https://slack.com) | Content delivery + approvals |
| [Google Sheets](https://sheets.google.com) | Content tracker & dashboard |
| [OpenClaw](https://openclaw.ai) | Bot trigger via webhook |

---

## 💰 Token Budget Management

Built-in guardrails to stay within **$400/month**:

- Daily budget auto-calculated: `$400 ÷ 30 = ~$13.33/day`
- Estimated cost per full run: `~$0.25`
- High-virality topics (score 9+/10) → **paused, Slack approval required**
- Budget exceeded → **skipped + Slack notification**
- All content generated in **one batch Claude call** (saves ~60% vs. separate calls)

**Estimated monthly cost: ~$158**.

| Service | Est. Cost/month |
|---|---|
| Perplexity Sonar | ~$3 |
| Claude Sonnet | ~$45 |
| HeyGen (30 videos) | ~$90 |
| n8n cloud | ~$20 |
| **Total** | **~$158** |

---

## 🚀 Setup

### 1. Import the Workflow
- Download `social_media_ai_pipeline.json`
- In n8n: **Workflows → Import from file**

### 2. Add Credentials
| Service | Credential Type |
|---|---|
| Perplexity | HTTP Header Auth |
| Anthropic (Claude) | Anthropic API |
| HeyGen | HTTP Header Auth |
| Slack | Slack Bot Token |
| Google Sheets | OAuth2 |

### 3. Configure the `set_config` Node
Update these 4 values:
```
niche                    →  "artificial intelligence and automation"
slack_approval_channel   →  "C0XXXXXXXXX"  (Slack channel ID)
google_sheet_id          →  "your-sheet-id-from-url"
monthly_token_budget_usd →  400
```

### 4. HeyGen Setup
In the `generate_avatar_video` node, set:
```json
"avatar_id": "your-heygen-avatar-id"
"voice_id":  "your-heygen-voice-id"
```

### 5. Google Sheets Setup
Create a sheet with a tab named **`Content Pipeline`** with these headers:
```
Date | Rank | Title | Niche | Virality Score | Target Audience | Status |
Video Script | Best Hook | Twitter Thread | LinkedIn Post | Instagram Caption |
Video URL | Video Filename | Est. Cost USD | Completed At
```

---

## 🔗 OpenClaw / Moltbot Integration

Trigger the pipeline directly from your bot by calling the built-in webhook:

```bash
POST https://YOUR_N8N_URL/webhook/social-pipeline-manual
Content-Type: application/json

{
  "niche": "your niche here"
}
```

**Example bot command:**
> *"Run the content pipeline for the AI tools niche"*
→ Bot hits the webhook → full pipeline executes automatically.

---

## 📁 File Naming Convention

All outputs are auto-named for easy organization:
```
20260227_rank1_ai-models-beat-humans-at-chess_video.mp4
20260227_rank1_ai-models-beat-humans-at-chess_script.txt
```
Format: `YYYYMMDD_rankN_topic-slug_asset-type`

---

## 📦 Files in This Repo

```
├── social_media_ai_pipeline.json   # Import this into n8n
├── Social Media AI Content Pipeline.png  # Workflow screenshot
└── README.md                       # This file
```

---

## 📄 License

MIT — free to use and modify.