---
name: SMU-NLP
description: Station-sign design system for the website of the Natural Language Processing Lab at Sookmyung Women's University.
colors:
  ink: "#0a1a3f"
  navy: "#1e3f8f"
  sky: "#7f9cd9"
  ground: "#ffffff"
  mist: "#e7ecf6"
  wash: "#f4f6fb"
  text-2: "#36466b"
  text-3: "#56627f"
  on-ink-2: "#b9c7e8"
typography:
  display:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 15.3cqi, 7.5rem)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: "-0.035em"
    fontVariation: "'wdth' 112.5"
  headline:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 5vw, 3.75rem)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontVariation: "'wdth' 112.5"
  headline-contact:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 6vw, 4.5rem)"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: "-0.035em"
    fontVariation: "'wdth' 112.5"
  headline-section:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2rem, 4vw, 2.75rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.03em"
    fontVariation: "'wdth' 112.5"
  title:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.5rem, 2.6vw, 2rem)"
    fontWeight: 700
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 112.5"
  title-area:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.375rem, 2.1vw, 1.625rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 112.5"
  statement:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.25rem, 1.9vw, 1.5rem)"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "-0.015em"
    fontVariation: "'wdth' 112.5"
  title-year:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.75rem"
    fontWeight: 800
    letterSpacing: "-0.02em"
    fontFeature: "'tnum' 1"
    fontVariation: "'wdth' 112.5"
  title-name:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 112.5"
  title-sm:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: "-0.01em"
    fontVariation: "'wdth' 112.5"
  action:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 700
    fontVariation: "'wdth' 112.5"
  lead:
    fontFamily: "DM Sans, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
  body-lg:
    fontFamily: "DM Sans, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "DM Sans, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: "DM Sans, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.55
  meta:
    fontFamily: "DM Sans, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
  label-nav:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.06em"
    fontVariation: "'wdth' 112.5"
  label-band:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    letterSpacing: "0.04em"
    fontVariation: "'wdth' 112.5"
  data-venue:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "0.03em"
    fontVariation: "'wdth' 87.5"
  data-date:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 600
    letterSpacing: "0.06em"
    fontFeature: "'tnum' 1"
  data-chip:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    letterSpacing: "0.04em"
  data-pill:
    fontFamily: "Archivo, SUIT, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 600
    letterSpacing: "0.02em"
rounded:
  focus: "4px"
  badge: "4px"
  tag: "6px"
  button: "8px"
  box: "16px"
  portrait: "16px"
  pill: "999px"
  terminus: "50%"
spacing:
  track: "3px"
  nav-height: "84px"
  content-max: "1100px"
  measure: "34rem"
  section: "7rem"
  section-head: "2rem"
  box-gap: "1rem"
  box-min: "17rem"
  list-row: "1.25rem"
components:
  button-contact:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.button}"
    padding: "1rem 1.375rem"
  button-contact-icon:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.ground}"
    padding: "0 1.05rem"
  link-arrow:
    textColor: "{colors.navy}"
    typography: "{typography.action}"
  link-arrow-hover:
    textColor: "{colors.ink}"
  chip-link:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.navy}"
    typography: "{typography.data-chip}"
    rounded: "{rounded.tag}"
    padding: "0.2rem 0.6rem"
  chip-link-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
  pill-link:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.navy}"
    typography: "{typography.data-pill}"
    rounded: "{rounded.pill}"
    padding: "0.45rem 0.9rem"
  pill-link-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
  pill-link-card:
    padding: "0.35rem 0.75rem"
  badge-venue:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.data-venue}"
    rounded: "{rounded.badge}"
    padding: "0.15rem 0.45rem"
  badge-venue-journal:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.ground}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.label-nav}"
    padding: "0.6rem 1rem"
  nav-link-hover:
    textColor: "{colors.navy}"
  nav-link-active:
    textColor: "{colors.ink}"
  terminus:
    backgroundColor: "{colors.ground}"
    rounded: "{rounded.terminus}"
    size: "14px"
  card-area:
    backgroundColor: "{colors.wash}"
    textColor: "{colors.ink}"
    typography: "{typography.title-area}"
    rounded: "{rounded.box}"
    padding: "2rem"
  card-area-more:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.statement}"
    rounded: "{rounded.box}"
    padding: "2rem"
  portrait:
    backgroundColor: "{colors.wash}"
    rounded: "{rounded.portrait}"
  band:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.label-band}"
    padding: "0.85rem 0"
    height: "3.5rem"
  band-contact:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    padding: "5.5rem 0"
