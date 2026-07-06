## Design Spec: The LE HVAC

### 1. Brand character & positioning

This is a one-truck-and-a-phone operation, not a franchise. The whole design should read like the business actually is: somebody picks up when you call, and somebody shows up with tools. No stock-photo account managers, no "solutions," no chat bots.

The name itself — "The LE HVAC" — reads like a family name, not a marketing name (San Jose has one of the largest Vietnamese-American populations in the country, and family-named trade businesses are common here). Lean into that instead of smoothing it into something generic like "Bay Area Comfort Systems." Don't invent a backstory about the owner or years in business — just don't sand off the personal name in favor of corporate-speak.

**One-line positioning:** *A San Jose HVAC guy who answers his own phone.*

Everything — copy, color, type, layout — should support "direct, fast, no upsell, verifiable" over "polished, corporate, aspirational."

---

### 2. Color palette

Skip the industry-default cool-blue/red-flame gradient every HVAC template uses. Go for a **workwear/toolbox palette** — it feels like a service van, not a SaaS product.

| Role | Color | Hex | Notes |
|---|---|---|---|
| Background (base) | Paper white | `#F4EEE3` | Warm off-white, like invoice/work-order paper, not clinical white |
| Primary text / headers | Charcoal navy | `#1B222C` | Near-black work-jacket navy, high contrast on paper bg |
| Accent / CTA (the ONE loud color) | Burnt copper-orange | `#D9622B` | Oxidized copper pipe / safety-cone orange — used only for phone number, buttons, links |
| Secondary accent (hover/active states) | Deep rust | `#A64B2A` | Darker shade of the accent for pressed/hover states |
| Supporting neutral | Galvanized steel gray | `#8A8F98` | Dividers, secondary text, icons |
| Success/verified (Yelp star callout) | Muted gold | `#C9962C` | Used only near the real Yelp rating, not decorative |

Rule of one accent color: orange is reserved almost entirely for things you can tap or call. If everything is orange, nothing is.

---

### 3. Typography

**Headlines:** `Barlow Condensed` (weight 700–900). Condensed and blocky — reads like van door lettering or a hand-stenciled sign, and it's efficient on narrow mobile screens where most of this traffic lives.

**Body copy:** `Inter` or `Public Sans`, regular/medium weight. Plain, highly legible, no personality contest with the headlines — this is the "just tell me what I need to know" font.

**Phone number treatment:** set the number in `IBM Plex Mono` at a noticeably larger size than surrounding text. A monospace numeral for the phone number gives it a "dispatch radio readout" feel and visually separates it from decorative headline type — it should look like data you can act on, not a design flourish.

---

### 4. Page sections (single-page, in order)

**1. Sticky header**
Small wordmark ("THE LE HVAC") left-aligned, phone number right-aligned on desktop. On mobile, the header collapses to just the wordmark — the number lives in the sticky bottom bar instead (see layout notes). Rationale: never make someone scroll to find the number.

**2. Hero**
Headline something like *"AC down? We can get to it."* — no fake urgency claims ("24/7!" "same day guaranteed!") unless the owner confirms that's actually true. Subhead states the real service area. One big tap-to-call button. Background: a real photo of hands-on HVAC work (see image direction below), not a smiling stock technician giving a thumbs-up.

**3. What we do**
Plain grid, no icon-cliché flourishes: Heating · Air Conditioning · Installation · Repair · Maintenance. Rationale: this is a "tell me you do the thing I need" scan, not a place for persuasive copy.

**4. Service area**
Simple list/band: San Jose, Milpitas, Sunnyvale, Palo Alto, Mountain View, Santa Clara. Rationale: local SEO plus immediate self-qualification ("are they even in my area?") — this answers it in one glance without a form.

**5. Real proof — Yelp**
Embed the actual Yelp review widget/badge (5.0 stars, 3 reviews) linking out to the live Yelp page, rather than typing out review quotes as testimonial cards. With only 3 reviews, presenting them as a self-authored "testimonials" section would look staged; linking to the verifiable source is more credible with less content, and it's honest about being a small, newer-to-the-web operation.

**6. Who you're calling**
Short, honest paragraph — written from real input the owner provides (license number, how long they've operated, whether it's really one person or a small crew). Do not fabricate "10+ years serving the Bay Area" or team-size claims. If that copy isn't available yet, mark this section with a placeholder in the build (`[owner to provide 2–3 sentences]`) rather than inventing filler.

**7. Contact / closing CTA**
Repeat the number in large monospace type, plus a "call or text" line — small operators typically resolve faster over phone/text than through a contact form, and it matches the direct tone. A contact form can exist below this as a secondary, non-primary option for non-urgent requests.

**8. Footer**
Service area list again (SEO), contractor license number if available (California requires a C-20 license number for HVAC contractors — get the real number from the client, don't fabricate one), links to Yelp and Facebook, phone number once more.

---

### 5. Layout & responsive notes

- **Mobile-first build target:** design at 375px width first. This audience is searching "AC repair near me" on a phone in a hot house, often on bad signal — keep the page light (2–3 real photos total, no video backgrounds, no heavy JS/parallax).
- **Sticky bottom call bar (mobile only):** persistent full-width bar pinned to the bottom of the viewport with a single large `tel:` button (min 48px tap target, thumb-reachable). This is the single most important interaction on the page.
- **Sticky top header (desktop):** phone number stays visible in the nav bar as the user scrolls; no bottom bar needed at wider viewports.
- **Max width:** body copy/text blocks capped around 680px for readability; hero image and service-area band can run full-bleed edge to edge.
- **Grid breakpoints:** services list stacks single-column under 640px, moves to a 2–3 column grid at 640px+, and can go wider (up to 5 across) at 1024px+.
- **Use `tel:` links everywhere the number appears** — header, hero, footer, sticky bar — no exceptions.
- **No animation for animation's sake.** Fast, static, utilitarian — matches the blue-collar tone and keeps load time low.

---

### 6. Image direction (Unsplash search categories)

Look for photography that feels like a real trade job, not a corporate stock shoot:
- "hvac technician repair" / "air conditioner repair" — hands on a unit, tools visible, work gloves
- "rooftop hvac unit" / "condenser unit outdoor" — the actual equipment, unglamorous
- "tools flat lay wrench gauge" — for a texture/divider section, evokes a toolbox
- "residential house exterior suburban California" — for the service-area section, should look like actual South Bay tract housing, not a generic McMansion
- **Avoid:** hard-hat handshake photos, diverse-team-in-an-office stock shots, anything with a laptop or hard-hat-and-blueprints "contractor meeting" vibe — none of that matches a one-person-or-small-crew operation.

---

### 7. Content rules (no invented content)

- No testimonial quotes are to be written or paraphrased — only the real, linked Yelp badge (5.0★, 3 reviews) is used as social proof.
- No stats ("10+ years," "500+ jobs completed," "24/7 emergency service") unless the owner confirms them — mark unconfirmed claims as placeholders in the build rather than filling them with plausible-sounding numbers.
- License number, hours of operation, and same-day/emergency service claims must come from the client directly.

---

### 8. What actually differentiates this business

Not the services (every HVAC company repairs AC and installs furnaces) — the differentiation is entirely in **who's on the other end of the call**. A small, named, local operation serving the exact center of Silicon Valley, competing against big-brand chains (ARS, One Hour) that route you through a call center. The design should sell that gap directly: real phone number front and center, real (if sparse) reviews you can verify yourself, no chatbot/quote-form funnel, no corporate gloss — just "call this number, a person answers, they come fix it."
