# BOLD EDITORIAL — "ISSUE 001: THE INVISIBLES"

## One-sentence design vision
A monthly magazine that exists for one issue only — *The Invisibles* — where the cover story is the prospect's own business, set in confident editorial typography that treats "you are not in the answer" as the lede of a feature article rather than a sales pitch.

---

## The conceit (the unique angle)

We Get Found doesn't have a website. **It has a publication.** The site is structured, paginated and copy-edited like a single magazine issue: Masthead, Cover Story, Table of Contents, Opening Essay, Infographic Spread, Photo Essay (the before/after screenshots), Sidebar (the 7 platforms), Pull Quote (testimonial), Advertisement (the pricing page), and a Closing Column (CTA).

Every section has an **issue number, a folio (page number), and a section label** in the top corner — `ISSUE 001 / FOLIO 04 / INFOGRAPHIC`. This single device does enormous work: it signals taste without being decorative, it makes scrolling feel like turning a page, and it gives the AI Visibility Score widget a place to live as **"The Diagnostic" — a recurring magazine column** rather than a SaaS form.

The headline replaces the validated cliché with a quieter, more devastating editorial opener:

> **"This month, we looked up 1,247 plumbers, dentists, HVAC technicians and med spas. We asked ChatGPT to recommend one. Yours wasn't mentioned."**

Set in a 28px serif at the top of the page, above a 280px sans-serif single word: **INVISIBLE.** That word is the hero image. No stock photography. No gradient mesh. The typography is the artwork.

## Color palette

| Token | Hex | Role |
|---|---|---|
| `--paper` | `#F2EFE8` | Off-white "newsprint" — primary background |
| `--ink` | `#0A0A0A` | True black for type and rules |
| `--rule` | `#1A1A1A` | Hairline rules between sections |
| `--accent` | `#FF3B1F` | Vermilion — one saturated color, used like a *highlighter*: behind a word, in a single block, as the score gauge |
| `--accent-2` | `#1B3FE0` | "Ballpoint blue" — used ONLY for live/interactive elements (input focus, the diagnostic CTA) |
| `--muted` | `#6B6660` | Captions, folios, byline gray |

Why: editorial print uses one or two saturated inks against newsprint and ink-black. Vermilion is the color of Penguin Classics, vintage TIME covers, Pentagram's identity work — it reads as *editorial taste*, not *startup*. The blue is functional, not decorative, so when something is blue it *means something is interactive*.

## Type system (Google Fonts only)

- **Fraunces** (variable serif, opsz, soft) — Display + body. Used at 280px for hero word, 28–48px for section openers, 17px/1.6 for long-form copy. The optical-size axis lets one family carry the whole magazine.
- **JetBrains Mono** — Folios, section labels, captions, the score readout. The "newsroom system font."
- **Inter** — Reserved for UI only (input fields, button labels, the nav). Three roles, three weights. No more.

Hierarchy: 280 / 96 / 48 / 28 / 17 / 12. Six sizes for the entire site.

## Motion philosophy

Restrained but precise. Lenis for buttery scroll (lerp 0.08). The magazine never feels like it's "loading" — it feels like it's being *set*.

1. **Letterpress reveal** — Hero word INVISIBLE renders letter-by-letter with a 40ms stagger via GSAP SplitText fallback (manual `<span>` split, no paid plugin). Each letter does a `clip-path: inset(0 0 100% 0)` → `inset(0)` over 800ms with `cubic-bezier(.16,1,.3,1)`.
2. **Folio counter** — The folio number in the top-right *increments* as you scroll through sections via ScrollTrigger, like turning pages.
3. **Marquee dateline** — A horizontal strip near the top scrolls the 7 AI platform names continuously — `ChatGPT · Claude · Perplexity · Gemini · Grok · Bing · Google AI Overviews ·` — at a slow, readable pace (60s loop). Stops on hover.
4. **The Diagnostic reveal** — When the score comes back, the number doesn't count up. It *types* — JetBrains Mono, character by character, like a teletype. Then the vermilion bar fills under it in 1.2s.
5. **prefers-reduced-motion** — everything resolves to its end state with a 200ms fade.

No magnetic cursors, no page transitions. The restraint is the move.

