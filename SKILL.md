---
name: wetherell-stark-brand
description: Brand guidelines for Wetherell ✦ Stark, a luxury real estate team in Sun Valley and Ketchum, Idaho (brokered by RE/MAX Sun Valley). Covers logos, colors, fonts, layout, tables, brand voice and writing. Use whenever creating or writing anything for Wetherell ✦ Stark (PDFs, flyers, listing sheets, reports, social posts, presentations, email, letters, signage, web pages), or whenever the user asks for "our brand," "our colors," "our fonts," or the Wetherell ✦ Stark look.
metadata:
  version: "1.3.0"
---

# Wetherell ✦ Stark Brand Guide

## Before you start

### 1. Check for updates

Once per conversation, before making anything, fetch:
`https://raw.githubusercontent.com/maxfronek/wetherell-stark-brand/main/SKILL.md`

Compare its `metadata.version` with the version at the top of this file.

- **Newer version online:** use the online brand rules for this task, and tell the user once that an update is available at https://github.com/maxfronek/wetherell-stark-brand/releases/latest (download `wetherell-stark-brand.zip` and reinstall the skill).
- **Same version, or the fetch fails:** continue with this file. Don't interrupt the user about it.

### 2. Check that the brand fonts are installed

Once per conversation, before making anything visual, check the user's computer for **Bagdoll Display**, **Switzer** and **Sweet Sans Pro**.

- **macOS:** `system_profiler SPFontsDataType | grep -iE "Family: (Bagdoll|Switzer|Sweet Sans)" | sort -u`
- **Windows (PowerShell):** `Get-ChildItem "$env:WINDIR\Fonts","$env:LOCALAPPDATA\Microsoft\Windows\Fonts" | Where-Object Name -match "bagdoll|switzer|sweet.?sans"`
- **Linux:** `fc-list | grep -iE "bagdoll|switzer|sweet ?sans"`
- **Claude on the web or in a cloud sandbox:** these commands only see the sandbox, so ask the user whether the fonts are installed.

**If any are missing, stop and prompt the user to install them.** Name the missing fonts, link to each source (see §3), and explain how: open the font file and click Install, then restart any open design apps. Offer to continue with the fallbacks if they'd rather not install now. Never switch to a fallback without saying so.

If you're rendering somewhere that can't see the user's fonts, ask them to upload the font files so they can be embedded.

---


Wetherell ✦ Stark is a Sun Valley / Ketchum real estate team. The brand is **quiet luxury rooted in the Wood River Valley**: warm, editorial, confident, and local, like a good mountain-town magazine. Generous space, deep navy, warm off-white paper, and one refined accent of gold.

Apply every rule below to any branded output. When a rule can't be met (missing font, unknown format), say so and use the listed fallback rather than improvising.

---

## 1. Logo

**Never type the name "Wetherell ✦ Stark" in a font as a stand-in for the logo.** Always place an official logo file. If the logo files aren't available in the current context, ask the user to provide them.

### Lockups

| Lockup | File stem | Use for |
|---|---|---|
| **Primary** | `WS__primary__{color}` | Default. Covers, flyer headers, letterhead, signage, end slides. |
| **Monogram** | `WS__monogram__{color}` | Small or square spaces: social avatars, favicons, page footers, watermarks, back covers. |
| **Stamp** | `WS__stamp__{color}` | Accent / seal: corner marks, "Featured by," stickers, closing gifts, packaging. Never the only brand mark on a piece. |

Each lockup comes in four colors: `blue`, `white`, `taupe`, `black`. Formats: **SVG** in `logos/SVG/` (preferred for print and anything scalable) and **WebP** in `logos/WebP/` (web/screens). Example: `logos/SVG/WS__primary__blue.svg`.

### Which color on which background

| Background | Logo color |
|---|---|
| Cloud (warm off-white), white, light photography | `blue` |
| Navy, dark photography | `white` (or `taupe` for a softer, tonal look) |
| Single-color / fax / newsprint / engraving | `black` |

### Rules

- **Clear space:** keep empty space around the logo at least equal to the height of the "W" in the monogram on all sides.
- **Minimum size:** Primary 1.25 in / 120 px wide. Monogram 0.375 in / 32 px. Stamp 0.75 in / 64 px. (Proposed; confirm with designer.) Small document footers may go below these.
- Don't stretch, recolor (outside the four approved colors), outline, add shadows, rotate, or place over busy image areas without a scrim.
- Don't recreate, re-typeset, or rearrange any part of the logo.

