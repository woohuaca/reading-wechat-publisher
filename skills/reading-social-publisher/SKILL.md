---
name: reading-social-publisher
description: Use when the user wants one orchestrated workflow that turns a book or reading note into a multi-channel social package, including WeChat Official Account articles, Guizang-style covers/cards, and Xiaohongshu or Rednote draft-ready image posts.
---

# Reading Social Publisher

Use this skill as the top-level coordinator when the user wants the full path from source material to social distribution.

This skill does not replace the existing specialist skills. It decides which lane to run, keeps the assets coherent, and stops at the safest publish boundary for each platform.

## What This Skill Owns

- Source-mode honesty
- Cross-channel angle selection
- Visual package consistency
- Review-first publishing
- Platform-specific stop rules

## Orchestration Sequence

1. Establish the source lane.
   - If the user only provides a title and author, keep `source_mode: 导读笔记` as the evidence boundary, but still write the artifact as a `拆书研究稿`, not as a public-facing book guide.
   - If the user provides the book file, highlights, notes, or transcript, treat it as `精读笔记`.
   - Build a structured source manifest before drafting. A publishable package needs a direct book source or publisher excerpt, an author source, a peer framework, an independent critique, and validation evidence.
   - If no direct book evidence can be obtained, stop the publishing lane and report the evidence gap instead of composing a complete deconstruction from marketing pages alone.
   - Use `$reading-strategy` to create or update the structured deconstruction draft.

2. Run the Humanizer polish pass.
   - Use `/Users/woohuaca/.codex/skills/humanizer/SKILL.md` after the structured deconstruction draft exists and before channel-specific outputs are generated.
   - Preserve the original draft and create a separate polished draft, usually `*-打磨版.md`.
   - Keep source honesty, evidence boundaries, target reader, and thesis intact.
   - Remove AI-like writing patterns: generic significance inflation, promotional language, mechanical three-part structure, vague attribution, filler phrases, over-bolded emphasis, and em/en dash style emphasis.
   - Feed the polished deconstruction draft into WeChat and Rednote packaging.

3. Decide the output lanes.
   - `WeChat longform`: use `$wechat-article-designer`.
   - `Xiaohongshu / Rednote image post`: produce a short caption plus a card set.
   - If the user wants both, keep one core angle and express it differently by channel.

4. Route the visual layer through Guizang when quality matters.
   - Use `guizang-social-card-skill` for:
     - WeChat `21:9` main cover
     - WeChat `1:1` square cover
     - 1-2 knowledge cards for longform
     - 9-15 Xiaohongshu cards when the user wants a carousel-style post
   - Keep all generated assets local.
   - Default rule: if a longform article includes knowledge cards, assume Guizang is the primary generation path, not an optional enhancement.

5. Run the V4 content quality gate.
   - Run `reading-automation/quality_gate.py` with the article, original note, polished note, and Guizang `index.html`.
   - Treat content blockers, visual validator failures, and any 3:4 density result below 75% as publish blockers.
   - Do not use `--audit` in the production lane.

6. Prepare review artifacts before any publish action.
   - For WeChat: produce the publish-ready markdown plus local preview.
   - For Xiaohongshu: produce the image folder, a title, a caption, and suggested hashtags.

7. Publish by the safest lane.
   - `WeChat`: use `$wechat-publisher` and default to `draft-only`.
   - `Xiaohongshu / Rednote`: default to `draft-only` in the browser.

## Xiaohongshu / Rednote Rules

- Use Browser on the creator page after the user logs in.
- The in-app browser currently cannot upload files directly.
- Ask the user to perform the file-upload step from the prepared local folder.
- After upload, fill title, caption, and hashtags automatically when possible.
- Prefer saving a draft over formal publish.
- If the platform uses a non-standard custom publish bar that resists DOM automation, pause and let the user click the final `暂存离开` or equivalent draft button.

## WeChat Rules

- Keep WeChat as a separate, explicit confirmation step.
- Run the V4 content quality gate first, then preview and platform preflight.
- Draft creation is the normal finish state.
- Formal publish should remain opt-in and capability-gated.

## Output Contract

When this skill is used successfully, leave behind:

- One structured source deconstruction draft
- One structured source manifest with claim-level support notes
- One Humanizer-polished draft when channel packaging is generated from a source draft
- One WeChat-ready markdown article when WeChat is in scope
- One coherent local visual package
- One passing V4 quality-gate result before platform preflight
- One Xiaohongshu-ready title/caption package when Rednote is in scope
- Draft identifiers or platform status notes when a draft is created

## Companion Skills

- Source analysis: [../reading-strategy/SKILL.md](../reading-strategy/SKILL.md)
- WeChat article shaping: [../wechat-article-designer/SKILL.md](../wechat-article-designer/SKILL.md)
- WeChat draft publishing: [../wechat-publisher/SKILL.md](../wechat-publisher/SKILL.md)
- Guizang visual system: `/Users/woohuaca/.codex/skills/guizang-social-card-skill/SKILL.md`
