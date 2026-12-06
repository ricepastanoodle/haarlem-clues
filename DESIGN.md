---
name: Haarlem Walk
description: Digitale speurtocht door Haarlem — warm, ambachtelijk, historisch.
colors:
  burnt-brick: "#a0522d"
  burnt-brick-deep: "#7a3a1f"
  paper-cream: "#f6f1e8"
  paper-cream-deep: "#ece2d0"
  old-ink: "#241a15"
  old-ink-soft: "#4e3f33"
  gilded-gold: "#d1a349"
  points-gain: "#3d6b3d"
typography:
  display:
    fontFamily: "Instrument Serif, serif"
    fontWeight: 400
  body:
    fontFamily: "IBM Plex Mono, monospace"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "IBM Plex Mono, monospace"
    fontWeight: 600
    letterSpacing: "0.15em"
rounded:
  sm: "4px"
  md: "8px"
  lg: "12px"
  xl: "14px"
  pill: "999px"
spacing:
  sm: "16px"
  md: "32px"
  lg: "48px"
  section: "100px"
components:
  button-primary:
    backgroundColor: "{colors.gilded-gold}"
    textColor: "{colors.old-ink}"
    rounded: "{rounded.sm}"
    padding: "16px 36px"
  button-primary-hover:
    backgroundColor: "#e5b95f"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.old-ink-soft}"
    rounded: "{rounded.md}"
    padding: "14px 28px"
  card:
    backgroundColor: "{colors.paper-cream}"
    rounded: "{rounded.lg}"
    padding: "48px"
  hint-box:
    backgroundColor: "{colors.paper-cream-deep}"
    textColor: "{colors.old-ink}"
    rounded: "{rounded.md}"
    padding: "16px 18px"
---

# Design System: Haarlem Walk

## Overview

**Creative North Star: "De Verweerde Gevelsteen" (The Weathered Gable Stone)**

Haarlem Walk looks like a well-kept old travelogue, not a tech product: warm cream paper, ink-dark text, sienna brick as the structural accent, and gold as the one touch of polish on otherwise weathered, handmade materials — like the gilded lettering on an old gable stone. The pairing of an italic serif display face (Instrument Serif) with a workmanlike monospace body face (IBM Plex Mono) sets the tone directly: elegant storytelling on top, practical field-notebook functionality underneath. The system stays warm and tactile everywhere — never corporate-blue, never a playful children's-app palette, never sterile or clinical.

Depth is used sparingly and functionally: surfaces are flat at rest, and a soft, warm-brown-tinted shadow (never pure black) only appears to lift something that is genuinely floating above the page — a hovering button, the fixed points badge, the install banner, a modal. This keeps the historical, paper-like quality intact instead of turning the UI into a stack of floating cards.

**Key Characteristics:**
- Cream-and-ink base with sienna brick as the only saturated color used broadly, and gold reserved for accents, state, and "found/unlocked" moments.
- Instrument Serif for headlines and emphasis, IBM Plex Mono for everything functional (body copy, labels, buttons, UI chrome).
- Dashed gold borders mark "handwritten note" content (hints); solid gold borders mark structural chrome (route options, maps).
- Flat-by-default; shadows are warm-brown and only earned by floating/overlay elements.
- Generous rounding (8–14px) on cards and media, pill shapes for small floating chrome (points badge, location button).

## Colors

A warm, limited palette: one structural accent (brick), one earned accent (gold), and a cream/ink neutral pair that does almost all the work.

### Primary
- **Verbrande Baksteen / Burnt Brick** (`#a0522d`): the brand's structural color — CTA section background, eyebrows/section kickers sitting on the plain cream background. Used deliberately, not decoratively.
- **Burnt Brick Deep** (`#7a3a1f`): the accessible variant of brick for the same role wherever the surface underneath is already Paper Cream Deep (eyebrows and labels inside the `.stops` section and the points-visual card, negative point values) — plain brick drops under 4.5:1 there, so brick-dark takes over on that one surface.

### Secondary
- **Gilded Gold** (`#d1a349`): the "found/unlocked/polished" accent — primary buttons, the logo tagline, hero label, step-icon borders, dashed hint borders, dot/active indicators, hover states. Gold marks something earned, active, or worth noticing; it is never the default text or background color.

