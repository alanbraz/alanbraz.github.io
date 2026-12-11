---
name: alan.ia.br
description: Speaker site for Alan Braz, agentic AI keynotes, workshops and mentoring. Brazil first, bilingual PT/EN.
colors:
  # Values are Tailwind v4's own OKLCH palette (the project's source of truth); comments name the Tailwind step to use in className.
  research-blue: "oklch(54.6% 0.245 262.881)"          # blue-600
  research-blue-bright: "oklch(62.3% 0.214 259.815)"   # blue-500
  research-blue-glow: "oklch(70.7% 0.165 254.624)"     # blue-400
  research-blue-deep: "oklch(48.8% 0.243 264.376)"     # blue-700
  research-blue-wash: "oklch(93.2% 0.032 255.585)"     # blue-100
  production-teal: "oklch(51.1% 0.096 186.391)"        # teal-700
  production-teal-deep: "oklch(43.7% 0.078 188.216)"   # teal-800
  production-teal-light: "oklch(85.5% 0.138 181.071)"  # teal-300
  live-green: "oklch(72.3% 0.219 149.579)"             # green-500
  award-gold: "oklch(85.2% 0.199 91.936)"              # yellow-400
  surface: "#ffffff"                                   # white
  paper: "oklch(98.4% 0.003 247.858)"                  # slate-50
  mist: "oklch(96.8% 0.007 247.896)"                   # slate-100
  hairline: "oklch(92.9% 0.013 255.508)"               # slate-200
  quiet-ink: "oklch(44.6% 0.043 257.281)"              # slate-600
  muted-ink: "oklch(37.2% 0.044 257.287)"              # slate-700
  body-ink: "oklch(27.9% 0.041 260.031)"               # slate-800
  ink: "oklch(20.8% 0.042 265.755)"                    # slate-900
  night-body: "oklch(86.9% 0.022 252.894)"             # slate-300
  night-line: "oklch(37.2% 0.044 257.287)"             # slate-700
  night-surface: "oklch(27.9% 0.041 260.031)"          # slate-800
  night-panel: "oklch(20.8% 0.042 265.755)"            # slate-900
  night: "oklch(12.9% 0.042 264.695)"                  # slate-950
typography:
  display:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "3rem"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.025em"
  tagline:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 500
    lineHeight: 1.333
  headline-banner:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 700
    lineHeight: 1.25
  headline:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.333
  stage-name:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.333
  title:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.4
  title-sm:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 700
    lineHeight: 1.556
  body-lead:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.625
  body:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.625
  button:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 600
    lineHeight: 1.375
  label:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 700
    lineHeight: 1.333
    letterSpacing: "0.05em"
rounded:
  lg: "0.5rem"
  xl: "0.75rem"
  2xl: "1rem"
  3xl: "1.5rem"
  full: "9999px"
spacing:
  "2": "0.5rem"
  "3": "0.75rem"
  "4": "1rem"
  "6": "1.5rem"
  "8": "2rem"
  "12": "3rem"
  "20": "5rem"
components:
  button-agent:
    backgroundColor: "{colors.research-blue}"
    textColor: "{colors.surface}"
    typography: "{typography.button}"
    rounded: "{rounded.2xl}"
    padding: "16px 24px"
    width: "100%"
  button-booking:
    backgroundColor: "{colors.production-teal}"
    textColor: "{colors.surface}"
    typography: "{typography.button}"
    rounded: "{rounded.2xl}"
    padding: "16px 24px"
    width: "100%"
  button-banner:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.production-teal-deep}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
  button-platform:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
  button-social:
    backgroundColor: "{colors.mist}"
    textColor: "{colors.muted-ink}"
    rounded: "{rounded.full}"
    padding: "12px"
    size: "44px"
  button-social-hover:
    backgroundColor: "{colors.research-blue-wash}"
  chip-tag:
    backgroundColor: "{colors.mist}"
    textColor: "{colors.muted-ink}"
    rounded: "{rounded.full}"
    padding: "4px 12px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.2xl}"
    padding: "24px"
  card-night:
    backgroundColor: "{colors.night-surface}"
    textColor: "{colors.night-body}"
  panel-eminence:
    backgroundColor: "{colors.night-panel}"
    textColor: "{colors.surface}"
    rounded: "{rounded.3xl}"
    padding: "32px"
  panel-stages:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.quiet-ink}"
    typography: "{typography.stage-name}"
    rounded: "{rounded.3xl}"
    padding: "32px"
  section-icon:
    backgroundColor: "{colors.research-blue-wash}"
    textColor: "{colors.research-blue}"
    rounded: "{rounded.lg}"
    padding: "8px"
  badge-availability:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "12px"
  nav:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body-ink}"
    height: "64px"
