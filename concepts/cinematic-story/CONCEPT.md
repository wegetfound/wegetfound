# CINEMATIC STORY — We Get Found

## One-Sentence Vision
A scroll-driven feature film where the prospect is the protagonist — opening on the quiet dread of being invisible, building through the antagonist (the AI they cannot see inside), and resolving with the calm authority of being found — so that buying the retainer feels like the end of a story they need to finish.

## Why This Wins
The Data Authority team will out-credential us. The Bold Editorial team will out-typography us. Neither will make a 52-year-old plumber feel a knot in his stomach. We will. Then we'll dissolve it. Emotion closes deals; logic only justifies them after the fact.

## Color Palette
A deliberately restrained, almost monochrome palette — earned color, not decoration.

- `--ink: #0A0B0D` — the void; the AI's blind spot
- `--paper: #F4EFE6` — warm bone-white; relief, daylight, "you've been found"
- `--ash: #1B1D22` — secondary surface; dusk
- `--fog: #9AA0A6` — mid-tone for body copy on dark
- `--signal: #FF4A1C` — a single hot cinema-orange. Used ONLY for: score number, primary CTA, the "found" reveal moment. Earned scarcity = impact.
- `--gold: #C9A55A` — quiet luxury accent, used for tier badges and citation counter ticks

Why: This is the Christopher Doyle / A24 palette — high contrast, warm-not-cold, with one violent accent. It signals "important film" instead of "SaaS landing page." No purple-pink gradients, no glassmorphism, no SaaS-blue.

## Type System (Google Fonts)
- **Display: Fraunces** (700/900, optical size 144, soft slant) — editorial weight that reads as A24/Criterion poster, not tech-bro. Used for hero headline and section openers.
- **Body / UI: Inter** (400/500/600) — neutral, legible, lets Fraunces star.
- **Mono accent: JetBrains Mono** (500) — for the score, citation counter, AI-platform labels. Reinforces "this is a real instrument, not marketing fluff."

Hierarchy: Display `clamp(56px, 9vw, 168px)` → Section `clamp(40px, 5.5vw, 88px)` → Eyebrow `12px / 0.22em tracking, uppercase` → Body `17px / 1.7`.

## Motion Philosophy
Lenis with `duration: 1.6, easing: easeOutExpo` — slower than default. The film must breathe. Combined with GSAP ScrollTrigger pinned scenes (3 of them) so the user physically stops scrolling while a scene plays out.

Specific moves:
- **Curtain reveals**: `clip-path: inset(100% 0 0 0)` → `inset(0 0 0 0)` over 1.4s with `power4.out`. Used for hero headline lines and every scene transition.
- **Scrub:0.5** on parallax layers — not 1, not true. The 0.5 sweet spot from the GSAP skills memory.
- **Pinned Scene 1 (The Invisibility)**: an AI chat thread plays out — user asks "best plumber near me" — answers populate one by one, prospect's name is never among them. Pinned ~150vh.
- **Pinned Scene 2 (The Score Reveal)**: the score number counts from 100 down to 27 while the ring drains. Hold. Then breakdown bars draw in.
- **Pinned Scene 3 (The Resolution)**: same AI thread re-renders — this time the prospect's name appears, highlighted in `--signal`. The shot that sells the contract.
- **Cursor**: custom 10px circle with `gsap.quickSetter`, scales to 60px on interactive elements and labels itself ("ASK", "RUN", "SEE").
- **Imagery**: stark documentary photography — empty storefront at dusk, a phone glowing in a dark kitchen, an empty waiting room. Not stock-cheery; cinematic-melancholy.
- `prefers-reduced-motion`: collapses pins, replaces clip-path with fade, retains layout integrity.

## Scene-by-Scene Layout

1. **OPENING SHOT (Hero)** — Full-bleed dim photograph of an empty storefront. Headline carves in line-by-line: *"While you slept, AI recommended someone else."* Below: the AI Visibility Score widget — minimal, two inputs, one orange button. This is the only CTA above the fold. Sticky nav with "We Get Found" set in Fraunces small caps.

2. **THE ANTAGONIST (Pinned Scene 1)** — The chat-thread scene. Black background, single column. Prospect watches three competitors get named. Their absence is the point. Stat ticker underneath: *"200M people will ask ChatGPT something this week. 84% of those questions trigger an AI answer. Your name appears in 0 of them."*

3. **THE WITNESSES (7 Platform Grid)** — Seven cards, monochrome logos: ChatGPT, Claude, Perplexity, Gemini, Grok, Bing AI, Google AI Overviews. On hover, each card flips to reveal a real query that would surface their business there. Quiet, confident, encyclopedic.

4. **THE EVIDENCE (Before/After AI Answer)** — Two side-by-side phone mockups, scroll-synced. Left: "AI doesn't know you exist." Right: "AI recommends you first." A horizontal slider draws between them as the user scrolls.

5. **THE PROOF (Citation Counter)** — A single huge JetBrains Mono number ticking upward in real time: *citations generated this month for our clients*. Below in `--fog`: small grid of anonymized client wins (industry + city + lift %).

6. **THE OFFER (Pricing)** — Three tiers laid out as film posters, not pricing cards. Each with a one-line tagline:
   - *Discovered — $197/mo. "You exist now."*
   - *Everywhere — $597/mo. "Across all 7." (featured, signal-orange border)*
   - *Dominant — $1,497/mo. "The category is yours."*
   Above the grid in editorial italic: *"The website is free. We'd rather earn your trust than your credit card number."*

7. **THE RESOLUTION (Pinned Scene 3)** — The opening chat re-runs. This time, the prospect's name appears first. Headline cross-fades in: *"Now it's your name they hear."*

8. **CALL TO ACTION (Closing Title)** — Full-bleed `--paper`, single line of Fraunces: *"Run your score. It's free, and it takes 30 seconds."* One button. Footer is a single dignified line.

## AI Visibility Score Widget UX
Within the cinematic frame, the widget behaves like the film's interactive prop — not a SaaS form.

- **Resting state**: a single horizontal line. Placeholder set in mono: `your business / your city`. The orange "RUN SCORE" button is to the right. No card chrome, no shadow — just the line.
- **Loading state (4–6s)**: the line dissolves into a progress narrative — small mono captions cycle: *"Asking ChatGPT…" → "Querying Perplexity…" → "Checking Google AI Overviews…" → "Auditing your schema…"*. Each line fades up + out. This is the suspense beat.
- **Result reveal**: the page background dims to `--ink`. A giant Fraunces numeral counts up from 0 — and stops at the real score (mock: 27). One beat of silence. Then four diagnostic bars draw in: *Citations Found, Schema Health, Answer-Block Coverage, Competitor Lead*. Below: a single line — *"Three competitors outrank you. We can fix this in 30 days."* CTA: *"See your 30-day plan →"*.

This widget IS the hero. The film exists to earn the click.
