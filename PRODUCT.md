# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/vanilla JS (no framework, no build step). Deployed on Cloudflare Pages (haarlemwalk.nl / haarlemwalk.pages.dev), auto-deploying on push to `main` of `ricepastanoodle/haarlem-clues`.

## Users

Primary user: a tourist visiting Haarlem, looking for a self-guided alternative to a traditional (audio) walking tour — explored at their own pace, without booking a slot or joining a group. Locals rediscovering their own city are a secondary audience the product also speaks to ("Gemaakt om Haarlem te leren kennen als een local"), but tourists are the primary user the product is designed around right now.

## Product Purpose

A free, self-guided digital scavenger-hunt tour through Haarlem's city centre. The user follows poetic hints to find 21 stops (or a shorter 9-stop route, ~1 hour), listens to an audio story at each one, solves on-site questions and photo assignments, and earns points along the way. The tour starts and ends at the Grote Markt. Works entirely in the browser — no app required — and can also be installed as a PWA for home-screen access, including offline.

Currently free deliberately: the product is pre-revenue and gathering reviews and testers. It may become paid in the future — "free" is a current-stage choice, not a permanent brand commitment, and should not be treated as an immovable constraint in future product/design decisions.

## Positioning

What a plain audio-tour app does not have: a game layer on top of the walking experience — poetic/riddle-style hints (rather than direct directions), points that are spent on extra hints or revealed answers, a post-tour score/time/hints-used summary, and a shareable leaderboard. The narrative quality of Haarlem's own hidden stories is also part of the draw, not just the mechanics.

## Operating Context

- Used outdoors, on a phone, while walking through Haarlem's city centre — GPS tracks the user's position along each leg of the route and updates progress on a map as they walk.
- Two route lengths: the full 21-stop route and a short 9-stop route (~1 hour).
- At each stop: an audio story, a poetic hint leading to the location, a question or photo assignment to solve, and the option to reveal an extra hint or the answer outright (both cost points).
- End of tour: a stats screen (score, elapsed time, hints used) and a photo gallery of the user's own tour, plus the option to submit a score to a public leaderboard (separate leaderboards for the short and full route) and to submit free-text feedback.
- Installable as a PWA (manifest + service worker), with a dedicated manual install-flow banner for iOS (which has no native install prompt).
- Backend: Supabase (leaderboard scores + feedback submissions) via its public anon key, called directly from the client.

## Capabilities and Constraints

- No user accounts or login — participation is anonymous.
- Bilingual NL/EN via a client-side i18n system (`i18n.js`, `data-i18n` attributes, in-page language toggle) — both languages are first-class, not an afterthought translation layer. More languages may be added in the future.
- No backend framework or server-rendered content; all dynamic behavior (i18n, GPS tracking, progress state, Supabase calls) runs in client-side vanilla JS.
- Works fully offline once installed as a PWA, for the tour experience itself (service worker precache scoped to `tour.html` and its assets).
- Analytics via Umami (privacy-friendly, no cookie banner needed).

## Brand Commitments

Name: Haarlem Walk (tagline: "Digitale Wandeltour"). Visual identity currently built around warm cream/ink tones, a serif display face (Instrument Serif) paired with a monospace supporting face (IBM Plex Mono) — not yet recorded in a DESIGN.md.

## Evidence on Hand

- Live production site: haarlemwalk.nl (and haarlemwalk.pages.dev).
- Real stop content for the route (names, photos, hints) already exists in the codebase for all 21 stops; 5 of the 7 homepage-highlighted stops now have short video clips (`video/highlights/`), sourced and approved from existing YouTube footage with permission; 2 (Bavokerk, Molen De Adriaan) are pending due to source-video download issues.
- Photo credits on the homepage footer list real photographers (Wikimedia Commons contributors) whose work is used with attribution — do not fabricate additional sources or credits.
- No testimonials, press mentions, or user reviews exist yet — the product is actively seeking its first reviewers/testers; do not fabricate any.

## Product Principles

1. Self-guided and unhurried: no fixed times, no groups — the user sets their own pace, in their own browser, with no app install required to start.
2. The game layer is the differentiator: hints, points, and the shareable leaderboard are what distinguish this from a generic audio tour, and should stay legible and rewarding, not bolted-on.
3. Bilingual by default: NL and EN are both first-class; new copy and features ship translated in both, not NL-only with EN as an afterthought.
4. Free is a current stage, not a permanent constraint: the product is deliberately free right now to gather reviews/testers, and may introduce payment later — don't treat "free" as an immovable brand fact when evaluating future monetization-adjacent decisions.
5. Built for the street, not just the screen: core flows (hints, GPS progress, audio, photo capture) must hold up outdoors, on a phone, in one hand, while walking.

## Accessibility & Inclusion

No product-specific accessibility requirement has been established beyond standard web practice (the carousel and hero video already respect `prefers-reduced-motion`).