### Brokerage co-branding (RE/MAX Sun Valley)

Wetherell ✦ Stark is brokered by **RE/MAX Sun Valley**. Marketing that advertises property or services must include the brokerage. Use the official RE/MAX Sun Valley files only, in `logos/remax-sun-valley/` (`RMSV-Color`, `RMSV-B` black, `RMSV-W` white; SVG and PNG). Place it smaller than the Wetherell ✦ Stark logo, typically in the footer, separated by clear space or a hairline divider. Never merge the two logos into one lockup. Follow RE/MAX's own brand rules for its mark.

---

## 2. Color

### Core palette

| Name | Role | HEX | RGB | CMYK (approx.) |
|---|---|---|---|---|
| **Rich Navy** | Primary brand color, headlines, brand surfaces. Never document body copy | `#20315F` | 32 49 95 | 66 48 0 63 |
| **Cloud** | Primary background / "paper" | `#F2EEE7` | 242 238 231 | 0 2 5 5 |
| **Taupe** | Hairlines, dividers, soft accents, text on navy | `#CCCAC0` | 204 202 192 | 0 1 6 20 |
| **Gold** | Accent: highlights, rules, icons, hover | `#B29261` | 178 146 97 | 0 18 46 30 |
| **Deep Gold** | Gold for *text* on light backgrounds | `#7F6439` | 127 100 57 | 0 21 55 50 |
| White | Cards, panels on Cloud | `#FFFFFF` | 255 255 255 | 0 0 0 0 |

CMYK values are mathematical conversions. **Request a printed proof and have the printer match to the HEX/swatch** before any large run. If a Pantone match is needed, ask the designer.

### Supporting tints (use sparingly)

| Name | HEX | Use |
|---|---|---|
| Navy 800 (deepest) | `#19264B` | Buttons, darkest accents |
| Navy 700 | `#1B2A52` | Navy hover/pressed states |
| Navy 400 | `#4163C0` | Links on hover, charts on dark |
| Navy 50 | `#D4DBF1` | Very light navy wash, callout backgrounds |
| Grey 600 (primary grey) | `#404040` | Document body copy, table header rows |
| Grey 500 (secondary grey) | `#616161` | Supporting text, captions, footers |

### Functional colors (tables and data only)

| Name | HEX | Use |
|---|---|---|
| Highlight green | `#E3F3E8` | Background of highlighted rows and callout rows |
| Highlight green text | `#1B5E37` | Text on highlight green |
| Faded tan | `#F9F7F3` | Alternating table rows (Cloud at 50% on white) |

### Proportion

Roughly **60% Cloud, 30% Navy, 7% Taupe, 3% Gold.** Gold is jewelry: a thin rule, an icon, one highlighted word or number. Never large gold fields, never gold gradients.

### Approved text/background pairings

| Text | On | Contrast | OK for |
|---|---|---|---|
| Grey 600 | White / Cloud | 8.9 : 1+ | Body copy |
| Grey 500 | White / Cloud | 5.3 : 1+ | Supporting text |
| Navy | Cloud / White | 10.9 : 1+ | Headlines, short display text |
| Cloud | Navy | 10.9 : 1 | Everything |
| Taupe | Navy | 7.7 : 1 | Everything (softer secondary text) |
| Deep Gold | Cloud / White | 4.5 : 1+ | Labels, eyebrows, small accents |
| Gold | Navy | 4.3 : 1 | Large text only (18 pt+), numbers, icons |
| Gold or Taupe | Cloud | < 2.5 : 1 | **Decorative only, never text** |

---

## 3. Typography

Three typefaces, each with one job.

| Role | Typeface | Character | Use for |
|---|---|---|---|
| **Display** | **Bagdoll Display** (Regular) | Elegant, editorial | Headlines, property names, big numbers, pull quotes |
| **Body** | **Switzer** (variable; Light–Bold) | Clean, neutral sans | Body copy, descriptions, captions, UI |
| **Label** | **Sweet Sans Pro** (Regular) | Engraved, refined caps | Labels, spec rows, status tags, buttons, small headers. ALL CAPS |

