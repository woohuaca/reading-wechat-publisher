---
name: knowledge-publishing-workflow
description: Turn knowledge source material into publish-ready content packages. Use when Codex needs to help consultants, trainers, coaches, or knowledge creators convert books, reports, course notes, transcripts, client insights, or outlines into structured notes, WeChat/newsletter articles, knowledge-card plans, preview checklists, publishing handoff packages, or concierge validation deliverables.
---

# Knowledge Publishing Workflow

Use this skill as the product-validation mode of the existing reading/publishing project. It should grow out of the current running workflow, not replace it or live as a disconnected second system.

The product promise is not "AI writes a post." The promise is:

> Convert source material into a reviewed, publish-ready article and visual-card package.

## Core Workflow

1. Identify the user segment and publishing job.
   - Preferred early ICP: consultants, trainers, coaches, and mature knowledge creators.
   - Confirm the output channel: WeChat article, newsletter, Xiaohongshu cards, or export-only package.
2. Classify the input.
   - Full source: report, transcript, notes, slides, PDF, long article.
   - Sparse source: title + author, outline, topic, short notes.
   - User-owned insight: client case, teaching point, course module, workshop reflection.
3. Make evidence limits explicit.
   - Never present sparse-source output as a full close reading.
   - Separate confirmed source content, reasonable inference, and editorial judgment.
4. Produce a structured note first.
   - Use the note to name the thesis, audience value, evidence lanes, and publishable angle.
5. Produce the publish package.
   - Article title and digest.
   - Publish-ready article body.
   - Cover concept.
   - 2-4 knowledge-card concepts.
   - Preview and handoff checklist.
6. Preserve human review.
   - Treat direct publishing as optional and explicitly gated.
   - Prefer export/review by default for external users.
7. Record validation evidence when serving an MVP user.
   - Capture source material, pain point, output reaction, publication intent, and payment signal.

## Relationship To The Running Project

Treat the repository as one product with two modes:

- **Production lane**: the current daily reading workflow driven by `reading-automation/booklist.json`.
- **Validation lane**: external-user concierge tests driven by this skill.

Both lanes should reuse the same underlying capabilities whenever possible:

- structured note conventions from `plugins/reading-wechat-publisher/skills/reading-strategy`,
- article conventions from `plugins/reading-wechat-publisher/skills/wechat-article-designer`,
- local preview and WeChat preflight/publish scripts from `plugins/reading-wechat-publisher/scripts`,
- visual-card conventions from Guizang/social-card workflow,
- state discipline from `reading-automation/manage_booklist.py`: do not mark complete until publish or delivery success is proven.

Do not fork a separate content engine for validation. Add validation records and customer packages around the existing engine.

## Output Package

For a standard concierge MVP delivery, create:

- `structured-note.md`
- `article.md`
- `card-plan.md` or generated card assets when tools are available
- `publish-checklist.md`
- `feedback-notes.md` when this is a validation run

For detailed package structure, read [references/output-package.md](references/output-package.md).

## Quality Bar

Keep the output useful to a professional publisher:

- One strong thesis, not a generic summary.
- Short mobile-friendly article sections.
- Source limits stated honestly.
- Visual cards carry arguments, not decorative quotes.
- User voice and business context preserved.
- No fully autonomous public posting without explicit approval.

For detailed checks, read [references/quality-bar.md](references/quality-bar.md).

## Validation Mode

When the user is testing the product idea or serving an early customer:

- Treat the run as a concierge validation.
- Ask for the user's current workflow only when missing.
- Deliver the package quickly.
- Record whether the user would publish it, revise it, or pay for it.

For interview and evidence capture, read [references/validation-mode.md](references/validation-mode.md).

## When To Use Existing Local Workflow

In this repository, always reuse `reading-automation/` and `plugins/reading-wechat-publisher/` for generation conventions, WeChat preview, preflight, and publish checks.

For validation users, do not add them to the daily booklist unless the user explicitly wants their content to enter the daily publishing queue. Keep validation packages under `product-validation/` or a customer-specific package folder, then reuse the same preview/preflight scripts against the generated article.

If no such workflow exists, produce export-ready files and a checklist instead of inventing a publishing API integration.

## Guardrails

- Do not market this as replacing the creator.
- Do not hide source uncertainty.
- Do not overfit to WeChat if the user asks for a broader content package.
- Do not build enterprise approval workflows in MVP unless explicitly requested.
- Do not include operator-specific conventions, such as private title numbering, unless the user asks for them.
