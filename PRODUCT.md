# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, weighted equally:

- **Prospective students**: Sookmyung undergraduates and graduate applicants deciding whether this lab's research fits them and how to get in touch.
- **Researchers and collaborators**: peers, reviewers, and industry partners checking what the lab works on, what it has published, and who is in it.

Both arrive mostly from search, a paper, or a link, and want to know within seconds what the lab studies.

## Product Purpose

The public website of SMU-NLP, the Natural Language Processing Lab at Sookmyung Women's University (Seoul), led by Assistant Professor Hyeonseok Moon. It presents the lab's research areas, members, publications, and news, and routes inquiries to the lab by email. Success: a visitor can name the lab's research areas after one screen and finds the contact path without hunting.

## Positioning

A young lab (opened September 2026) with an unusually strong early publication record (EMNLP, NeurIPS, EACL, ACM TKDD in its first months). It covers NLP broadly and leads with five concrete research areas:

1. **AI Agent & NLP Application**: AI agent frameworks and LLM-based application systems; making agent reasoning lighter and validating and evaluating how well agent frameworks work.
2. **Natural Language Evaluation**: evaluating the performance and quality of natural-language data and language models; evaluating and improving LLM context understanding and instruction following.
3. **Data Management & Benchmark**: building and refining high-quality training data and developing benchmarks; assessing and selecting data by value, and designing benchmarks for validation.
4. **Information Retrieval & RAG**: advancing retrieval models and retrieval-augmented generation; improving retrievers themselves, cross-lingual transfer, and applying them in RAG.
5. **Multilinguality & Translation**: improving AI performance in multilingual settings and machine translation; extending the abilities of English-centric language models to Korean and other languages.

## Operating Context

- Jekyll site built on the al-folio v1 starter (`theme: al_folio_core`, gem-owned layouts), deployed by GitHub Actions to GitHub Pages at `https://nlp.sookmyung.ac.kr` (blank `baseurl`).
- Content is edited by the lab directly in `_pages/`, `_news/`, `_data/people.yml`, and `_bibliography/papers.bib`; sitewide styling lives in one site-owned override, `assets/css/main.scss` (the gem's stylesheet plus the SMU-NLP layer), since runtime layouts belong to the gems; the Members page keeps a small page-local `<style>` block for its layout. Research areas on the home page come from `_data/research.yml` and deliberately list no papers, so they never need updating when papers come out.
- Visible navigation: About (home), Members, Publications, News.

## Capabilities and Constraints

- Contact is a plain "Contact us" by email (`hyns.moon@sookmyung.ac.kr`). No recruiting claim; do not state that the lab is or is not hiring.
- All site copy is in English. Korean text is not part of the public copy.
- Publications come from BibTeX via jekyll-scholar; news items are Markdown files in `_news/`.
- Dark mode is turned off (`enable_darkmode: false`) because the theme's dark mode follows the visitor's OS setting and would break the white-background binding. Do not re-enable it without a designed dark variant the lab approves.

## Brand Commitments

- Name: **SMU-NLP**, "Natural Language Processing Lab, Sookmyung Women's University".
- Logo assets: `assets/img/icon/smu_nlp_icon_only.svg`, `smu_nlp_combined_snowflake.svg`, `smu_nlp_text_only.svg`, `smu_nlp_text_only_darkmode.svg`.
- Binding (set by the lab): white background with navy as the core colour.
- Binding (set by the lab): modern sans-serif typography from Google Fonts, chosen from Montserrat, DM Sans, Raleway, Outfit, and Archivo. The lab first picked Montserrat, then asked for an alternative if it felt too common; Archivo (set wide for display) with DM Sans for reading is the current pair.
- Voice: plain and direct. The previous intro read as too academic and abstract; describe the work concretely.

## Evidence on Hand

- Publications: `_bibliography/papers.bib` (selected papers flagged `selected={true}`).
- News: `_news/` (lab opening, EMNLP 2026, NeurIPS 2026, ACM TKDD 2026, EACL 2027).
- Members: `_data/people.yml` (PI plus undergraduate research students, with photos under `assets/img/`).
- Absent: no lab photos, no funding or partner logos, no student testimonials, no metrics beyond the publications themselves. Do not fabricate any of these.

## Product Principles

1. **Research areas first.** The five areas are the lab's headline, ahead of history or mission statements.
2. **Show the work, not the adjectives.** Real papers, venues, and people carry credibility; no invented claims.
3. **Plain English.** Every sentence should be clear to a second-year undergraduate.
4. **Easy for the lab to update.** New papers, news, and members should keep appearing correctly without hand-editing layouts.
