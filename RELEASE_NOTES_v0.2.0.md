# v0.2.0

`reading-wechat-publisher` enters its second iteration with a tighter writing workflow, stronger visual defaults, and a verified WeChat formal publish path.

2026-06-11 revision: v0.2.0 now also records the reader-driven reading-note V2 contract, the draft-ready success model, and stricter card readability defaults.

2026-06-12 revision: v0.2.0 now adds a Humanizer polish pass between source-draft creation and WeChat article generation.

2026-06-24 revision: v0.2.0 now upgrades the source artifact from public-facing guide note to `拆书研究稿`. `source_mode` still marks evidence boundaries, but the content target is a five-block deconstruction of the book as an intellectual product.

2026-07-01 revision: v0.2.0 now adds `knowledge-publishing-workflow`, a product-facing Skill for turning books and broader knowledge source material into reviewed publishing packages.

## What This Release Covers

- keep source honesty and writing mode choices explicit through the reading workflow
- deconstruct the book through five blocks: era/problem, core comparison, first-principle structure, critique/collision, and current application
- add reader-driven note design with a single target reader, reading lens, reader problem, reading promise, and one-sentence thesis
- add a Humanizer polish pass that preserves the original note, writes a separate polished note, and uses the polished note as the WeChat article source
- make Guizang-style covers and knowledge cards the default visual route
- make social cards easier to read on mobile, with larger Chinese body text and one main judgment per card
- improve WeChat article packaging so longform output reads cleaner on mobile
- preserve a `draft-first` publishing model where `draft_ready` is treated as the automated success state
- document the companion daily `06:30` reading-and-publish automation pattern used in the active workspace
- add a product-facing source-to-publish Skill and product brief for concierge validation with consultants, trainers, coaches, and knowledge creators

## Key Workflow Changes

- `guizang-social-card-skill` is now the default route for knowledge cards
- `reading-strategy` now requires `target_reader`, `reading_lens`, `reader_problem`, `reading_promise`, and `one_sentence_thesis` before drafting
- source drafts now move from generic summary toward book-as-product deconstruction and reader-specific judgment improvement
- Humanizer-style editing now removes AI-sounding structure, generic praise, vague authority, mechanical three-part rhythm, filler phrases, and dash-driven emphasis before channel packaging
- WeChat articles no longer default to repeating the article title inside the body
- `reading-social-publisher` is positioned more clearly as the cross-channel orchestration layer
- `knowledge-publishing-workflow` is now the entry point for product validation runs that start from reports, course notes, transcripts, client insights, or outlines rather than only books
- `draft_ready` means the automated workflow successfully created a WeChat draft with a `media_id`; `published` is reserved for later public-link backfill

## Verified In Practice

- live WeChat formal publish succeeded after validating `AppID`, `AppSecret`, and IP whitelist settings
- the updated workflow was exercised on a full book-note to published-article run
- the companion workspace automation now supports a queued booklist with path registration, draft-ready success tracking, and public-link backfill

## Practical Boundaries

- WeChat is still safest as `draft-first`; the daily automation should stop at draft creation and let the user publish manually in the WeChat backend
- Xiaohongshu still needs one manual image-upload step before browser automation can continue
- the daily automation controller lives in the active workspace companion directory, not inside this plugin repository

## Repository

GitHub: [woohuaca/reading-wechat-publisher](https://github.com/woohuaca/reading-wechat-publisher)