---

# Design System: alan.ia.br

## Overview

**Creative North Star: "The Speaker's Dossier"**

The site is a speaker's press kit that has to win in one scroll. An event organizer or corporate buyer lands, sees Alan on stage, reads the credentials, finds the talk meant for their room, and books. It is ordered like a dossier: a factual hero, a wall of stages, two talks, honors, a career timeline, a booking banner. Every block is proof, and the reader can scan it in the order a buyer actually checks things.

The mood is energetic, bold and modern, and the energy comes from structure, not ornament: a large stage photo, extra-bold display weight, the blue-to-teal signature, and surfaces that lift when you reach for them. Density is moderate. One 64rem column, wide 80px gaps between sections, compact cards with small text inside them. Light and dark themes both ship and follow the visitor's system setting; dark is the same system on a night ground, not a different look.

Confirmed rejections: orange-to-pink and purple-to-blue gradients were retired in the December 2026 polish pass and are not reused. Logos are never used for stages, clients or employers; names are set as type.

**Key Characteristics:**
- Stage photo plus two stacked buttons anchor the hero's left column: WhatsApp booking first, the AI agent second.
- Two brand hues with distinct jobs: Research Blue for proof and the AI agent, Production Teal for the live booking channel.
- One signature gradient, blue to teal, on two surfaces only: the wordmark and the booking banner.
- One system sans family; hierarchy comes from weight (500 to 800) and size.
- Flat at rest, lifts on hover: hairline borders and faint shadows that grow on interaction.
- Crisp, direct components: clear labels, pill and soft-rounded shapes, no ornament.

## Colors

A cool slate neutral system carrying two saturated brand hues, each with a single job.

The project writes colors as Tailwind v4 utilities (`bg-blue-600`, `text-slate-800`); the frontmatter names each Tailwind step in a comment. Most tokens pair with a dark-theme counterpart, listed with each role below.

### Primary
- **Research Blue** (`blue-600`): the credentials voice. The tagline under the name, company names in the timeline, the "Ask my AI agent" button, section-icon glyphs, stat-tile icons and their top rules, the focus ring, and the start of the wordmark gradient. Dark theme swaps text uses to **Research Blue Glow** (`blue-400`) and the agent button to **Research Blue Bright** (`blue-500`).
- **Research Blue Bright** (`blue-500`): hover borders on cards, timeline dots, the dark-theme agent button and stat rules.
- **Research Blue Deep** (`blue-700`): the start of the booking banner gradient, and the skip-link text.
- **Research Blue Wash** (`blue-100`): the rounded chip behind section-header icons and the hover fill of social icon buttons. Dark theme uses `blue-900` at 30% opacity.

### Secondary
- **Production Teal** (`teal-700`): the live booking channel. The WhatsApp button background in both themes, the end of the booking banner gradient, and "Listen now" links in the PT feed. White text on it measures 5.4:1.
- **Production Teal Deep** (`teal-800`): the label and WhatsApp mark on the banner's white button.
- **Production Teal Light** (`teal-300` in dark, `teal-500` in light): the end stop of the wordmark gradient only; `teal-400` carries teal text in dark mode.

### Tertiary
- **Live Green** (`green-500`): only the pulsing availability dot on the hero photo.
- **Award Gold** (`yellow-400`): only the award icon on the Technical Eminence panel.
- **Icon accents:** icons inside media and teaching cards carry a per-type accent (pink for podcasts, red for video, blue for radio, orange or teal for courses), and platform icons carry their platform's own color (Spotify green, YouTube red). These stay on icons; they never become surface or text colors.

### Neutral
- **Surface** (white): cards, nav (at 80% with blur), platform pills, the banner button. Dark: **Night Surface** (`slate-800`).
- **Paper** (`slate-50`): the light page ground and the stages panel. Dark page: **Night** (`slate-950`).
- **Mist** (`slate-100`): tag chips, social icon buttons, the footer band, card borders. Dark: `slate-700` for chips and card borders, `slate-800` for social buttons, `slate-900` for the footer.
- **Hairline** (`slate-200`): panel borders, nav bottom rule, the timeline rail. Dark: **Night Line** (`slate-700`) and `slate-800`.
- **Ink** (`slate-900`): headings and the name. Dark: white.
- **Body Ink** (`slate-800`): running text. Dark: **Night Body** (`slate-300`).
- **Muted Ink** (`slate-700`) and **Quiet Ink** (`slate-600`): secondary text, dates, chip labels, stage names, stat captions and uppercase labels. Dark: `slate-300` / `slate-400`.
- **Night Panel** (`slate-900`): the Technical Eminence panel, which stays dark in both themes and gives the page its one deliberate contrast block.

