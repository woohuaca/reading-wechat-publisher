# Reading Social Publisher

`reading-wechat-publisher` is a Codex plugin for turning books and knowledge source material into structured notes, Guizang-style social assets, WeChat Official Account drafts, and Xiaohongshu / Rednote draft packages.

[![GitHub release](https://img.shields.io/github/v/release/woohuaca/reading-wechat-publisher)](https://github.com/woohuaca/reading-wechat-publisher/releases)
[![GitHub repo size](https://img.shields.io/github/repo-size/woohuaca/reading-wechat-publisher)](https://github.com/woohuaca/reading-wechat-publisher)
[![Status](https://img.shields.io/badge/status-early%20workflow-teal)](https://github.com/woohuaca/reading-wechat-publisher)

It is designed for a practical publishing workflow:

- analyze a book honestly from the available source material
- turn broader knowledge material into a reviewed source-to-publish package
- shape the note into a WeChat-friendly longform article
- generate stronger covers and cards through Guizang-style visual packaging
- create a WeChat draft
- prepare a Xiaohongshu / Rednote draft package with browser-assisted follow-through

## What's New In v0.3.0

- Faithfully reconstruct the author's question, reasoning, evidence, and qualifications before commentary. Reader interests must not force a product or management interpretation.
- Personal views engage specific author claims. Applications and action lists are optional; understanding and open questions are valid outcomes.
- Require direct book evidence and a source manifest before production, with a recorded manual fidelity review in addition to automated checks.
- Separate candidate discovery, verification, and challenge. The companion biweekly process targets 18 candidates (14 priority and 4 reserve), with user confirmation before queue insertion.
- See [release notes](RELEASE_NOTES_v0.3.0.md) and the [candidate-selection reference](docs/biweekly-candidate-selection.md).
- The daily controller, booklist, and V4 quality gate remain workspace companions, not bundled executable features. Missing companion checks block the automated production lane; do not bypass them.

## Previous Changes In v0.2.0

- 2026-06-24 revision: the first source artifact is now treated as a `拆书研究稿`, not a public-facing guide note. `source_mode` still preserves evidence boundaries, but the content target is deeper book deconstruction.
- Source drafts now use a reader-driven contract: one primary reader, one reading lens, one reader problem, one promise, and one thesis before drafting.
- Publish-ready articles now expect a Humanizer polish pass after the deconstruction draft and before WeChat article generation. The original draft is preserved, and the polished draft is saved separately.
- Guizang-style covers and knowledge cards are now the default visual path, not an optional afterthought.
- Social cards should be mobile-readable first: larger Chinese body text, one main judgment per card, and color/style choices tied to the book cover or topic.
- WeChat longform defaults now avoid repeating the article title as the first body heading.
- WeChat formal publish has been validated in a live run when the account has a working `AppID`, `AppSecret`, permissions, and IP whitelist, but daily automation should stop at draft creation by default.
- the companion workspace flow for a daily `06:30` reading-and-publish run has been documented and exercised.
- a product-facing `knowledge-publishing-workflow` skill now explains the workflow as a source-to-publish product for consultants, trainers, coaches, and knowledge creators.

## Who This Is For

This plugin is aimed at people who want a repeatable publishing workflow for:

- book notes and reading commentary
- source-to-publish packages for reports, course notes, transcripts, client insights, and outlines
- WeChat Official Account longform
- Xiaohongshu / Rednote image-post drafts
- stronger social card packaging through Guizang-style layouts

It is especially useful when the same source note needs to become both:

- a structured longform article
- a shorter, more visual carousel-style post

## What This Plugin Does

This repository currently covers five linked jobs:

1. `knowledge-publishing-workflow`
   - turn books, reports, course notes, transcripts, client insights, or outlines into a reviewed publishing package
   - keep product validation and concierge delivery connected to the existing reading and publishing engine
   - produce structured notes, articles, card plans, publish checklists, and feedback notes when validating demand
   - explain the product in human terms through [docs/knowledge-publishing-workflow-product-brief.md](docs/knowledge-publishing-workflow-product-brief.md)

2. `reading-strategy`
   - turn a book into a deconstruction research draft
   - support `导读笔记` and `精读笔记`
   - support `结构导读 / 诊断模式 / 战略模式`
   - require reader-driven fields for stronger drafts: `target_reader`, `reading_lens`, `reader_problem`, `reading_promise`, and `one_sentence_thesis`
   - require book-as-product deconstruction fields: `old_story`, `book_as_product_value`, `new_view_or_solution`, `validation_and_impact`, and `first_principle`
   - create a Humanizer-polished draft before the draft is used for channel packaging

3. `wechat-article-designer`
   - turn a deconstruction draft into a mobile-first WeChat article
   - prefer the Humanizer-polished draft when one exists
   - route higher-quality visual work through `guizang-social-card-skill`

4. `wechat-publisher`
   - run preflight checks
   - build local previews
   - upload assets and create WeChat drafts

5. `reading-social-publisher`
   - orchestrate the full cross-channel workflow
   - keep the angle, assets, and publish boundaries aligned across channels

## Workflow

```text
source material / client insight / course notes
-> knowledge-publishing-workflow
-> structured package + article + card plan + publish checklist

or:

book title / notes / highlights
-> reading-strategy
-> book deconstruction research draft
-> Humanizer-polished deconstruction draft
-> wechat-article-designer
-> Guizang-style covers and cards
-> wechat-publisher
-> WeChat draft

in parallel or later:
structured note
-> reading-social-publisher
-> Xiaohongshu image set + caption
-> browser-assisted draft flow
```

## Requirements

- Codex with local plugin / skill support
- Python 3 for the bundled publishing scripts
- a WeChat Official Account with usable API credentials if WeChat draft publishing is in scope
- `guizang-social-card-skill` when stronger covers or cards are needed
- browser login for Xiaohongshu / Rednote draft continuation

## Repository Layout

```text
.codex-plugin/
assets/
docs/
scripts/
skills/
  knowledge-publishing-workflow/
  reading-strategy/
  wechat-article-designer/
  wechat-publisher/
  reading-social-publisher/
```

## Bundled Scripts

- `scripts/preflight_wechat_publish.py`
- `scripts/prepare_wechat_article.py`
- `scripts/publish_wechat_article.py`
- `scripts/wechat_common.py`

## Installation

This repository is the source repository for the plugin.

Typical local setup:

1. Clone this repository.
2. Place or link the folder where your Codex local plugins are loaded from.
3. Make sure the `.codex-plugin/plugin.json` file stays at the repository root.
4. Fill `.env` from `.env.example` if you plan to publish WeChat drafts.

If you are only using the reading and layout parts, you can skip WeChat credentials until publish time.

## Current Publish Model

- `WeChat`: `draft-first`; a successful draft with `media_id` is the default automated success state
- `WeChat formal publish`: supported after credentials and account conditions are validated, but not the default daily automation endpoint
- `Xiaohongshu / Rednote`: browser-assisted `draft-only`

Current boundary:

- Xiaohongshu still requires a manual image-upload step in the browser before the automation can continue.

## Local Configuration

Copy `.env.example` to `.env` and fill:

- `WECHAT_APP_ID`
- `WECHAT_APP_SECRET`
- `WECHAT_DEFAULT_AUTHOR`
- optional `WECHAT_DEFAULT_CONTENT_SOURCE_URL`

Also supported:

- `WECHAT_OPEN_COMMENT`
- `WECHAT_ONLY_FANS_CAN_COMMENT`

## Quick Start

Example prompts:

- `Use $reading-strategy to analyze this book into a structured note.`
- `Use $knowledge-publishing-workflow to turn my source material into a reviewed article, card plan, and publishing-ready package.`
- `Use $wechat-article-designer to turn this note into a WeChat-ready article.`
- `Use $wechat-publisher to preview and create a WeChat draft.`
- `Use $reading-social-publisher to turn this book into a WeChat and Xiaohongshu-ready social package.`

## Channel Boundaries

### WeChat

- best supported channel today
- local preview and preflight are included
- default finish state is draft creation

### Xiaohongshu / Rednote

- supported as a draft workflow
- image sets and captions can be prepared locally
- browser automation can continue after upload
- one manual image-upload step is still required

## Status

This repository is public and release-tagged, but it should still be treated as an early workflow plugin.

What is stable today:

- source-mode separation
- source-to-publish product framing for external validation runs
- reader-driven book deconstruction for higher-quality source drafts
- WeChat article packaging
- WeChat draft creation
- WeChat formal publish after account validation
- Guizang-guided visual packaging

What is still partly manual:

- Xiaohongshu image upload
- final Xiaohongshu draft-save interaction on custom page controls

## License

This repository is currently marked `UNLICENSED`.

Do not assume open-source reuse rights until a license is added explicitly.

## Notes

- Generated preview files, Python cache files, and local publish state files are ignored.
- This repository publishes the plugin itself, not generated article drafts or local image output folders.