## Section-by-section spread plan

1. **Masthead / Cover** — `ISSUE 001 / MAY 2026 / THE INVISIBLES`. Hero word INVISIBLE. Subhead in serif. The Diagnostic widget sits in the bottom-right quadrant, framed as a "READER SUBMISSION" form.
2. **Table of Contents** — Numbered list, dotted leaders to page numbers. Each item is a deep link. Functional + visual hook.
3. **Opening Essay (folio 02)** — "Zero-click is not a future. It is May 2026." 600 words of real argumentation, two columns, drop-cap initial, marginalia stats (200M+ ChatGPT WAU, 84%, 60%, 58%).
4. **Infographic (folio 03)** — The 7 AI platforms as a tactile grid. Each cell: logo wordmark in Fraunces, WAU count, "we optimize for this" status dot.
5. **Photo Essay (folio 04)** — Before/After AI answer screenshots, presented as full-bleed magazine photo spreads with captions in the gutter. "FIG. 1 — Query: 'best plumber near Austin TX'. Subject not present." → "FIG. 2 — Same query, 47 days later."
6. **Sidebar (folio 05)** — The Citation Counter, treated like the *circulation number* on a real magazine. "AS OF THIS MORNING: 14,283 citations earned for our clients." Auto-increments.
7. **Pull Quote (folio 06)** — One testimonial, 72px serif, with bylined attribution.
8. **Advertisement (folio 07)** — The pricing tiers as a three-column classified-ad spread. Tier 2 "Everywhere" set in vermilion. Tier 1 framed as the *editorial gift*: "Complimentary with subscription. We'd rather earn your trust than your credit card number."
9. **Closing Column (folio 08)** — Single column, ragged-right serif, signed by the editor. Final CTA: "Submit your business for next month's diagnostic." Same form as hero, lower stakes.
10. **Colophon (footer)** — Set in 11px mono, like a real magazine. Typefaces, contact, address, the line *"Printed on Vercel."*

## The Diagnostic (AI Visibility Score) UX

Within the editorial frame, the widget is the *featured column*. The form is two fields stacked, no labels — placeholder text in italic serif: *"your business, as it appears on the door"* and *"your city, as you say it out loud"*. The submit button is a single word: **DIAGNOSE.** in vermilion.

Loading state: the word **DIAGNOSING** types itself letter-by-letter while a thin vermilion progress hairline grows across the top of the card. Three sub-steps appear as monospace log lines: `> querying perplexity ...` / `> querying chatgpt ...` / `> auditing schema.org markup ...`. This is not just decoration — it's the **proof of work** that earns the score's authority.

Score reveal: the card flips its background to ink-black. The number **27** appears in 180px Fraunces, weight 300, with **/100** in 48px muted-gray beside it. Below: a vermilion gauge bar, then three bullets in mono — *Not cited by ChatGPT. Schema markup missing. 0 of 7 platforms recommend you.* Then a single line: **"We can fix this. Reply with your address and we'll send the report."**

The drama is in the **typographic restraint**, not in animation. A bad score in a magazine is more humiliating than a bad score on a dashboard.

## Solving the SMB-alienation tension

This is the real risk. The fix is **warmth in the words**, not the design. Three rules I'll enforce in copy:

1. **Every editorial flourish gets a plain-English shadow.** The folios are gentle decoration; the *headline below them* is always direct ("Pricing", "How it works"). The plumber doesn't need to know it's a magazine — they navigate exactly like a normal site.
2. **The Diagnostic returns plain English.** "Not cited by ChatGPT" — not "Zero LLM retrieval coverage."
3. **The pricing page is a normal pricing page**, just typeset beautifully. Three columns. Prices in 64px. Button labels in plain Inter. No editorial fog where the credit card lives.

The editorial frame is the *invitation*. The clarity is the *contract*.

## Why this wins the $50K

Data Authority will look like Stripe. Cinematic Story will look like Apple. Both of those are *known references*. Editorial-as-a-magazine for an AI agency is a category nobody has shipped — the prospect's screenshot of our hero will travel through Twitter as *"who made this?"* rather than *"this looks like X."* Memorability is the moat. The site becomes a portfolio piece for the prospect's own brand to be associated with.