### Named Rules
**The Two-Channel Rule.** Research Blue means proof and the AI agent; Production Teal means "talk to Alan now" (WhatsApp, booking). A new booking action is teal; a new credential or link is blue. Never swap them.

**The One Gradient Rule.** Blue to teal, left to right, is the only gradient, and it appears in exactly three places. The wordmark runs Research Blue to a lighter teal, the hero photo's glow halos it, and the booking banner runs Research Blue Deep to Production Teal, dark enough that its white text holds 5.4:1 end to end. Nothing else gets a gradient: stat tiles carry a flat Research Blue top rule, and the PT podcast card is a plain surface.

## Typography

**Display Font:** system sans (`ui-sans-serif, system-ui, sans-serif`)
**Body Font:** the same family

**Character:** one neutral sans pushed hard on weight. Extra-bold for the name, bold for every heading, medium for the blue tagline, regular for reading. The voice is a confident speaker's, not a magazine's.

### Hierarchy
- **Display** (800, 3rem from 768px up and 2.25rem below, line-height 1, tracking -0.025em): the name "Alan Braz", once per page.
- **Tagline** (500, 1.5rem from 768px up and 1.25rem below, Research Blue): the one-line role under the name.
- **Headline Banner** (700, 2.25rem from 768px up and 1.875rem below, line-height 1.25, white): the booking banner question.
- **Headline** (700, 1.5rem): section titles beside their icon chip, and the Eminence panel title.
- **Stage Name** (700, 1.5rem from 768px up and 1.25rem below, Quiet Ink): the typeset names in Stages & Classrooms.
- **Title** (700, 1.25rem): talk-card titles. **Title Small** (700, 1.125rem): timeline roles, podcast episode titles. The featured-video title uses the Headline size.
- **Body Lead** (400, 1.125rem, line-height 1.625): the hero bio paragraph, measure capped at 42rem.
- **Body** (400, 0.875rem, line-height 1.625): card descriptions and timeline text, capped at 42rem.
- **Button** (600, 0.875rem): labels on the hero CTAs and platform pills.
- **Label** (700, 0.75rem, tracking 0.05em, uppercase, Quiet Ink): talk audiences and media types. Stat captions and Eminence org/year lines use the same size and case at regular weight. A stat that needs a qualifier (the h-index on citations) adds it on its own line below the caption in 0.75rem medium sentence case, Research Blue Deep (`blue-700`, dark `blue-300`), never wrapping, so the qualifier never breaks inside a parenthesis; the stages panel title uses 1.125rem with a wider 0.1em.

### Named Rules
**The One Family Rule.** One sans family carries the whole site. Hierarchy comes from weight steps (500, 600, 700, 800) and size, never from a second decorative face or from gradient-filled headings (the wordmark is the single exception, under the One Gradient Rule).

**The Stage Names Rule.** Stages, schools and employers are set as bold type, never as logos. This keeps the wall honest and keeps IBM and other institutions as credentials, not branding.

## Layout

A single centered column, 64rem wide with 16px side gutters (24px from 640px up), 48px top and bottom padding, and **80px between sections**. The sticky nav is 64px tall.

- **Hero** (from 768px up): two columns with a 64px gap. The left third holds the 3:4 stage photo with the availability badge overhanging its bottom-right corner, then the two booking buttons stacked full-width. The right column holds name, tagline, bio, a four-up stat row and the social icon row. Below 768px everything stacks and centers: photo, buttons, then text.
- **Grids:** talks, media items, the Eminence/podcast (or video) pair and teaching cards are two columns from 768px up, one column below. Stats are two columns below 640px and four from 640px up.
- **Timeline:** capped at 48rem, left rail with dots.
- **Spacing rhythm** (4px base): 8 and 12px inside groups, 16 and 24px between cards and inside them, 32px inside panels, 48px inside the booking banner on desktop, 80px between sections.

**The Dossier Column Rule.** All content lives in the one 64rem column. Only the nav and footer bands span the viewport; the booking banner and panels are contained rounded blocks inside the column.

## Elevation & Depth