### Neutral
- **Papier Crème / Paper Cream** (`#f6f1e8`): the default page background and the color of light text on dark surfaces (navbar, hero, footer).
- **Paper Cream Deep** (`#ece2d0`): secondary surface background — alternating section backgrounds, hint boxes, route-option cards, dividers.
- **Inkt / Old Ink** (`#241a15`): primary text color and the background of the darkest chrome (navbar/footer/tour topbar).
- **Old Ink Soft** (`#4e3f33`): secondary/supporting text — subtitles, descriptions, hint tips.

### Semantic Exception
- **Puntenwinst / Points Gain** (`#3d6b3d`): the one non-brand color in the system, reserved exclusively for a positive point value in the "Voorbeeld" points demo (`.points-plus`). Gold reads correctly only on dark surfaces and fails contrast on Paper Cream Deep; brick-dark is already the "cost" color for negative values. A muted forest green was chosen over inventing a second brick/gold variant because it carries the universal gain/loss convention and clears AA contrast (4.85:1) on the card background. It is not a general-purpose accent — it never appears outside this one gained-points indicator.

### Named Rules
**The Earned Gold Rule.** Gold never appears as a default or passive color — it marks something active, unlocked, hovered, or worth celebrating (a found clue, a primary CTA, an active dot). If an element is just "there," it stays brick, ink, or cream.

## Typography

**Display Font:** Instrument Serif (with `serif` fallback)
**Body Font:** IBM Plex Mono (with `monospace` fallback)

**Character:** An editorial serif for voice and warmth (headlines, taglines, emphasis, the brand mark itself) paired with a plain, slightly technical mono for structure and function (navigation, labels, body copy, buttons) — storytelling on top of a field-notebook frame.

### Hierarchy
- **Display** (Instrument Serif, clamp(1.4rem, 5.5vw, 3.4rem)): hero H1, section H2s, card H1s, logo wordmark, the serif numerals/emphasis inside the points visual and hint boxes.
- **Headline/Title** (Instrument Serif, italic, ~1.3rem): hero tagline, highlight-carousel titles, route-option titles — a more intimate, quieter serif voice than the display size.
- **Body** (IBM Plex Mono, 0.95–1.1rem, line-height 1.6): paragraph copy, hero subtext, section descriptions.
- **Label** (IBM Plex Mono, 0.72–0.85rem, uppercase, letter-spacing 0.1–0.22em): eyebrows, nav links, hint labels, step labels, badges — the system's "small print" voice, always uppercase and spaced out.

### Named Rules
**The Serif-Says-It-Once Rule.** Instrument Serif appears for titles and single moments of emphasis (a headline, a tagline, a points number) — never for running body text or UI chrome, which stays in the mono face.

## Layout

Centered container at `max-width: 1100px` with 24px side padding. Sections use consistent large vertical rhythm (100px padding, collapsing to 64px under 768px). The tour app itself centers a single card (`max-width: 560–640px`) in the viewport rather than using a dashboard-style multi-column layout — one task, one card, at a time. Responsive behavior collapses multi-column grids (4→2→1 for the "how it works" steps, 2→1 for the points section) at 900px and simplifies navigation (non-essential nav links hidden, language toggle always kept visible) at 768px.

## Elevation & Depth

Flat by default. Cards, buttons, and sections carry no shadow at rest — depth is reserved for elements that are genuinely floating above the page content: a fixed points badge, an install banner, map overlay buttons, hovering primary buttons. When a shadow does appear, it is warm-brown-tinted (`rgba(43, 36, 28, …)`), never neutral/cool black, keeping it consistent with the paper-and-ink palette rather than reading as generic Material elevation.

### Shadow Vocabulary
- **Resting card lift** (`box-shadow: 0 20px 50px rgba(43, 36, 28, 0.1–0.12)`): large, very soft shadow under the main tour card and the points-visual card — just enough to separate it from the background, not to look stacked.
- **Floating chrome** (`box-shadow: 0 2–4px 10–14px rgba(43, 36, 28, 0.2–0.45)`): tighter, more present shadow for small fixed/floating elements (points badge, enable-location button, nav arrows).
- **Modal/overlay** (`box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5)`): the one place true black is used — full-screen overlays that need to visually separate from everything behind them.