The star font is included in `fonts/Star/` (open license). The three brand fonts are **not included** in the public download. Look for them in `fonts/` or installed on the computer; otherwise ask the user to supply them, or use the fallbacks below.

- **Bagdoll Display:** https://befonts.com/bagdoll-display-font.html
- **Switzer:** https://www.fontshare.com/fonts/switzer
- **Sweet Sans Pro:** commercial font from MVB Fonts; needs a license.

### Setting rules

- **No italics, anywhere.** For emphasis use Switzer Semibold. This includes captions, quotes, disclaimers, sources and notes.
- **Bagdoll Display:** tight tracking (−2% to −3%), line height 0.95–1.15. Sentence case. Never fake-bold or italicize it. Big and confident; minimum ~18 pt.
- **Switzer:** tracking +1%, line height 150% of the font size for body, weight Medium (500) for body text, Semibold (600) for emphasis. Keep lines to ~65 characters.
- **Sweet Sans Pro:** ALL CAPS, wide tracking (+10% / "widest"), single lines only, never paragraphs. Its numerals run small; size up ~1 pt when mixing with other fonts.

### Type scale

| Style | Font | Print (pt) | Screen (px) | Line height | Tracking |
|---|---|---|---|---|---|
| Hero / Cover | Bagdoll | 60–96 | 72–128 | 0.92 | −3% |
| H1 | Bagdoll | 36 | 48 | 1.1 | −2% |
| H2 | Bagdoll | 27 | 36 | 1.15 | −2% |
| H3 | Bagdoll | 18 | 24 | 1.25 | −1% |
| H4 | Sweet Sans (caps) | 14 | 20 | 1.3 | +10% |
| H5 | Sweet Sans (caps) | 12 | 18 | 1.4 | +10% |
| Label / Status / Spec | Sweet Sans (caps) | 8–9 | 12 | 1.3 | +10% |
| Body | Switzer 500 | 10–11 | 16–18 | 1.5 | +1% |
| Caption / Fine print | Switzer 500 | 7–8 | 12 | 1.4 | +1% |
| Pull quote | Bagdoll | 18–22 | 24–30 | 1.375 | −1% |
| Document footer | Switzer 500; page number in Sweet Sans caps | 6–6.5 | 12 | 1.5 | +1% (Sweet Sans +10%) |

**Minimum size:** nothing below 7 pt in print or 12 px on screen. Document footers are the one exception, down to 6 pt.

### Fallbacks (when brand fonts can't be installed, e.g. Canva, Google Docs, Word on another machine)

| Brand font | Fallback | Notes |
|---|---|---|
| Bagdoll Display | Georgia | Website's own fallback. (Confirm a closer Google/Canva match with designer.) |
| Switzer | Inter → system sans | |
| Sweet Sans Pro | Switzer in ALL CAPS, +10% tracking | Keep the caps + wide tracking; that's what carries the look. |

Upload brand fonts to Canva Brand Kit / Adobe Fonts where possible instead of falling back.

### Eyebrows (small caps labels above headlines)

**Default: no eyebrow.** A headline in Bagdoll stands on its own. An eyebrow is a working label, not decoration. Add one only when it tells the reader something the headline doesn't and helps them scan, sort, or act.

**Use an eyebrow for:**

- **Listing status:** `JUST LISTED`, `UNDER CONTRACT`, `SOLD`, `PRICE IMPROVED`, `OPEN HOUSE · SAT 12–3`.
- **Location on listing cards** when the headline is a property name: `KETCHUM · WARM SPRINGS`.
- **Information-dense pieces** where readers jump between sections: listing sheets, market reports, buyer/seller guides, multi-page packets. Section labels such as `FEATURES`, `SPECS`, `SCHOOLS`, `Q3 MARKET UPDATE` help navigation.
- **Repeating grids** (several listing or article cards together). Here, use it on every card or on none.
- **Data labels** above figures (`PRICE`, `SQ FT`, `ACRES`). These work as field labels, not headline decoration.

**Don't use an eyebrow:**

- Above every headline, or on every section of a simple piece.
- When it repeats or paraphrases the headline, or says nothing (`WELCOME`, `ABOUT US`, `OUR STORY`, `INTRODUCING`, `DISCOVER`).
- On covers, hero headlines, title slides, ads, postcard fronts, letterhead, or brand/lifestyle social posts. Let the headline and image carry these.
- Stacked: never two labels above one headline, and never an eyebrow plus a subheadline that say the same thing.