---

# Design System: SMU-NLP

## Overview

**Creative North Star: "The Station Sign"**

The site reads like a sign for a research lab. The lab's name stands at signage scale on a white ground, with the lab's speech-bubble logo printed faintly just left of its first letter, and a full-bleed ink band beneath it names the lab and the university. Navy does all the work: deep ink for text, fills and rules, royal navy for links and actions, and a light sky navy for hover marks. Nothing appears that a sign would not carry: no gradients, no glows, no elevation, and no photography outside the Members page.

Density is calm and puts wayfinding first. Wide Archivo headings, generous section spacing and hairline-ruled lists hold real papers, venues and dates. The research areas are six plain boxes: five named areas on a wash fill and an ink sixth that says the lab works across the whole of NLP. They list no papers, so they never go stale. The one device kept from the transit sign is the track: inner-page titles and publication years sit on a 3px ink rule that ends in a hollow terminus dot. Inner pages reuse the same parts: the text nav, a title on a track, and lists ruled in mist.

The system rejects the template academic homepage (bio paragraph, news table, publication dump) and the startup AI hero (gradient mesh, glowing network). Motion is one entrance on load, then the research boxes settle into place as they scroll into view; with reduced motion, the visitor sees the finished sign.

**Key Characteristics:**

- White ground and a navy-only palette; the two ink bands and the sixth research box are the only dark surfaces.
- Three voices from two families: wide Archivo signs, DM Sans reads, and Archivo at normal or condensed width files short codes.
- Research areas are boxes, not lists: wash panels in a three-column grid, title at the top and explanation settled at the bottom.
- Tracks are straight 3px ink rules, and the only drawn circle is the terminus at a track's end.
- Flat: the site layer draws no shadows at all.
- One exponential ease-out drives every transform, and all motion is off under reduced motion.

## Colors

A single navy family on white: one deep ink, one royal navy, one light sky, and a set of navy-tinted neutrals for rules, panels and secondary text.

### Primary

