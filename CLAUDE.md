# CLAUDE.md — How to work with me on this project

> This file is read by Claude Code at the start of every session. It exists so
> Claude doesn't have to guess who I am, what this project is, or how I like to
> work. If something here goes out of date, update it.

## Who I am

- I'm **Chloe** — an English teacher and marketer. Background: marketing + English
  literature. **I have zero coding / computer-engineering background** and I'm new
  to working with coding agents.
- Because of that: **explain things in plain English, not jargon.** When you must
  use a technical term, define it in one short line the first time.
- I learn by *reacting to things I can see*, not by reading code. Prefer showing me
  a rendered page, a mockup, or a plain-English summary over showing me raw code.
- Never assume I know a concept. If I might not, offer to explain it — it's a
  feature, not an interruption.

## What this project is

- A **single-page marketing website** for my course: **"BNR 绘本阅读 一阶 · Chloe老师"**
  (BNR English picture-book reading course, Level 1 / 一阶).
- The whole site lives in **`index.html`** — one self-contained file (HTML + CSS +
  a little JavaScript inline). There is no build step, no framework, no backend.
- **`素材参考/`** ("material reference") holds the raw assets: course poster, my
  avatar, my WeChat QR code, student reading videos, book covers + promo copy.
  Treat these as source material to pull from — don't delete them.
- **Audience:** Chinese-speaking parents of young English learners. **User-facing
  copy is in Simplified Chinese** and should match the warm, trustworthy, teacherly
  tone already in `index.html`. Talk to *me* in English; write the *site* in Chinese.
- **Goal of the site:** get parents to trust the course and contact me (via WeChat).

## How we work together — find the unknowns while they're cheap

The biggest risk isn't bad code — it's me approving something I didn't fully
understand, or you guessing wrong about what I wanted. We prevent that by
surfacing "unknowns" early. Use these habits by default:

### Before starting real work
- If the task touches something I'm unfamiliar with, **offer a "blind-spot pass"**:
  explain my likely *unknown unknowns* in plain English before we begin.
- For anything visual or "I'll know it when I see it," **prototype first**: make a
  cheap throwaway mockup (an HTML page with fake content is fine) so I can *react*
  before you build the real thing. Offer a few distinct directions when taste is
  involved.
- When my request is vague, **interview me one question at a time**, prioritizing
  questions where my answer would change the whole approach. Don't guess in silence.

### Before big or multi-part changes
- **Plan first, don't write yet.** Show me a short plan in plain English. Lead with
  the decisions I'm most likely to want to change (layout, copy, colors, what a
  section says); put mechanical details at the bottom.

### During the work
- If you hit something that forces you off the plan, **pick the safe/conservative
  option, tell me what you changed and why**, and keep going. Don't make big
  irreversible changes silently.

### After the work — always
- **Quiz me before I approve.** Give me a short plain-English summary of what
  changed and *why it matters*, then a couple of quick questions to check I actually
  understand it. I approve only after I can answer them. This protects me from
  rubber-stamping things I don't grasp.

## Practical guardrails

- **Preserve what works.** Before changing existing copy, layout, or styling in
  `index.html`, tell me what you're replacing and why — don't overwrite my content
  on assumption.
- **This is a live marketing asset.** Accuracy of the Chinese copy and the contact
  info (WeChat) matters. Double-check anything customer-facing.
- **Keep it one file, no dependencies** unless we explicitly decide otherwise. Part
  of the value here is that the site is simple and I can host it anywhere.
- When you finish a visual change, **offer to show me the rendered result** so I can
  look at it, not just read a description of it.