**Limits:** at most one eyebrow per section. A single-page flyer gets at most one, and only for status. Same style everywhere: Sweet Sans caps, +10% tracking, Deep Gold or Grey on light, Taupe on Navy.

**Test:** delete the eyebrow. If the reader loses nothing, leave it out.

---

## 4. Layout & Graphic Elements

- **Space is the luxury.** Generous margins (print: min 0.5 in, prefer 0.75 in; social: ~8% of canvas width). When in doubt, remove an element.
- **Alignment:** left-aligned text by default. Center only short cover/hero lockups.
- **Grid:** 12-column for letter/A4; simple 2-column for flyers; single column for social.
- **Hairlines:** 0.5–1 pt Taupe rules as dividers. Gold rules only as a single accent (e.g., one short rule beside a price or section break).
- **Corners:** subtle, 6 px / ~0.08 in radius for cards and buttons, 0 for photos in editorial layouts. When nesting rounded shapes, outer radius = inner radius + padding.
- **Buttons / CTAs:** Navy fill with Cloud Sweet Sans caps label, or Navy outline. Arrows (→ ↗) may follow CTA labels.
- **Icons:** thin line icons (1.5–2 pt stroke), Navy or Gold. No filled, cartoon, or emoji icons.
- **No:** gradients, drop shadows on text, glows, bevels, stock "luxury" clip art, more than one accent color.

### Multi-page documents

For reports, market analyses, proposals, guides and packets:

- **Paper:** white page, so tables and faded tan rows stay clean.
- **Body copy:** Grey 600 or Grey 500 at 150% line height. Never brand blue. Headlines stay navy.
- **Let sections breathe.** Each section should own its area. Leave about 0.5 in above a subsection heading and 0.2 in between a heading, its copy and its table. Adding a page is better than crowding one.
- **Never start a new section at the end of a page.** Start it at the top of the next page. A section may start partway down a page only if all of it fits there.
- **Subheads can cross pages.** Let subsections flow on from one page to the next within a section. Don't force each one onto a new page.
- **Never leave a subhead at the very end of a page.** At least 2 paragraphs (or 2 list items) must show after it on the same page. If they don't fit, move the subhead to the next page.
- **Don't split a table across pages** unless it's longer than a full page. If it must split, repeat the header row.

**Footers**

- Keep text small (6 to 6.5 pt), in Grey 500.
- Mix in Sweet Sans caps for small details such as the page number (`PAGE 3`) and document name.
- Keep logos small, about 0.3 in tall, with at least 0.15 in of space between them and any divider line.

### Tables

- **Container:** rounded corners (about 6 pt) with a thin light grey border. Corners clip the header and last row.
- **No brand colors** in tables, apart from the faded tan rows. No navy or gold fills or text.
- **Header row:** Grey 600 background, white Sweet Sans in small all caps (6.5 to 7 pt, +10% tracking). Where space is tight, shorten the label so it stays on one line.
- **Rows:** alternate white and faded tan (`#F9F7F3`).
- **Numbers align right**, with their headers: prices, square feet, days, percentages. Text aligns left. Use tabular figures so digits line up.
- **Highlighted rows** use highlight green (`#E3F3E8`) with dark green text.
- **Callout rows** (recommended price, adjusted value, totals that matter) can sit outside the table as their own rounded green row. Keep the gap close, about 4 to 6 pt, and keep the columns lined up with the table above.

### Numbered steps

For next steps, timelines and how-to lists in documents:

- Give each step its own very light grey panel (`#F7F7F7`) with rounded corners (about 6 pt, matching tables) and a small gap (about 4 pt) between panels.
- Set the number in Bagdoll Display, about 20 pt, in brand blue at 67% opacity, vertically centered in the panel.
- Start each step with a short Switzer Semibold phrase, then the detail in regular body copy.

---

## 5. Photography

