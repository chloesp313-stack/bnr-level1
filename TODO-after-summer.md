# TODO — website fixes to do after summer courses

> A plain-English to-do list from a "blind-spot pass" Claude did on `index.html`
> on 2026-07-04. Nothing here has been changed yet — this is the parking lot.
>
> **How to use this later:** open a new session and say something like
> *"Let's work through TODO-after-summer.md, starting with item 1."* Claude will
> re-read the site and pick up from here. Do them in any order; they're sorted
> by how much they matter.

---

## 🔴 Could quietly cost you students (do these first)

### 1. The "预约试听课" button is a dead end
The main call-to-action button links to `weixin://`, which is a placeholder.
On almost every phone, tapping it does **nothing** — so a parent ready to sign
up hits a wall. Right now the only working contact path is scanning the QR code.
- **Fix idea:** make the button jump straight to the QR code / contact section,
  or show the WeChat ID, instead of a broken link.
- **Highest priority — this is the money button.**

### 2. Fonts (and maybe the design) may break for mainland-China parents
The page loads its fonts from **Google's servers**, which are blocked/unreliable
in mainland China — exactly where the audience is. English headings and the big
numbers may silently fall back to a plain font and look different than designed.
- **Fix idea:** use fonts that don't depend on Google, or bundle the font so it
  always loads. Ask Claude to explain the trade-offs first.

### 3. The two student videos are very heavy (58 MB and 75 MB)
On phone data these can load slowly or eat a parent's data — so the best proof
(kids reading well) may never play.
- **Fix idea:** compress the videos down to a much smaller size, or load them
  only when tapped.

### 4. No preview card when the link is shared in WeChat
The page has no share title/description/preview image set. Since WeChat sharing
is likely the main way this spreads, a shared link currently looks bare, which
lowers how many people tap it.
- **Fix idea:** add share (Open Graph) info — a title, a one-line blurb, and a
  preview image (the course poster would work well).

---

## 🟡 Looks a little unfinished

### 5. The beautiful course poster is sitting unused
`素材参考/BNR课程海报Chloe老师.png` is never shown on the page. Meanwhile the
cover screen shows **three empty colored rectangles** as stand-in "books."
- **Fix idea:** put the real poster or real book covers on the cover screen so
  the top of the page feels real, not like a template.

### 6. The scroll hint is slightly contradictory
It says "向上滑动" (swipe up) but the arrow points **down**. Tiny, but it's the
very first thing a visitor reads.
- **Fix idea:** make the words and the arrow agree.

---

## 🟢 Minor / worth a quick check

### 7. Contact depends on a single image
If the QR code image ever fails to load, there's no backup — the WeChat ID isn't
written anywhere in text.
- **Fix idea:** add the WeChat ID as text near the QR code as a fallback.

### 8. Double-check customer-facing claims
"14年一线英语教学经验" and the numbers (800–1000 词次, 170 词汇, etc.) are the
claims parents trust you on. Just confirm they're all current and accurate.
- **This one only you can do — it's about facts, not code.**

---

## Suggested order if you're short on time
Do **1 → 2 → 3 → 4** first (the "quietly losing students" group), then **5** for
the biggest visual upgrade, then the rest as polish.

## A good habit for when you pick this up
Ask Claude to **plan first and show you before changing anything**, and to
**quiz you at the end** so you understand what changed. (See `CLAUDE.md`.)
