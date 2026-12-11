# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, weighted equally:

- **Event organizers**: conference curators and track chairs (TDC-style events) looking for a keynote or workshop speaker for their program.
- **Corporate buyers**: CTOs, innovation and L&D leads booking in-company workshops or executive briefings for their teams or boards.

The two featured talks split along the same line inside those audiences: a technical talk for architects and engineering leaders, and an executive talk for leaders and business owners. A visitor from either room has to find the talk meant for them quickly.

## Product Purpose

alan.ia.br is Alan Braz's personal site, and its job is getting him booked as a speaker on agentic AI: keynotes, hands-on workshops and executive briefings. Mentoring is a confirmed side offering: secondary to speaking, but named next to it in the booking CTA.

**Success is a WhatsApp message that opens a booking conversation.** The hero WhatsApp button (`whatsappUrl(lang)` in `src/App.jsx`) opens a chat with a prefilled message in the visitor's language. The same WhatsApp link closes the page in the booking banner. Email (`alan@podcast.ia.br`) is a quiet text fallback under that button ("Prefer email?"), and the AI-agent chat at `https://chat.braz.ia.br/` is the second hero button.

## Positioning

Alan has built and evaluated multi-agent systems since 2017, before "agentic AI" was a category. He holds patents in multi-agent coordination, hierarchical model deployment, and black-box evaluation of agents, and today designs agentic systems that run in production. The claim a neighboring speaker can't truthfully copy: *anyone can demo an agent; few can prove it works, know why it fails, or what it costs at scale*. The talks are grounded in patents and real production systems, not slides.

## Operating Context

- **Brazil first.** Portuguese is the primary market and language, and most bookings come from Brazil. English exists for international credibility and the occasional global event.
- Language is set by `?lang=en|pt` (shareable links). Without it, a browser with any Portuguese locale, or a device in a Brazilian time zone, gets PT, and everyone else gets EN. No IP geolocation is used. `index.html` ships PT metadata (`lang="pt-BR"`, `og:locale` pt_BR), so link previews on WhatsApp and LinkedIn are in Portuguese. hreflang alternates point to `?lang=pt` and `?lang=en`, and the app syncs `<html lang>`, title, description and canonical to the chosen language.
- **Portuguese-language content stays in the PT version.** The PullreCast podcast and most talks and appearances are in Portuguese, so the media list, teaching (Alura, Maratona IA), the podcast card, the live episode feed, and the Spotify and Instagram (@pullrecast) links show only in PT. This is deliberate, not a gap to close.
- The PT "No Palco e nos Estúdios" section opens with a featured PullreCast studio episode: *LinkedIn na Era da IA*, EP#149 on Tem Tempo para Pergunta?, recorded live at TDC (Sep 2026, youtube.com/watch?v=w_e-6UTIeTU). It is PT-only because the episode is in Portuguese.
- English shows English-language proof only. Today that is one videocast: *Technology and Friends* episode 915, "How Gen AI Changes the Way We Work" (Aug 2026), embedded in place of the podcast card. New English-language recordings join the English version; Portuguese ones don't.
- The offer is three speaking formats (keynote, hands-on workshop, executive briefing) plus mentoring as a side offering.

## Capabilities and Constraints

- Static site on GitHub Pages; React 19 + Vite, Tailwind v4 compiled to `output.css`, lucide-react icons. No backend.
- Domains: `alanbraz.com.br` is the canonical technical URL; `alan.ia.br` is the public brand (both in `public/CNAME`).
- The podcast feed is fetched client-side through the rss2json proxy and hides itself when the fetch fails.
- Dark mode follows the system preference only; the manual toggle is commented out.
- The AI-agent chat at `https://chat.braz.ia.br/?model=alan-braz` is a separate product, linked from this site but not part of this codebase.

## Brand Commitments

- **Brand name: alan.ia.br**, used as the wordmark. "Alan Braz" is the person; `alanbraz.com.br` is not shown as the brand.
- **IBM stays minimal.** Alan is positioned independently. IBM is named only where a credential needs it (a role, an award, a patent's origin), never with IBM logos, and nothing may imply IBM sponsors or endorses the talks. New copy should not add IBM framing.
- **Voice, as established in the shipped copy:** direct, hype-free, production-grounded and a little contrarian ("not slides", "the evaluation problem nobody demos", "where agents waste money"). Plain language for executives, precise terms for engineers.
- PullreCast is Alan's co-hosted podcast and part of his public identity.

## Evidence on Hand

In the repository:

- Credentials and numbers in `src/App.jsx`: 150+ talks and workshops, 13 patents, 16 publications, 550+ citations (h-index 13), building multi-agent systems since 2017, Master's in Computer Science (UNICAMP), 2.5 years at IBM Research HQ in New York.
- Patent, publication and citation numbers come from Google Scholar (checked 2026-12-11: 561 citations, h-index 13). Scholar lists 15 patent entries, but two are applications for inventions that were later granted, so the site counts 13. It lists 19 non-patent entries, which come to 16 once duplicates are merged. Recheck Scholar before raising any of these numbers.
- Stages and classrooms list, technical-eminence awards, the two featured talks, career timeline, media appearances (PT), Alura courses, Maratona IA.
- `src/assets/speaker.jpg` (the hero stage photo), and five event photos in `src/assets/gallery/` used by the On Stage gallery (TDC Future Porto Alegre, TDC São Paulo Summit 2025, TDC Business São Paulo 2024, Grou Sessions São Paulo, Cidade Empreende 2025). Alan removed the TDC Business 2023 photo from the gallery in Dec 2026. Sixteen full-resolution originals sit in `src/assets/photos/`, which is gitignored: they stay on Alan's machine and are not committed.
- `public/Alan_Braz_Resume_Staff_Agentic_Software_Engineer_US.pdf` (the linked full resume, in English), `public/alanbraz_full_resume.pdf` (previous resume, unlinked but kept for old links), `public/Granite-Mellea.pdf` (a slide deck, currently unlinked), `public/og-image.png`.

Available from Alan but not yet in the repo:

- Recorded talk videos (beyond the English videocast already embedded).
- Event names for the unused photos (the classroom with the purple mural, the dark close-ups from the Cidade Empreende shoot, the panel meetup), and photographer credits where the file metadata had none (TDC São Paulo Summit, Grou Sessions, Cidade Empreende).

Absent, and never to be fabricated: testimonials or organizer quotes, client or event logos, attendance numbers, fees or pricing.

## Product Principles

1. **Proof beats promise.** Every claim traces to a patent, paper, production system, recorded talk or real stage. The positioning *is* the evidence, so invented proof would undo it.
2. **Every path ends in WhatsApp.** The booking conversation is the only success metric; sections earn their place by moving a visitor toward it.
3. **Speak to both rooms.** Technical and executive buyers, event organizers and corporate buyers each recognize their talk and their format without reading everything.
4. **Brazil first, globally credible.** Portuguese is the complete, primary experience; English proves international standing with English-language proof only, and never mirrors Portuguese content an English visitor can't watch or hear.
5. **Alan's name, not his employer's.** The site sells an independent expert; institutions are credentials, not the brand.
