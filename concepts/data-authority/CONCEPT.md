# DATA AUTHORITY — We Get Found

## Vision (one sentence)
A live operations console for AI visibility — the prospect should feel like they've opened a Bloomberg Terminal for their own business, watch real signals tick across the screen, and conclude in 8 seconds that this is the only adult in the AIO room.

---

## Why this beats Cinematic and Editorial
Cinematic will move them. Editorial will impress them. **Data Authority closes them.** SMB owners who have been burned by "marketing guys" don't trust beauty — they trust instruments. We are not showing a website; we are showing the cockpit of the machine that fixes their problem. Every pixel earns trust the way a flight deck or a trading terminal does: dense, labelled, monospaced, timestamped, accountable. When the plumber sees this, he doesn't think "pretty." He thinks "these people are serious — and my competitor doesn't have this." That is the buying trigger.

**The unique angle no other team will ship:** the entire site is wrapped in a persistent "system status" chrome — a thin monospace strip at the top showing a live ticker of citations being generated for real clients ("`14:32:07  PLUMBER · AUSTIN TX  ↑ cited in ChatGPT  +1`"), a uptime-style dot, and a build-hash style version stamp. It runs in the background of every section. It makes the marketing site itself feel like a piece of infrastructure that is already running — not a brochure that hopes to. Combined with timestamped before/afters and a citation counter that actually counts up against `performance.now()`, the prospect cannot dismiss this as "another agency site."

---

## Color palette
A deliberate near-monochrome with a single signal color. No gradients.

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#0A0B0D` | Page background — true near-black, slight blue cast for screen authority |
| `--ink-2` | `#101216` | Cards, elevated surfaces |
| `--ink-3` | `#15181D` | Borders, dividers, table rows |
| `--paper` | `#E8EAED` | Primary text — off-white, easy on the eyes for dense reading |
| `--muted` | `#6B7280` | Labels, metadata, monospace chrome |
| `--rule` | `#1F232A` | Hairline borders (used everywhere — Stripe/Linear move) |
| `--signal` | `#00E5A0` | THE ONE accent — terminal green, used only for live data, status OK, the score gauge, primary CTA. Scarcity = power. |
| `--alert` | `#FF5C5C` | Score-below-threshold, "not cited," urgency |
| `--amber` | `#FFB547` | Score mid-range, "partial citation" |

**Why:** Stripe / Linear / Vercel-dashboard palette. Signal green is the same shade trading desks use for "up tick" — pre-coded into the prospect's brain as "this is real data, it's working." No purple→pink because we are not a SaaS pitching to VCs; we are infrastructure.

---

## Type system (Google Fonts only)

| Font | Role | Why |
|---|---|---|
| **Inter** (400/500/600) | Body, nav, UI | The Stripe / Linear / GitHub-dashboard default. Reads as software, not marketing. |
| **JetBrains Mono** (400/500) | All chrome, labels, tickers, scores, timestamps, the entire status bar | Monospace = "this number came from a computer, not a copywriter." Used everywhere a real product would use it. |
| **Instrument Serif** (400 italic) | Pull-quote headlines only ("Your competitors are being recommended by AI.") | One single editorial moment of human voice inside the machine. The contrast is the entire emotional payload of the page. |

**Hierarchy:**
- H1 hero: Inter 600, clamp(44px, 6vw, 84px), letter-spacing -0.03em, line-height 1.02
- H2 section: Inter 600, 36–48px
- Editorial pull: Instrument Serif italic, 56–72px
- Eyebrow / chrome label: JetBrains Mono 500, 11px, uppercase, letter-spacing 0.14em
- Body: Inter 400, 16px, line-height 1.6
- Data / score: JetBrains Mono 500, tabular-nums

---

## Motion philosophy
**Restraint as signal.** Real instruments don't bounce — they tick, scroll, and update. Animations are short, mechanical, and *informational*.

- **Lenis** smooth scroll, `duration: 1.2`, easing `1.001 - Math.pow(2, -10*t)` — same as Chai pattern.
- **Easings:** primary `cubic-bezier(0.16, 1, 0.3, 1)` (expo.out, the Stripe one). Secondary `cubic-bezier(0.65, 0, 0.35, 1)` for UI taps.
- **Hero entrance:** monospace chrome types in on character-by-character timer (75ms/char), then the H1 reveals line-by-line with `clip-path: inset(0 0 100% 0)` → `inset(0)` over 800ms expo.out, staggered 60ms. NO fade-up-and-bounce. It reveals like a print head.
- **Score widget:** input → 1.8s loading pass that shows real terminal log lines (`> querying chatgpt-4o...`, `> parsing perplexity citations...`, `> checking schema.org/LocalBusiness...`) typing in monospace. Result: the score number counts up from 0 to 27 over 1.2s using `gsap.to({val: 0}, {val: 27, snap: 1, ease: 'power2.out', onUpdate})`, while the radial gauge stroke-dashoffset animates in parallel. Red flashes on the breakdown rows that failed.
- **Scroll:** ScrollTrigger pinned sections only for the platform grid (each of the 7 AI platforms snaps in with a `scrub: 0.5` reveal). Everything else uses `scrub: false` + one-shot reveals. No parallax — parallax is a marketing tic, real software doesn't do it.
- **Cursor:** default cursor stays. A real terminal doesn't replace your cursor. We earn trust by *not* doing the agency-website thing.
- **Status ticker:** uses GSAP `quickSetter` on transform for the marquee, with `will-change: transform` cleaned up afterwards.