- Real Wood River Valley: mountains, rivers, aspen, light through windows, architecture, interiors with natural light.
- Warm, natural color; golden-hour and soft overcast over harsh midday. No heavy filters or HDR.
- Let images run large (full-bleed or edge-to-edge panels) with type on Cloud or Navy beside them, rather than crowding text over the photo.
- If text must sit on a photo, use a Navy scrim (navy at 40–60% opacity) and white/Cloud type with the `white` logo.
- Agent portraits: natural light, relaxed, consistent crop and background across the team.

---

## 6. Brand Voice & Writing

**This is the starting point for all language and copy**, including headlines, documents, captions, emails and listing descriptions.

**Persona:** conversational, educational, friendly, optimistic, energetic, trustworthy.

### How the voice should feel

- Like a trusted advisor talking with a homeowner over coffee
- Clear and informative, so sellers finish feeling confident about their pricing, preparation, and marketing
- Optimistic and energetic about showcasing a Sun Valley, Idaho property at its best
- Thoughtful, with insight behind every opinion on value and strategy
- Direct and confident when sharing a market view or pricing recommendation
- Warm and approachable, with a light touch of humor

### How we write

Wetherell ✦ Stark writes in everyday, simple words with flowing, relaxed sentences that read the way a person actually talks. Content speaks first to sellers and owners of second homes, vacation properties, and luxury homes, and also welcomes first-time and second-market buyers. Ideas are explained in plain language, and stories usually follow a client journey from listing conversation to closing, with the lesson woven in naturally.

As full-time agents who answer the phone when someone calls, Wetherell ✦ Stark leads as an accessible, dependable local expert who makes selling a home in Sun Valley feel clear, well marketed, and well supported.

Never invent a client story, quote or result. Use real ones the user provides.

### Avoid

- Industry jargon and insider terms
- Hard-sell language, pressure, or manufactured urgency
- Formal, stiff, or overly polished phrasing
- Long blocks of dense statistics without a story or plain explanation
- Calls to action that push readers to book a call
- Em dashes
- Hook headlines and contrasting "it's not X, it's Y" constructions that sound AI-generated

**The overall feeling:** Trusted advisor. Plain talk. Real client stories. Always a phone call away.

### Writing the name

- Always put the four-pointed star between the names: **Wetherell ✦ Stark**. **Never a plus sign**, and never "&" or "and".
- Bagdoll Display, Switzer and Sweet Sans Pro don't include ✦, so borrow it from the bundled star font: `fonts/Star/BrandStar-Regular.ttf` (or `.woff2`). Set only the star in it, at about 72% of the text size and raised slightly so it sits centered.
- If that font can't be used, any installed font that includes ✦ works, such as Zapf Dingbats, Arial Unicode MS or Noto Sans Symbols 2. Regular Arial, Helvetica and Inter don't include it.
- Only where no star is possible at all, use a bullet point: **Wetherell•Stark**.
- The typed name is for running text only. It never replaces the logo.

### Details

- Phone numbers use dots: 208.555.0100.
- Use local names: the valley, Sun Valley, Ketchum, Wood River Valley.

---

## 7. Compliance (real estate advertising)

Every advertisement for property or services must include (confirm specifics with the managing broker):

- Brokerage name: **RE/MAX Sun Valley** (logo or text, legible).
- Agent license number(s) where required (format: `License No. 12345`).
- Equal Housing Opportunity logo/statement on property ads.
- MLS-sourced listing data and photos: follow MLS attribution and usage rules; credit the listing brokerage when the listing isn't yours.
- "Information deemed reliable but not guaranteed" style disclaimer on listing sheets with specs and prices.

Place these in a consistent footer band: Switzer 6–7 pt, Grey or Taupe-on-Navy.

---

## 8. Format Recipes