- **Station Ink** (#0a1a3f): body text, headings, the wordmark, every track rule and terminus ring, the current page's nav underline, both full-bleed bands, the sixth research box, the Contact button, conference venue badges, the hover fill of link chips and pills, the scroll-progress bar, back-to-top, and the text-selection highlight. 17:1 on white.

### Secondary

- **Royal Navy** (#1e3f8f): links, link chips and pill links, nav-link hover text, the hover colour of linked publication titles, the arrow cell of the Contact button, journal venue badges, the focus ring, and the faint logo behind the wordmark (painted at 0.11 opacity). 9.7:1 on white.

### Tertiary

- **Sky Line** (#7f9cd9): the hover underline under nav links, the arrow after linked publication titles, news-list markers, and the scrollbar thumb. It is for graphics only. At 2.7:1 on white it never carries text; anything set on sky is ink (6.2:1).

### Neutral

- **Ground White** (#ffffff): the only page background, the nav bar, the hollow fill of termini, and all text on ink.
- **Mist** (#e7ecf6): 1px hairlines between list rows, the nav's bottom border, the 1.5px borders of link chips and pills, the 1px border on member portraits, and the rule above the professor's education list.
- **Wash** (#f4f6fb): the fill of the five research boxes, the placeholder behind member portraits, and the faint panel that marks a publication reached by a deep link.
- **Slate Text** (#36466b): secondary reading text such as the hero intro, section introductions, page descriptions, authors, research-box details, news sub-items, and member roles and education. 9.4:1 on white, 8.7:1 on wash.
- **Meta Navy-Grey** (#56627f): meta text such as dates, periodicals, addresses, and the Korean half of member names. 6.1:1 on white.
- **Ink Haze** (#b9c7e8): secondary text on ink, namely the university line, the contact prompt, and the hover colour of the sixth box's link. 10:1 on ink.

Two one-off navies in the build are not tokens: a brighter royal (#2a52b0) fills the Contact button's arrow cell on hover, and the gem's arXiv badge colour (#4d6cb3) carries white text at 5.1:1.

### Named Rules

**The White Ground Rule.** The page is always white. Dark mode is disabled (`enable_darkmode: false`) because the theme's dark mode follows the visitor's OS setting and would break the white ground. It stays off until the lab approves a designed dark variant. The ink bands and the sixth research box are the only dark surfaces. Each one redefines `--global-text-color` to white locally, because the gem colours `p`, `div`, `span` and `li` from that variable.

**The Navy-Only Rule.** Every colour is a navy or a navy tint. A new state, box or badge takes a value from this family and never introduces a new hue.

**The Sky Marks, Ink Writes Rule.** Sky draws and marks but never writes. Never set text in sky on white; if text ever sits on sky, it is ink.

## Typography

**Display Font:** Archivo set wide, at 112.5% width (with Helvetica Neue, Arial, sans-serif)
**Body Font:** DM Sans (with Helvetica Neue, Arial, sans-serif)
**Label/Mono Font:** Archivo at normal width, condensed to 87.5% for venue codes (with Helvetica Neue, Arial, sans-serif)

**Character:** Wide Archivo at 700 to 800 with tight negative tracking is the signage voice for the wordmark, headings, nav and buttons; the extra width gives the lab's name the stance of a sign. DM Sans is the quiet reading voice beneath it. The same Archivo at normal width is the timetable voice for dates, link chips and pills, and condensed for venue codes, so signs and codes share one family. Both faces load in one Google Fonts request: Archivo across its full width (62 to 125) and weight (400 to 900) axes, and DM Sans 400 to 700 with optical sizing, plus a 400 italic.

### Hierarchy

- **Display** (800, fluid from 2.5rem to 7.5rem, 0.9, -0.035em): the SMU-NLP wordmark only, kept on one line. It is sized by the width of its own column, not by the viewport: 18.5 container-inline units from 1380px up, and 15.3 below, where the wordmark steps in to make room for the logo.
- **Headline** (800, fluid from 2.5rem to 3.75rem, 1, -0.03em): inner-page titles set on their track.
- **Headline Contact** (800, fluid from 2.5rem to 4.5rem, 0.95, -0.035em): the home page's closing "Contact us" only.
- **Headline Section** (800, fluid from 2rem to 2.75rem, 1.05, -0.03em): home section heads, "What we work on" and "Latest news".
- **Title** (700, fluid from 1.5rem to 2rem, -0.02em): Members group titles such as "Professor". The professor's name runs larger, fluid from 2rem to 2.75rem at a 1.1 line height.
- **Title Area** (700, fluid from 1.375rem to 1.625rem, 1.15, -0.02em): research box titles.
- **Statement** (700, fluid from 1.25rem to 1.5rem, 1.3, -0.015em): the sixth research box's one sentence, in white. It is the only sentence set in the display face.
- **Title Year** (800, 1.75rem, -0.02em, tabular figures): the year headings on the publication list.
- **Title Name** (700, 1.25rem, 1.25, -0.02em): student names on the Members grid, at 1.0625rem under 480px.
- **Title Small** (700, 1.0625rem, 1.4, -0.01em): publication titles and the Contact button label.
- **Action** (wide Archivo 700, 0.9375rem): the arrow links "All publications" and "All news".
- **Lead** (DM Sans 400, 1.0625rem, 1.65): the hero intro, in Slate Text. It drops to 1rem below 576px.
- **Body Large** (DM Sans 400, 1.125rem): section introductions, page descriptions and the contact prompt.
- **Body** (DM Sans 400, 1rem, 1.6): reading text and news items. Set at weight 500 in ink with a 1.5 line height, it gives each research box its one-sentence summary.
- **Body Small** (DM Sans 400, 0.9375rem, 1.55): the publication list and research-box details (1.6 line height, Slate Text). On the Members page the roles, addresses and education are set the same size in Archivo at normal width instead, so the profile matches the headings; the professor's role line runs a step larger, at 1.0625rem, and keeps "Sookmyung Women's University" on one line.
- **Meta** (DM Sans 400, 0.875rem): the periodical text on each venue line.
- **Label Nav** (wide Archivo 600, 0.9375rem, +0.06em, uppercase): nav links. The current page is set at 700. Between 576px and 767px labels tighten to 0.8125rem and +0.03em, and in the phone menu they grow to 1rem.
- **Label Band** (wide Archivo 600, 0.9375rem, +0.04em): text inside the hero band, at 0.875rem on phones.
- **Data Venue** (Archivo 700 at 87.5% width, 0.75rem, +0.03em): the abbreviation badge that leads each venue line.
- **Data Date** (Archivo 600, 0.8125rem, +0.06em, uppercase, tabular figures): news dates, at Archivo's normal width.
- **Data Chip** (Archivo 600, 0.75rem, +0.04em): publication link chips.
- **Data Pill** (Archivo 600, 0.8125rem, +0.02em): Members pill links, at 0.75rem on student cards.

Member names are written "English (한글)" and split in two: the English name takes the heading style, and the Korean part follows inline. Beside the professor's name it keeps the heading size at weight 500 in Slate Text; on student cards it drops to 0.9375rem, weight 400, in Meta Navy-Grey.

Korean glyphs never fall back to the system Gothic. Every stack names **SUIT** (self-hosted woff2 from `assets/fonts/SUIT-ttf/`, SIL OFL, weights 400 to 800) right after its Latin face, behind a Hangul-only `unicode-range`, so the files load only on pages that carry Korean text.

### Named Rules

**The Three Voices Rule.** Wide Archivo names and directs, DM Sans explains, and Archivo at normal or condensed width files short codes (venue abbreviations, dates, link chips and pills). Headings are wide Archivo, reading text is DM Sans, and short codes are always Archivo. Full citations stay in DM Sans. Korean text inside any of the three voices is set in SUIT.

**The Wide Display Rule.** Every rule that sets `var(--font-display)` also sets `font-stretch: var(--display-wdth)` (112.5%). Without it Archivo drops to its normal width and reads as the code voice instead of the sign.

**The 34rem Measure Rule.** Section introductions stop at 34rem. News text spans its column: the lab had the cap removed because it broke entries early. Research-box text is bounded by its box.

**The Signage Weight Rule.** Headings sit at 700 to 800 with negative tracking (-0.01em to -0.035em) and balanced wrapping. Uppercase is reserved for nav labels and dates.

## Layout

Content sits in a single column up to 1100px wide (the gem's Bootstrap container with 15px gutters) on white. The fixed nav is 84px tall and the body is padded to clear it. Anchor scrolling clears the nav by a further 1rem.

The home page runs in sequence. From 992px up it opens with a two-column sign: the wordmark column, then an intro column of up to 24rem, with a 4rem gap and the two columns centred on each other vertically, so the wordmark sits mid-height beside the intro. The wordmark column is a size container, so the wordmark scales with its column rather than the window. The full-bleed ink band comes next, followed by sections spaced at a fluid 4.5rem to 7rem. The research section opens closer, at 3.5rem to 4.5rem. Section heads sit 2rem above their content: the research head stacks its headline over a 34rem introduction, and the news head puts its headline and an arrow link on one baseline. The home page shows the five latest news items, then closes on the contact band.

Research areas fill a three-column grid with a 1rem gap. Each box is at least 17rem tall with fluid padding from 1.5rem to 2rem. The title sits at the top, and the summary and detail are pushed to the bottom, so the text in a row of boxes ends on one line.

Lists pair a gutter with content. A news row is an 8.5rem date column plus text, with a 2rem gap and 1.25rem vertical padding, and the text runs the full width of its column. A publication entry is one column: the title, then the authors, then the venue line led by its abbreviation badge (with a 0.625rem gap), and a second periodical line aligned under the first. Entries have 1.35rem vertical padding. Rows are separated by 1px mist hairlines.

The Members page stacks its groups at a fluid 4rem to 6rem, each under a group title with 2rem below it. The professor's block puts a portrait column of up to 17rem beside the details, with a fluid 2rem to 4rem gap. Students fill a portrait grid that auto-fills columns at least 13.5rem wide, with gaps of 2.5rem between rows and 1.5rem between columns.

Responsive behaviour:

- From 1380px up, the faint logo hangs into the page gutter and the S sits on the content edge. Below 1380px the gutter is too narrow, so the wordmark steps in 1.09em and the logo's outline sits on the content edge instead.
- Below 992px:
  - The sign stacks to one column, the intro is capped at 36rem, and the wordmark keeps 0.4em below it for the logo's tail.
  - The research grid drops to two columns.
- Below 768px:
  - The contact band collapses to one column.
  - The logo in the nav shrinks to 196 by 44px.
  - The professor's portrait moves above the details, still capped at 17rem.
- From 576px to 767px, nav labels tighten so all four fit beside the logo.
- Below 576px:
  - The nav collapses behind the hamburger into a plain list, and the bar is padded 16px at the sides.
  - The hero band stacks its two lines.
  - The research grid goes to one column, and boxes drop their minimum height.
  - News dates sit above their text.
- Below 480px, the student grid holds two columns with gaps of 2rem and 1rem.

### Named Rules

**The Full-Bleed Band Rule.** A band spans the viewport by combining `background-color` with `border-image: linear-gradient(c, c) fill 0 / 0 / 0 100vmax`. This paints one continuous fill with no seam and no horizontal scroll. The box-shadow bleed it replaced left a seam. The detector's cramped-padding finding on these bands is a recorded false positive: the text inset is the container gutter.

**The One Track Rule.** Where content meets its header, only one track shows. When the content opens on its own track, as the year headings and the news list do, the page header drops its track and terminus.

**The Bottom Line Rule.** In a research box the title holds the top and the summary and detail sink to the bottom, so boxes in a row share one bottom edge of text however long each title runs.

## Elevation & Depth

The system is flat. Depth is never expressed with shadow, and the site layer uses no `box-shadow` at all. Hierarchy comes from scale, weight, the value contrast of ink against white, the wash fill of the research boxes, and the ink bands. The nav bar is solid white with a 1px mist bottom border. It used to be translucent with a backdrop blur, which was dropped because scrolled content ghosted through it. Member portraits carry no shadow; a 1px mist border keeps the edge of white-backed photos.

### Named Rules

**The Flat Sign Rule.** Signs are printed, not lifted. There are no shadows, no blur and no translucent surfaces. The one faint element is the logo printed behind the wordmark at 0.11 opacity. State shows through colour, scale and line weight.

## Shapes

The system has three shape families. Circles are termini: a 14px ring with a 3px ink border and a white fill, centred on the right end of a page-header or year track. Soft rectangles are surfaces and tickets: research boxes and portraits have 16px corners, the Contact button 8px, publication link chips 6px, and venue badges and the focus ring 4px. Pills, fully rounded at 999px, are the labelled links on the Members page. Portraits are cropped to 4:5 and carry a 1px mist border.

Tracks are straight horizontal rules, 3px and ink. They run under inner-page titles, under year headings, across the top of the news list, under the current nav link, and along the scroll-progress bar.

**The Terminus Rule.** A drawn circle marks the end of a track. Apart from the gem's back-to-top button, nothing else the site draws is a circle; portraits are rounded 4:5 rectangles.

## Components

### Buttons

- **Shape:** soft tickets with 8px corners on the Contact button, 6px corners on link chips, and fully rounded pills on the Members page.
- **Primary (Contact button):** a two-part ticket and the site's signature action. An ink label cell ("Contact us", Title Small, padded 1rem by 1.375rem) is joined to a royal-navy arrow cell (padded 0 by 1.05rem) holding a down arrow, and the whole button is clipped to one shape. It sits in the hero and scrolls to the closing contact band, which shows the email address.
- **Hover / Focus:** the Contact button lifts 2px, its arrow cell brightens to a lighter royal, and the down arrow slides 3px down. Every control gets a 3px royal-navy focus outline with a 3px offset and a 4px radius. On ink surfaces the outline turns white.
- **Link chips:** the publication buttons that remain after the title takes the HTML or DOI link. They are white with a 1.5px mist border, navy Data Chip text and padding of 0.2rem by 0.6rem. On hover the fill and border turn ink and the text turns white.
- **Pill links:** the Members page's labelled links (Email, Homepage, LinkedIn, GitHub, Google Scholar). Each is a fully rounded pill with a 1.5px mist border, a small mark from the gem's icon fonts and a text label in navy Data Pill, padded 0.45rem by 0.9rem, or 0.35rem by 0.75rem at 0.75rem on student cards. On hover the fill and border turn ink and the text turns white.
- **Arrow links:** "All publications" and "All news" are set in Action type in royal navy, followed by the inline arrow. On hover the text darkens to ink and the arrow slides 3px. In the sixth research box the link is white and turns Ink Haze on hover.

### Chips

- **Style:** venue badges are small solid blocks of white condensed Archivo with 4px corners and padding of 0.15rem by 0.45rem. Each one leads its entry's venue line and never wraps.
- **State:** ink for conferences, royal navy for journals. They carry no interaction.

### Cards / Containers

- **Research boxes:** wash fill, 16px corners, no border, at least 17rem tall, padded 1.5rem to 2rem. The title in Title Area sits at the top; the summary (Body at 500 in ink) and the detail (Body Small in Slate Text) sit at the bottom. They carry no hover state, because nothing in them is interactive.
- **The sixth box:** the same shape filled with ink. A white Statement ("Beyond these five, we work across the whole of natural language processing.") sits at the top and a white "All publications" arrow link at the bottom.
- **Shadow Strategy:** none; see Elevation & Depth.
- Lists elsewhere are uncontained: rows sit on hairlines rather than in cards.

### Navigation

- **Text nav:** on the Members, Publications and News pages the lab logo sits at the left (223 by 50px, or 196 by 44px under 768px). The pages run along the right as plain uppercase links in Label Nav: About, Members, Publications, News. The bar is 84px tall, solid white, with a 1px mist bottom border.
- **States:** the current page is set at 700 with a 3px ink underline. Other links turn royal navy on hover while a 3px sky underline draws in from the left.
- **Mobile:** on phones the links collapse behind the gem's hamburger, drawn in ink, into a plain list of full-width rows at 1rem, with the underline under the label.
- The scroll-progress bar is a 3px ink track directly under the bar, and back-to-top is an ink circle. The home page shows no logo in the bar at all: its wordmark already names the lab, so the links (and the phone menu button) sit alone at the right.

### Hero Sign (signature)

- The SMU-NLP wordmark is set in Display inside its own size container, so it fills its column at every width and stays on one line.
- The lab's speech-bubble logo (`assets/img/icon/smu_nlp_icon_only.svg`) sits just left of the wordmark, its centre a quarter em left of the S, so the letters overlap only its right edge and never its snowflake. It is drawn as a mask painted royal navy at 0.11 opacity, 2.1em square and centred vertically on the letters. Its outline reaches 1.09em left of the S: from 1380px up that falls in the page gutter; below, the wordmark steps in by 1.09em so the outline sits on the content edge.
- The intro and the contact text are built from phrases that never split (`.lab-keep`, nowrap), so lines break only between phrases at every width.
- Beside the wordmark, the intro (Lead) sits above the Contact button.
- The entrance runs once on load:
  - The letters rise 0.3em and settle out of an 8px blur, starting at 80ms and staggered by 35ms.
  - From 0.25s, the faint logo fades in, turns from -8 degrees and grows from 0.8 scale to rest over 1.4s.
  - After 0.3s, the band wipes in from the left over 0.9s.
- Everything settles in about 1.7s, all on cubic-bezier(0.16, 1, 0.3, 1).

### Research Areas (signature)

- Five boxes, one per area, come from `_data/research.yml` (title, summary, detail), followed by the ink sixth box. The areas are not numbered, are all the same wash, and list no papers.
- On scroll, the page script sets `html.lab-motion` (only when IntersectionObserver exists and reduced motion is not requested). Each box starts 2rem low and settles to rest over 1s once it enters the viewport, staggered by its column in the three-column grid at 0, 90 and 180ms. Boxes are never hidden or faded.

### Publication Entry (signature)

- Each entry reads top to bottom: the title in Title Small; the authors in Slate Text, all set alike (it is a lab site, so no author is singled out); then the venue line, led by its abbreviation badge and followed by the periodical in Meta Navy-Grey.
- A small script in `_pages/publications.md` links each title to the entry's HTML link, falling back to its DOI, opening in a new tab. A linked title carries a small up-right arrow mask in sky; on hover the title turns royal navy and underlines, and the arrow turns royal navy and nudges 2px up and to the right.
- The script then folds the HTML and DOI buttons away, and a links row left empty collapses. Without the script, those buttons show as link chips under the entry. This is a script because the entry layout belongs to the gem and this repo's CI forbids a local `_layouts/` override.
- An entry reached by a deep link sits on a Wash panel.

### Bands

- **Hero band:** full-bleed ink, at least 3.5rem tall, set in Label Band. The lab name sits at the left in white and the university at the right in Ink Haze; on phones the two lines stack.
- **Contact band:** the home page's closing section and the target of the hero's Contact button. It is full-bleed ink with fluid padding from 3.5rem to 5.5rem, and it sets the large white "Contact us" headline beside a Body Large prompt in Ink Haze. The email address is set as plain text, deliberately not a link and with no arrow: large white wide Archivo, fluid from 1.25rem to 2rem, for visitors to copy.

### Track Header and Lists

- **Inner-page header:** the page title sits on a 3px ink track, with a terminus at its right end and 3rem of space above the content.
- **Publication list:** year headings (Title Year on a 3px ink track with a terminus) head each group of entries.
- **News list:** a 3px ink track runs across the top, followed by hairline-ruled rows of a Data Date and Body text. Sub-item markers are sky.

### Members

- **Professor:** a 4:5 portrait beside the name with the Korean name inline ("Hyeonseok Moon (문현석)"), the role in Slate Text with the title in ink, the address, the education lines as a plain list under a mist rule (0.9375rem at a 1.8 line height, the source's leading hyphens dropped), and pill links for Email, LinkedIn and Google Scholar. The profile text is Archivo at normal width.
- **Students:** a grid of 4:5 portraits, each with the name below it and then pill links. On hover the photo zooms gently to 1.035 over 0.6s inside its rounded frame.
- **Portraits:** 16px corners, a 1px mist border, a wash fill behind the image, cropped to cover. They carry no shadow.

### Icons

- The site draws its own icons as inline SVG on a 24-unit viewBox with a 2.25 stroke and round caps and joins, at 18px, coloured by `currentColor`: a right arrow on onward links and a down arrow on the Contact button. Linked publication titles carry an up-right arrow in the same style at a 2.5 stroke, applied as a CSS mask so it can take sky.
- The marks on Members pills come from the gem's icon fonts and always sit beside a text label.

## Do's and Don'ts

### Do:

- **Do** keep the ground white and take every colour from the navy family: Station Ink, Royal Navy, Sky Line and their tints.
- **Do** set `font-stretch: var(--display-wdth)` on every rule that uses `var(--font-display)`, so the wordmark, headings, nav and buttons stay wide.
- **Do** end every structural track in a terminus, a hollow white circle ringed in ink and centred on the track's right end.
- **Do** show research areas as wash boxes with the title at the top and the summary and detail at the bottom, and keep papers out of them so they never go stale.
- **Do** paint full-bleed bands with `background-color` plus `border-image: linear-gradient(c, c) fill 0 / 0 / 0 100vmax`, and redefine `--global-text-color` inside any dark band or box.
- **Do** cap section introductions at 34rem, and let news text span its column.
- **Do** use cubic-bezier(0.16, 1, 0.3, 1) for transforms, and put every entrance and scroll settle inside `prefers-reduced-motion: no-preference` so that reduced motion shows the finished sign.
- **Do** cancel the gem's layered `!important` Tailwind utilities (`.mt-5`, `.w-100`) with an opposing margin or a max-width, as `.lab-home { margin-top: -3rem }` does for `.mt-5`.
- **Do** keep site styling in the site layer of `assets/css/main.scss` or in a page-local `<style>` block, because the repo's CI rejects `_sass/`, `_layouts/`, `_includes/` (other than `_includes/hook/`), `_scripts/`, `assets/tailwind/` and `tailwind.config.js`. When gem-owned markup needs a different shape, reshape it with a small page script that leaves the gem's markup working without it, as the publication title links do.
- **Do** draw new site icons as inline SVG strokes in `currentColor`, like the arrows.

### Don't:

- **Don't** re-enable dark mode without a dark design the lab has approved; the theme's dark mode follows the visitor's OS and breaks the white ground.
- **Don't** make the nav translucent or blurred; it stays solid white so scrolled content never ghosts through it.
- **Don't** number the research areas, give each its own colour, or attach papers to them; the boxes stay plain and alike.
- **Don't** give the research boxes a hover state; nothing in them is interactive except the sixth box's link.
- **Don't** bleed bands with box-shadow; it leaves a seam.
- **Don't** hide or fade reading text behind an entrance or scroll animation. Motion settles the sign and the boxes; it never gates the content.
- **Don't** set text in Sky Line on white; use ink on sky.
- **Don't** stack a header track on top of content that opens with its own track.
- **Don't** add shadows; the site layer draws no box-shadow, and member photos carry none.
- **Don't** try to beat the gem's Tailwind utilities with an unlayered `!important`, because it loses.