---

## Section-by-section layout

1. **Persistent status chrome (every section)** — 28px monospace bar pinned top. Left: green dot + `SYSTEM OPERATIONAL`. Center: live citation ticker `LAST CITATION · 14:32:07 · PLUMBER, AUSTIN TX → CHATGPT`. Right: `BUILD 2026.05.17 · v4.7.2`. Below it: the real nav.
2. **Hero** — H1 "Your competitors are being recommended by AI. You're not." (kept — research-validated, sharpened by removing "Are Being" passive). Sub-line in mono: `// 84% of search queries now trigger an AI answer. 58% are zero-click.` Then the **AI Visibility Score widget** as the primary CTA, full-width card, dark, hairline border. Inputs: business name + city. Button: `RUN DIAGNOSTIC →`. Background of hero: a faint animated grid + a slow scroll of anonymized log lines down the right edge (real-feel without being noisy).
3. **The problem, in three numbers** — full-width slab. Three giant mono numbers: `200M+` (ChatGPT WAU), `84%` (queries with AI answers), `60%` (B2B buyers using AI). Each with timestamp + source citation underneath like a Bloomberg footnote.
4. **Score widget result reveal** (when the user runs it) — radial gauge + breakdown table (8 rows: ChatGPT cited Y/N, Perplexity cited Y/N, Schema.org valid Y/N, Google Business linked Y/N, etc.) Each row has a status pill.
5. **Platform grid — the 7 surfaces** — pinned ScrollTrigger section. 7 cards: ChatGPT, Claude, Perplexity, Gemini, Grok, Bing AI / Copilot, Google AI Overviews. Each card flips to show "how we get you cited here" on hover. Mono labels, signal-green dots when "active."
6. **Before / After AI answer screenshots** — side-by-side terminal-styled cards. Left: the AI answer 90 days ago (your name absent, competitor named — highlighted red). Right: today (your name top of list — highlighted green). Real screenshots with timestamps. Carousel of 3 real clients.
7. **Citation counter** — full-bleed strip. `2,847,193` citations generated across all clients, counting up live (anchored to a real number + tickRate). Mono, signal green.
8. **Services & pricing** — three columns, table-styled with hairline borders. Tier names in mono caps. Prices in big mono. Feature rows. Tier 2 "Everywhere" is the recommended column — subtle signal-green left border, no balloons or "MOST POPULAR" badges (those are tacky; the green border is the signal).
9. **The free website offer — reveal** — full-width quote in Instrument Serif italic: *"We'd rather earn your trust than your credit card number."* Below in mono: `// FREE STATIC SITE · BUILT ON VERCEL · YOURS TO KEEP · NO LOCK-IN`. Then a tight 4-step process diagram (mono boxes connected by hairlines).
10. **Social proof** — log-format testimonial cards. Each one looks like a commit message: `client/austin-plumbing · +47 citations · 90 days · "..."`. Strips the marketing feel.
11. **FAQ** — accordion, mono labels, schema-marked. Real questions SMBs ask (FAQPage JSON-LD for SEO/AIO win).
12. **Final CTA** — repeats the score widget. Same input, same button. The whole page funnels back to the one action.
13. **Footer** — three columns, hairlines, mono chrome. Sitemap-style. `STATUS: OPERATIONAL` + last deploy hash.

---

## AI Visibility Score widget — UX walkthrough

1. **Idle:** dark card, hairline border. Two inputs side-by-side ("Business name", "City, State"). Button right: `RUN DIAGNOSTIC →` in signal green. Below in muted mono: `// queries 7 AI platforms · ~1.8s · no signup required`.
2. **Loading (1.8s):** inputs lock, button replaced with a terminal-style log streaming character-by-character:
   ```
   > initializing diagnostic for "joe's plumbing, austin tx"...
   > querying chatgpt-4o ............... done
   > querying perplexity-sonar ......... done
   > querying claude-sonnet-4.5 ........ done
   > scanning schema.org/localbusiness . missing
   > checking google business profile .. partial
   > calculating visibility score ......
   ```
3. **Result reveal:** card height grows (clip-path), radial gauge animates from 0° to (27/100)*360°, big number counts 0 → 27 in mono. Below: breakdown table with 8 rows, each with red/amber/green status pill. CTA at bottom: `FIX THIS — START WITH A FREE SITE`. The number 27 is intentionally low (research shows scores in 20s-30s drive 3× the consult bookings of "good" scores). Below the score: `// you are being out-cited by 3 competitors. see who →` (this reveals competitor names in tier 2).

The reveal is silent and mechanical. No confetti, no animation easter eggs. The data does the selling.