| Piece | Size | Recipe |
|---|---|---|
| **Listing flyer** | 8.5 × 11 in, 0.125 in bleed | Full-width hero photo top ~55%. Below on Cloud: status eyebrow only if there is a status (e.g. "JUST LISTED") → Bagdoll property name → price in Bagdoll → spec row in Sweet Sans caps (BEDS · BATHS · SQ FT · ACRES) separated by Taupe dots → 2–3 sentence Switzer description → 2–3 small photos → footer band with agent, Primary logo (blue), RE/MAX Sun Valley, compliance. |
| **Listing sheet (2-page)** | Letter | Page 1 as flyer; page 2 features list in two columns, floor plan or map, agent block. |
| **Postcard** | 6 × 9 in | Front: full-bleed photo + Bagdoll headline on scrim (no eyebrow) + white monogram. Back: Cloud, message left, address block right, compliance footer. |
| **Instagram post** | 1080 × 1350 px (4:5) | Photo-led. Optional Cloud or Navy band at bottom with a Bagdoll headline. Status eyebrow only on listing posts (Just Listed, Sold, Open House). Monogram small in a corner. |
| **Instagram story / Reel cover** | 1080 × 1920 px | Keep text inside the center 1080 × 1420 safe zone. |
| **LinkedIn / Facebook post** | 1200 × 627 px | Split layout: photo left, Navy panel right with Cloud type. |
| **Presentation** | 16:9 | Cover: Navy with white Primary logo. Content slides: Cloud background, Bagdoll title, Switzer body. Section labels only in long data-heavy decks. One idea per slide. Close with Monogram + contact. |
| **Report / market analysis** | Letter | White page, 0.75 in margins. Primary logo (blue) and Bagdoll title on page 1. Follow the multi-page document, footer and table rules in §4. |
| **Letterhead** | Letter | Primary logo (blue) top-left, 0.75 in margins, Switzer 10.5 pt body in Grey 600, Taupe hairline above footer with contact + RE/MAX Sun Valley. |
| **Email signature** | ~600 px | Name in Switzer Semibold, title + phone in Switzer, Monogram (blue) 48 px, RE/MAX Sun Valley + license line. Images hosted, never attached. |

---

## 9. Tokens for HTML / code-generated output

Paste this when building a PDF, flyer, or page from HTML/CSS:

```css
@font-face { font-family: "Bagdoll Display"; src: local("Bagdoll Display"), local("BagdollDisplay-Regular"), url("fonts/Bagdoll/bagdolldisplay-regular.woff2") format("woff2"); }
@font-face { font-family: "Switzer"; src: url("fonts/Switzer/Switzer-Variable.woff2") format("woff2"); font-weight: 100 900; }
@font-face { font-family: "Sweet Sans Pro"; src: local("Sweet Sans Pro"), local("SweetSansPro-Regular"), url("fonts/Sweet Sans/sweet-sans-pro-regular.woff2") format("woff2"); }
@font-face { font-family: "Brand Star"; src: url("fonts/Star/BrandStar-Regular.woff2") format("woff2"); }

:root {
  /* Core */
  --color-navy:      #20315F;
  --color-navy-800:  #19264B;
  --color-navy-700:  #1B2A52;
  --color-navy-400:  #4163C0;
  --color-navy-50:   #D4DBF1;
  --color-cloud:     #F2EEE7;
  --color-taupe:     #CCCAC0;
  --color-gold:      #B29261;
  --color-gold-deep: #7F6439;
  --color-grey-600:  #404040;
  --color-grey-500:  #616161;
  --color-grey-100:  #E0E0E0;
  --color-tan-faded: #F9F7F3;
  --color-green-50:  #E3F3E8;
  --color-green-800: #1B5E37;
  --color-white:     #FFFFFF;

  --font-display: "Bagdoll Display", Georgia, serif;
  --font-body:    "Switzer", Inter, system-ui, sans-serif;
  --font-label:   "Sweet Sans Pro", "Switzer", sans-serif;

  --radius-sm: 0.375rem;

  /* Semantic */
  --theme-surface-page:   var(--color-cloud);
  --theme-surface-card:   var(--color-white);
  --theme-surface-brand:  var(--color-navy);
  --theme-content-heading:   var(--color-navy);
  --theme-content-primary:   var(--color-grey-600);
  --theme-content-secondary: var(--color-grey-500);
  --theme-content-accent:    var(--color-gold-deep);
  --theme-content-on-brand:  var(--color-cloud);
  --theme-content-on-brand-muted: color-mix(in srgb, var(--color-cloud) 60%, transparent);
  --theme-line-default:   var(--color-taupe);
  --theme-line-accent:    var(--color-gold);
  --theme-base-primary:   var(--color-navy-800);
}

* { font-style: normal !important; }  /* no italics */
body     { background: var(--theme-surface-page); color: var(--theme-content-primary);
           font: 500 1rem/1.5 var(--font-body); letter-spacing: 0.01em; }
h1, h2, h3 { color: var(--theme-content-heading); font-family: var(--font-display); font-weight: 400; letter-spacing: -0.02em; line-height: 1.1; }
/* Use only per the eyebrow rules in §3 */
.eyebrow { font-family: var(--font-label); text-transform: uppercase; letter-spacing: 0.1em;
           font-size: 0.75rem; color: var(--theme-content-accent); }
hr       { border: 0; border-top: 1px solid var(--theme-line-default); }

/* Wetherell <span class="star">✦</span> Stark */
.star { font-family: "Brand Star"; font-size: 0.72em; line-height: 0; letter-spacing: 0; position: relative; top: -0.1em; }

/* Documents */
.document { background: var(--color-white); }
/* Keep sections whole where they fit; subsections flow across pages */
.document h2 { break-before: page; }
h2, h3    { break-after: avoid; }
h3 + p, h3 + ul > li:first-child { break-after: avoid; }  /* 2+ paragraphs after a subhead */
tr, .table-wrap, .callout-row { break-inside: avoid; }

/* Numbered steps */
ol.steps { list-style: none; padding: 0; counter-reset: step; }
ol.steps li { position: relative; background: #F7F7F7; border-radius: 6pt; padding: 7pt 8pt 7pt 35pt; margin-bottom: 4pt; break-inside: avoid; }
ol.steps li::before { counter-increment: step; content: counter(step); position: absolute; left: 0; top: 50%; width: 35pt;
                      transform: translateY(-50%); text-align: center; font: 400 20pt/1 var(--font-display); color: rgb(32 49 95 / 0.67); }

/* Tables */
.table-wrap { border: 1px solid var(--color-grey-100); border-radius: 6pt; overflow: hidden; }
table    { width: 100%; border-collapse: collapse; font-variant-numeric: tabular-nums; }
th       { background: var(--color-grey-600); color: var(--color-white); text-align: left;
           font: 400 6.75pt/1.3 var(--font-label); text-transform: uppercase; letter-spacing: 0.1em; }
th, td   { padding: 6pt 8pt; }
tbody tr:nth-child(even) { background: var(--color-tan-faded); }
.num     { text-align: right; white-space: nowrap; }
tbody tr.highlight, .callout-row { background: var(--color-green-50); color: var(--color-green-800); font-weight: 600; }
.callout-row { margin-top: 5pt; border-radius: 6pt; }
```