Flat at rest, lifted on interaction. Resting surfaces sit on a hairline border with a faint shadow; reaching for something grows its shadow, shifts its border to Research Blue, or nudges it up 2px. Depth beyond that comes from tone: the Night Panel block, the paper stages panel, and the photo's blurred blue-to-teal glow.

### Shadow Vocabulary
- **Resting** (`0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)`): cards, stat tiles, platform pills.
- **Hover** (`0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)`): cards and platform pills on hover.
- **Raised** (`0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)`): hero CTAs on hover, the banner button, the availability badge.
- **Stage** (`0 25px 50px -12px rgb(0 0 0 / 0.25)`): the hero photo only.

### Named Rules
**The Lift-on-Interaction Rule.** Shadows grow only in response to hover or focus, or on the few elements that must read as the top of the page (hero photo, availability badge, banner button). Nothing new gets a heavy resting shadow.

## Shapes

Soft-rounded rectangles and pills, nested by size: the larger the container, the larger the radius.

- **Pill** (9999px): tag chips, social icon buttons, platform pills, the banner button.
- **Panel** (1.5rem): the big blocks (stages panel, Eminence panel, podcast/video card, booking banner).
- **Card** (1rem): talk, teaching and episode cards, hero CTAs, the video thumbnail.
- **Tile** (0.75rem): the photo frame, gallery photos, stat tiles, media cards, episode thumbnails, icon tiles inside cards.
- **Chip** (0.5rem): the section-header icon chip and the availability badge.

Borders are 1px hairlines. The only accent lines are the 2px timeline rail and the 2px rules beside Eminence items, which sit on unrounded list items, never down the side of a rounded card.

## Components

Crisp and direct: every component states its action in plain words, keeps one shape, and answers hover with a lift rather than a costume change.