### Named Rules
**The Flat-Until-Floating Rule.** A shadow is a signal that something is physically off the page surface (fixed, floating, or an overlay) — not a default decoration on every card.

## Shapes

Generously rounded, never sharp: 4px on small buttons/chips, 8px on hint boxes and media frames, 12px on primary cards, 14px (`xl`) on the highlight-carousel video frame, and full pill (`999px`) or circular (`50%`) shapes for small floating controls (the enable-location button, step icons, nav arrows, the logo mark at `22%` — a soft squircle, not a true circle). Borders come in two deliberate styles: a **dashed gold border** for anything presented as a handwritten note or found clue (hint boxes, info content), and a **solid gold border** for structural chrome (route-option cards, map frames, the points-visual card) — dashed means "content," solid means "structure."

## Components

Warm and tactile throughout — generous rounding, a dashed-border "handwritten note" treatment for hints, gold as the one accent that signals interactivity or being-unlocked. Nothing in the system reads as sharp, cold, or clinical.

### Buttons
- **Shape:** 4px (primary/pill actions), 6px (secondary)
- **Primary:** gold background (`#d1a349`), ink text, `16px 36px` padding, size variant `.large` at `18px 44px`; hover lightens to `#e5b95f` with a 2px lift (`translateY(-2px)`)
- **Secondary:** transparent background, 1px ink-soft border, ink-soft text, `14px 28px` padding, 6px radius; hover fills with ink-soft background
- **Floating/pill (e.g. enable-location):** brick background, white border/text, full pill radius, warm shadow, hover shifts to gold with a slight scale

### Hint Box (signature component)
The system's most distinctive pattern: a dashed gold-bordered box on a cream-deep background holding italic serif hint text, with an uppercase mono label above it and an optional mono "tip" line below. Reads deliberately like a handwritten clue card rather than a standard UI alert/callout. An "extra hint" variant swaps the background to a slightly deeper tone (`#f0e0d0`) and solidifies the border, signaling it cost the user points to reveal.

### Cards / Containers
- **Corner Style:** 12px (tour card, points-visual card), 14px (highlight-carousel video frame)
- **Background:** cream (primary card) or cream-deep (secondary/nested cards, hint boxes, route options)
- **Shadow Strategy:** see Elevation & Depth — large soft shadow at rest for primary cards only
- **Border:** solid 2px gold on cards that function as a structural choice to make (points-visual card, route options), none on plain content cards

### Route Option (signature component)
A full-width, left-aligned selectable card with a solid 2px gold border and cream-deep background: a serif title in brick, a mono description in ink-soft, and a mono meta line in brick. Hover lifts 1px and deepens the background — built for a binary choice moment (e.g. picking the short vs. full route).

### Navigation
Dark ink background, cream text and links, gold for the logo tagline and the active/CTA link (`.nav-cta`, filled gold pill). Hover reduces link opacity rather than changing color. On the tour app's topbar, the same ink background carries a progress bar (cream-15%-opacity track, gold fill) instead of links. Mobile (≤768px) hides secondary nav links but always keeps the language toggle visible.

## Do's and Don'ts

### Do:
- **Do** keep gold reserved for active/earned/interactive states (The Earned Gold Rule) — don't let it become a default decoration.
- **Do** use the dashed-gold-border hint-box treatment for any "found clue" or handwritten-feeling content; use solid gold borders for structural chrome instead.
- **Do** keep shadows warm-brown-tinted (`rgba(43, 36, 28, …)`) and reserved for genuinely floating/fixed elements (The Flat-Until-Floating Rule).
- **Do** pair Instrument Serif only with single moments of emphasis (titles, taglines, numerals) and keep IBM Plex Mono for all running copy and UI chrome (The Serif-Says-It-Once Rule).

### Don't:
- **Don't** introduce cool/neutral-gray shadows or cold blues/grays anywhere in the system — every surface stays in the cream/ink/brick/gold family.
- **Don't** add shadows to cards or buttons at rest; depth is earned by floating, not by default.
- **Don't** use Instrument Serif for body paragraphs, navigation, or buttons — it is a title/emphasis face only.
- **Don't** sharpen corners below the established radius scale (4/8/12/14px) or introduce a boxy, hard-edged component — the system is deliberately soft and tactile, never clinical.
