---
version: 1
slug: "pages-about-md"
primary_target: "_pages/about.md"
related_targets: ["_pages/profiles.md","_pages/publications.md","_pages/news.md"]
---

# Home page (about)

Scope: `_pages/about.md` at `/`, plus the shared site chrome (nav, page headers, publication list, news list) that every page inherits from `assets/css/main.scss`.
Visitor mode: Persuade. Audience: prospective students and researchers, equally. Job: learn what the lab studies, see recent work, get in touch. Action: "Contact us" scrolls to the closing contact band, which shows the email address as plain text, not a link. Proof: news and the full publication list (papers are deliberately not attached to research areas, so the areas never go stale).
Constraints: white ground, navy core; Archivo (wide) for display and DM Sans for reading; English only; no recruiting claim.

## Direction contract

THESIS: The home page is a sign for the lab: the name at signage scale with the lab logo faint behind it, then the five research areas as five plain boxes and a sixth that says the lab covers all of NLP. It refuses the template academic homepage (bio paragraph, publication dump) and the startup AI hero (gradient mesh, glowing network).

OWN-WORLD: White ground; navy ink #0a1a3f and royal navy #1e3f8f; light navy #7f9cd9 for hover marks; mist #e7ecf6 for rules; wash #f4f6fb for box fills. Archivo at width 112.5% for the wordmark, headings and nav; DM Sans for reading; Archivo at normal or condensed width for dates and venue codes. A plain text nav with an ink underline under the current page, full-bleed navy bands, ink rules that end in a small terminus dot on inner-page headers and year headings.

STORY: In one screen a visitor learns this is SMU-NLP at Sookmyung, reads the five research areas and that the lab works across all of NLP, scans the five latest news items, and reaches the contact band from the hero button.

FIRST VIEWPORT: Text nav with no logo on this page (About, Members, Publications, News at the right, current page underlined; the logo shows only on the inner pages). Left: the SMU-NLP wordmark sized to its column and centred vertically on the intro, with the lab's speech-bubble logo large and faint just left of the S (its centre left of the letter, so only its right edge sits under the wordmark). Right: a plain intro ("We study how language models act as agents, retrieve information, and work across languages..."), set in unbreakable phrases so lines break only between them, and a navy "Contact us" button that scrolls to the closing band. A full-bleed navy band names the lab and university. The research section starts below.

FORM: User-directed revision (2026-11-27) of the earlier user-pinned layout (assigned direction list position 6, seed:8a388aac4ea1e15a). The user asked to remove the nav stations and lines, enlarge the nav text and logo, remove the 1–5 badges, restore the faint lab logo behind the wordmark, make Contact scroll to the bottom, show research as five boxes without papers, show five news items, and to consider fonts other than Montserrat (Archivo chosen). A second pass the same day removed the home-page nav logo, centred the wordmark vertically with a larger faint logo, rewrote the intro in plain terms, and set Korean text in SUIT. Signature: the faint logo turns and settles behind the wordmark as the letters rise. Motion grammar: one hero entrance (letters rise from blur, logo settles, band wipes in), then the research boxes settle into place as they scroll in; exponential ease-out; text is never hidden; reduced motion shows everything at rest.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Unresolved

- Member page still carries Korean names in parentheses and a Korean address (content round deferred by the user's scope answer); the names are now split so the Korean part is set lighter.
- Publications: titles link to the entry's HTML (else DOI) via a small script in `_pages/publications.md`, because the entry layout is gem-owned and this repo's CI forbids a local `_layouts/` override.