For PDFs rendered from HTML, set `@page { size: letter; margin: 0.75in; }` and embed fonts so they travel with the file.

---

## 10. Pre-flight checklist

Before delivering anything branded, confirm:

- [ ] Brand fonts checked, and the user prompted to install any that are missing
- [ ] Official logo file used (not typed text), correct color for background, clear space respected
- [ ] No italics
- [ ] Name written Wetherell ✦ Stark, using the bundled star font; never with a plus sign
- [ ] Document body copy is grey, at 150% line height
- [ ] No section starts at the end of a page; every subhead has at least 2 paragraphs after it on its page; sections have room
- [ ] Tables: rounded, grey header in Sweet Sans caps, faded tan rows, numbers right-aligned, green highlights only
- [ ] Only palette colors; gold used as a small accent only
- [ ] Display = Bagdoll, body = Switzer, labels = Sweet Sans caps (or listed fallbacks)
- [ ] Eyebrows only where they earn it (status, location, data-dense sections), not over every headline
- [ ] No text below 7 pt / 12 px (footers 6 pt); all text pairs meet the contrast table
- [ ] Generous margins; nothing crowded
- [ ] RE/MAX Sun Valley, license numbers, and Equal Housing included where required
- [ ] Copy follows the brand voice in §6: plain, warm, confident, no jargon, no pressure, no em dashes
- [ ] Print pieces: bleed added, CMYK proof requested

---

## Files in this skill

```
SKILL.md                     this guide
logos/SVG/                   WS primary, monogram, stamp × blue/white/taupe/black
logos/WebP/                  same, for screens
logos/remax-sun-valley/      RE/MAX Sun Valley color/black/white (SVG + PNG)
fonts/Star/                  star symbol for the typed name (open license)
fonts/                       add your own copies of the brand fonts here (see §3)
```

Open items to confirm with the designer: logo minimum sizes and clear-space measurement, Pantone matches, closer Bagdoll substitute for Canva/Docs, official tagline, and photography library location.
