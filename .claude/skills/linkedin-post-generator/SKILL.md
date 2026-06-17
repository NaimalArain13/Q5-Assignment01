---
name: linkedin-post-generator
description: Generate a LinkedIn post following 2026 best practices (hook, body, CTA, hashtags). Use when the user wants to write, draft, or generate content for a LinkedIn post about any topic — learnings, announcements, insights, or resources. Always reads the best practices reference before writing.
---

# LinkedIn Post Generator

## Overview

This skill generates a LinkedIn post that follows 2026 engagement best practices. It structures the post with a scroll-stopping hook, a value-packed body, a clear call-to-action, and 3–5 targeted hashtags. Links are always placed in a "First Comment" section — never in the post body.

## Workflow

### Step 1 — Read Best Practices

Before writing anything, read `{baseDir}/references/linkedin-best-practices.md` in full. All structural and formatting decisions must follow those guidelines.

### Step 2 — Gather Input

Ask the user for:
- **Topic** — what the post is about
- **Key points / learnings** — bullet list of things to share
- **Links / resources** — any URLs to include (will go in first comment)
- **Target audience** — who should find this valuable (optional, helps tune the hook)
- **Tone** — professional / conversational / storytelling (default: conversational)

### Step 3 — Generate the Post

Write the post following this exact structure:

```
[HOOK — 1-2 lines, ≤210 chars, no filler words, must create curiosity or make a bold claim]

[BLANK LINE]

[CONTEXT — 2-3 lines explaining why this matters]

[BLANK LINE]

[BODY — numbered list or short paragraphs, one idea each]

[BLANK LINE]

[CTA — 1 question inviting comments, or an invitation to save/follow]

[BLANK LINE]

[HASHTAGS — 3 to 5 only, placed at the very end]
```

Rules to enforce while writing:
- Hook must NOT start with "I" or a weak opener like "Today I want to share..."
- Keep total post length between 1,300–1,900 characters
- Short paragraphs — 1–2 sentences max each
- No Unicode bold, no emoji on every line — reads as AI-generated
- Never include external links in the post body

### Step 4 — Add First Comment Block

After the post, write a clearly separated "First Comment" section:

```
---
FIRST COMMENT (paste this as your first comment after posting):

[Resource name 1]: [URL 1]
[Resource name 2]: [URL 2]
...
```

This keeps links out of the post body to avoid LinkedIn's reach penalty.

### Step 5 — Save Output

Write the complete post + first comment block to `linkedin-post.md` in the current working directory.

Confirm with the file path and character count.

## References

- `{baseDir}/references/linkedin-best-practices.md` — Always read before writing. Contains the full 2026 structure guide, hook frameworks, hashtag rules, length targets, and engagement signal priority.