### Buttons
- **Shape:** soft-rounded (1rem) for the hero CTAs; pill (9999px) everywhere else.
- **Booking button (primary):** Production Teal, white Button-type label, the WhatsApp mark at 32px, 16px by 24px padding, full width of the photo column. It comes first, and its label always names both offers ("Book a talk or mentoring on WhatsApp").
- **Agent button:** the same build in Research Blue with a 32px bot icon, directly under the booking button.
- **Hover / Focus:** hero CTAs lift 2px and take the Raised shadow over 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`). Every focusable element gets one ring from `input.css`: 3px solid Research Blue (`blue-400` in dark), offset 3px. On the booking banner the ring turns white.
- **Banner button:** white pill, Production Teal Deep bold label with the WhatsApp mark, 16px by 32px, Raised shadow; on hover it scales to 105% on a `teal-50` fill. Under it, "Prefer email?" with an underlined white email link that opens a subject in the visitor's language.
- **Platform pills:** Mist pill (`slate-700` in dark), semibold 0.875rem label with the platform icon in its own color, 8px by 16px, Resting shadow; hover lifts 2px to the Hover shadow.
- **Social icon buttons:** 44px Mist circles with a 20px icon; hover fills Research Blue Wash and scales to 110%. Each carries a label and tooltip. Web links open a new tab; email and the resume PDF open in place.

### Chips
- **Tag chips:** Mist pill, Muted Ink 0.75rem medium text, 4px by 12px. Static descriptors under talk and teaching cards, never interactive.

### Cards / Containers
- **Corner Style:** 1rem for cards, 1.5rem for panels.
- **Background:** Surface (Night Surface in dark); the stages panel uses Paper; the Eminence panel is Night Panel in both themes.
- **Shadow Strategy:** Resting shadow; hover goes to the Hover shadow and the border turns Research Blue Bright.
- **Border:** 1px Mist (Night Line in dark).
- **Internal Padding:** 24px for cards, 32px for panels.

### Navigation
- **Style:** sticky 64px bar, white at 80% with a 12px backdrop blur (Night at 80% in dark), 1px Hairline bottom rule. The left side is the `alan.ia.br` wordmark, a home link (bold 1.25rem, tight tracking, the wordmark gradient as text fill, lighter stops in dark). The right side is a globe icon with the current language code (EN / PT) in a 44px-tall target; its accessible name is the action ("Ver em português" / "View in English"). A skip link to the content appears on the first Tab. No other nav items.

### Section Header
A Research Blue Wash chip (8px padding, 0.5rem radius) holding a 24px Research Blue icon, then the Headline. Used on every titled section except the stages panel and the booking banner.

### Stage Photo & Availability Badge (signature)
The 3:4 stage photo in a 0.75rem frame with the Stage shadow, haloed by a blurred blue-to-teal glow at 25% opacity that rises to 50% on hover over 1s, while the photo zooms to 105% over 700ms. A white badge (0.5rem, Raised shadow, bold 0.75rem text; Night Surface in dark) overhangs its bottom-right corner: a pulsing Live Green dot and "Available for talks & workshops".

### Featured Video Card
English only. A flat card with a 16:9 YouTube thumbnail (1rem radius), a 64px white play disk with a red play glyph that scales to 110% on hover, then a 1.5rem bold title, a Quiet Ink meta line, Body text, and a "Watch on YouTube" pill on Mist. Clicking the thumbnail swaps in the privacy-enhanced YouTube player; nothing loads from YouTube until then.

### Stage Gallery (signature)
"On Stage" sits between the hero and the stages panel, in both languages: real photos right before the typeset stage names they prove. In PT the section is titled "No Palco e nos Estúdios" and opens with one featured studio episode above the mosaic: a Surface card (Panel radius, 24px padding, 16px padding below 640px) with the click-to-load player taking three of five columns and the title, meta line, description and "Ver no YouTube" pill in the other two, stacked below 768px. The poster is a real frame from the episode, stored next to the gallery photos with its origin embedded, and the YouTube iframe (youtube-nocookie) loads only after a click. EN has no featured episode, because the episode is in Portuguese. From 768px up it is a four-column mosaic with 11rem rows (13rem from 1024px up) and 16px gaps, and it always fills a full 4x3 grid with no holes. A 2x2 lead photo and two 1x2 tall slots fill the top two rows; two 2x1 wide shots fill the bottom row. A landscape photo may fill a tall slot with a crop focus on the face. Below 768px it becomes a horizontal scroll-snap strip that runs to the screen edges (landscape tiles 84vw wide, portraits 62vw), so the photos don't push the talks down the page. Adding or removing a photo means re-balancing the grid, not leaving a gap. Tiles use the 0.75rem Tile radius and crop with `object-cover`, with a per-photo focus point where needed. Hover zooms the photo to 105% over 700ms, only when the visitor allows motion.

Captions are a Night chip at 80% (`slate-950`, 0.5rem radius) in the bottom-left corner: the event in white semibold 0.875rem, then "Photo: <name>" in `slate-300` 0.75rem. They appear only when the event is verified, and the credit only when it comes from the original file's metadata. An uncaptioned photo is fine; an invented caption is not. Web copies live in `src/assets/gallery/` as `-sm` (800px long edge) and `-lg` (up to 1600px) JPEGs, served with `srcset` and each origin embedded in the file. Full-resolution originals stay in the gitignored `src/assets/photos/`.

### Booking Banner
The closing block, and the page's second WhatsApp entry point: Research Blue Deep to Production Teal on a 1.5rem panel, 32px padding (48px from 768px up), no texture or overlay. A white Headline Banner question and `blue-50` body, with the banner button and email fallback at right on desktop, stacked and centered below 768px. It has no label above the question.

### Experience Timeline
12px Research Blue Bright dots on a 2px Hairline rail. Each entry: Title Small role, a dot separator, the company in Research Blue medium, a Muted Ink date line, Body description.

## Do's and Don'ts

### Do:
- **Do** give every new booking action Production Teal and every new credential or link Research Blue (the Two-Channel Rule).
- **Do** use flat color for new surfaces; the blue-to-teal gradient is reserved for the wordmark, the photo glow and the booking banner.
- **Do** keep resting surfaces on a 1px hairline with the Resting shadow, and let hover add the lift.
- **Do** build hierarchy with the one sans family at weights 500 to 800.
- **Do** set stage, school and employer names as bold type in the stages panel, and prove them with real event photos in the stage gallery, captioned only with verified events and credited photographers.
- **Do** ship every component in both themes, pairing each light token with its dark counterpart from the Colors section.
- **Do** keep text at 4.5:1 or better. On light surfaces muted text goes no lighter than Quiet Ink (`slate-600`); any new gradient behind text must hold 4.5:1 at its lightest stop.

### Don't:
- **Don't** bring back orange-to-pink or purple gradients, or a blurred color blob as decoration.
- **Don't** use logos for stages, clients or employers, and never an IBM logo.
- **Don't** turn icon accent or platform colors into surface or text colors.
- **Don't** introduce a second typeface or gradient-filled headings.
- **Don't** add heavy resting shadows; the Stage shadow belongs to the hero photo alone.
- **Don't** add full-bleed content sections; only the nav and footer bands span the viewport.
- **Don't** use `slate-400` or `slate-500` for small text on white or Paper.
