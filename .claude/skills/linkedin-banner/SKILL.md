---
name: linkedin-banner
description: Generate a LinkedIn post banner image via Canva MCP tools. Use when the user wants to create a LinkedIn banner, social media graphic, or post image using Canva. Orchestrates the full workflow: generate design candidates → user selects → inject topic content → export PNG → save locally.
---

# LinkedIn Banner Generator

## Overview

This skill creates a professional LinkedIn post banner using Canva MCP tools. It takes the user's topic list, generates multiple design candidates in Canva, lets the user pick one, injects the topics into the design's inner area, and exports the final image as a PNG saved locally.

## Workflow

### Step 1 — Gather Input

Ask the user for:
- **Topics list** (numbered, e.g. "1. AI Agents 2. Prompting")
- **Title** for the banner (e.g. "What I Learned Last Sunday")
- **Subtitle / source** (e.g. "Agent Factory | Panaversity")
- **Style preference** (default: dark tech theme with blue/purple gradient)

### Step 2 — Generate Design Candidates

Call `mcp__claude_ai_Canva__generate-design` with:
- `design_type`: `"facebook_post"` (horizontal ~1200×628px — closest to LinkedIn's recommended image ratio)
- `query`: Build a rich prompt from user input. Example:

```
Create a professional LinkedIn post banner for a tech learner.
Title: "[USER TITLE]"
Subtitle: "[USER SUBTITLE]"
List these topics with numbered bullets:
[USER TOPICS]
Design style: [USER STYLE or "modern dark tech theme with blue/purple gradient accents, clean professional typography"].
Suitable for LinkedIn sharing.
```

### Step 3 — Present Candidates

Display the returned design candidates as a table:

| # | Thumbnail | Canva Preview |
|---|-----------|---------------|
| 1 | [View](thumbnail_url_1) | [Open](canva_url_1) |
| 2 | [View](thumbnail_url_2) | [Open](canva_url_2) |
| 3 | [View](thumbnail_url_3) | [Open](canva_url_3) |
| 4 | [View](thumbnail_url_4) | [Open](canva_url_4) |

Ask: "Which design do you prefer? (1–4)"

### Step 4 — Save Selected Design

Call `mcp__claude_ai_Canva__create-design-from-candidate` with the `job_id` and `candidate_id` of the chosen design. Save the returned `design_id`.

### Step 5 — Inject Topics into Inner Rectangle

Call `mcp__claude_ai_Canva__start-editing-transaction` with the `design_id`.

Inspect the returned `richtexts` to find the text element that is NOT the main title and NOT the badge label — this is typically the subtitle/description element positioned in the lower section. Use its `element_id` for the following operations.

Call `mcp__claude_ai_Canva__perform-editing-operations` with ALL of these operations in a single call:
1. `replace_text` — set the element text to the numbered topics list
2. `position_element` — move to `top: 110, left: 190` (inside the image area)
3. `resize_element` — set `width: 560`
4. `format_text` — apply `color: "#FFFFFF"`, `font_size: 22`, `font_weight: "bold"`, `line_height: 2.3`, `text_align: "start"`

Show the preview thumbnail to the user. Ask: "Looks good? Shall I save?"

### Step 6 — Commit Changes

Only after user confirms — call `mcp__claude_ai_Canva__commit-editing-transaction` with the `transaction_id`.

### Step 7 — Export as PNG

Call `mcp__claude_ai_Canva__export-design` with:
- `design_id`: the saved design ID
- `format`: `{ "type": "png", "export_quality": "regular" }`

> Note: Use `export_quality: "regular"` — "pro" quality returns a permission error.

### Step 8 — Download PNG Locally

Use `curl -L "<export_url>" -o "linkedin-banner.png"` via Bash to save the PNG to the current working directory.

Confirm success by showing the file size.
