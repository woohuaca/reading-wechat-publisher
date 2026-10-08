# Changelog

## v0.3.0 - 2026-10-08

- Prioritize faithful reconstruction of the author's argument over a predetermined reader lens or personal thesis.
- Require personal commentary to address specific author claims; make practical applications optional across the reading Skill, template, domain prompts, and writing modes.
- Add source-manifest, direct-evidence, and companion V4 quality-gate requirements to the orchestration and article-design guidance.
- Require an evidence-located manual fidelity review; automated PASS does not certify fidelity.
- Document biweekly candidate selection: 18 candidates, 14 priority and 4 reserve, separate discovery/verification/challenge, source readiness, deduplication, and user-confirmed queue entry.
- Preserve the daily draft-only completion boundary. This release does not upload private booklists, credentials, generated articles, or automation identifiers.
- This is a Skill/documentation release. Local rendering and existing-draft-update script changes are not included. Companion workflow scripts remain external dependencies.

## v0.2.0 - 2026-05-30

Second iteration of `reading-wechat-publisher`, shaped by live publishing runs and workflow hardening.

### Revised 2026-06-11

- added the reader-driven `导读笔记 V2` contract: every note now selects one `target_reader`, one `reading_lens`, a concrete `reader_problem`, a `reading_promise`, and a `one_sentence_thesis`
- clarified that `draft_ready` is the automated workflow success state after WeChat draft creation returns a `media_id`; `published` is for later public article URL backfill
- tightened social-card readability defaults: larger Chinese body text, one main judgment per card, and color/style choices tied to the book cover or topic rather than repeated templates
- updated the companion `06:30` automation guidance to stop at WeChat draft creation by default

### Revised 2026-06-12

- added a Humanizer polish pass between the structured source draft and WeChat article generation
- clarified that the original note must be preserved and the polished note should be saved separately, usually as `*-打磨版.md`
- updated orchestration guidance so WeChat and Rednote packaging use the Humanizer-polished note when one exists
- added optional `polished_note_path` tracking in the companion booklist workflow

### Revised 2026-06-24

- upgraded the content target from public-facing `导读` to `拆书研究稿`: the workflow now treats each book as an intellectual product to deconstruct
- added the five required deconstruction blocks: era/problem, core comparison, first-principle structure, critique/collision, and current application
- clarified that `source_mode = 导读笔记` remains an internal evidence boundary, not the public article format
- updated Guizang guidance so covers and cards carry visual arguments, not compressed book summaries
- backfilled the live `Agentic Sales` rewrite: public WeChat prose must avoid evidence-disclaimer phrasing, over-fragmented one-sentence rhythm, and filler such as `真正的`, while preserving internal evidence lanes
- documented that an already `draft_ready` article can be manually rewritten and re-pushed to WeChat draft; successful re-push updates the latest `media_id` without changing the success boundary or marking `published`

### Revised 2026-07-01

- added `knowledge-publishing-workflow` as a product-facing Skill for turning books, reports, course notes, transcripts, client insights, and outlines into reviewed publishing packages
- added a product brief that explains the workflow as a source-to-publish product rather than a single AI writing prompt
- updated plugin metadata and README examples so external users can discover the product-validation workflow directly

### Changed

- Guizang-style visual packaging is now the default path for knowledge cards and stronger cover work
- WeChat article packaging now defaults to avoiding a repeated title as the first body heading
- WeChat publishing guidance is now explicit about a `draft-first` operating model with optional formal publish after credentials, permissions, and IP whitelist are validated
- reading notes now prioritize reader-specific judgment improvement over generic book summaries
- publish-ready article generation now expects an editorial Humanizer pass to remove AI-sounding structure, generic praise, vague authority, and dash-driven emphasis while preserving source boundaries

### Added

- release guidance for more stable cross-channel orchestration through `reading-social-publisher`
- clearer documentation around source modes and writing modes carried through the reading workflow
- companion iteration notes for the validated daily `06:30` reading-and-publish automation pattern used in the active workspace
- reader-driven note template fields and a stronger source-draft body structure
- a `knowledge-publishing-workflow` Skill and product brief for concierge MVP validation

### Verified

- WeChat formal publish has now been proven in a live run when valid `AppID`, `AppSecret`, and IP whitelist settings are present
- the updated Guizang-first workflow was exercised on a full book-note to published-article cycle
- the active workspace booklist now treats both `published` and `draft_ready` as completed for queue selection

### Notes

- WeChat remains safest as `draft-first`; formal publish remains a validated option, but daily automation should not call it by default
- Xiaohongshu still requires a manual image-upload step in the browser before the automation can continue

## v0.1.0 - 2026-05-30

Initial published version of `reading-wechat-publisher`.

### Included

- `reading-strategy` for structured book-note generation
- `wechat-article-designer` for mobile-first WeChat article packaging
- `wechat-publisher` for preview, preflight, and WeChat draft creation
- `reading-social-publisher` as the top-level orchestration skill
- bundled Python scripts for preview, validation, and WeChat draft publishing
- Guizang-oriented integration guidance for stronger covers and knowledge cards
- Xiaohongshu / Rednote draft workflow notes with browser-assisted handoff

### Notes

- WeChat defaults to `draft-only`
- Xiaohongshu currently requires a manual image-upload step before browser automation continues
