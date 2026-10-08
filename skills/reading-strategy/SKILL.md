---
name: reading-strategy
description: Use when the user wants a book turned into a structured reading note, framework map, chapter analysis, or WeChat-article source draft from a title, author, PDF, EPUB, highlights, excerpts, or spoken reflections.
---

# Reading Strategy

Use this skill to create the first source artifact in the workflow: a clean `.md` book deconstruction research draft that can later be redesigned for WeChat.

By default, optimize this skill for the user's main reading lanes:

- 商业
- 创业
- 企业经营
- 产品创新与研发
- 新技术
- 经济
- 管理

These are selection interests, not mandatory interpretive lenses. Preserve the book's own questions, argument, emphasis, and limits before considering relevance to the reader.

## Fidelity and Dialogue

- First reconstruct the author's problem, claims, reasoning, evidence, and qualifications fairly. Do not select fragments to support a predetermined personal thesis or imply that an excerpt represents the whole book.
- Choose the reader and lens after understanding the source. Never force a product, business, management, or self-help interpretation, even for a product-oriented audience. "Book as intellectual product" means intellectual contribution, not mandatory product analysis.
- Personal views must respond to a specific author claim, inference, or evidence: explain what convinces you, what remains uncertain, and why. Separate the author's position, external evidence, and your response. Do not invent the author's reply or manufacture disagreement.
- Applications are optional extensions with explicit grounds and limits; they must not displace the author's argument. A clearer understanding or an unresolved question is a valid outcome without an action checklist.
- Before handoff, record a fidelity review with source locations: can the author's argument still be understood after removing applications, does each personal judgment address a specific claim, and have material qualifications survived? Revise failures before preview or publishing; a script PASS does not certify fidelity.
- These principles override mode, audience, and template suggestions below. In the daily pipeline, follow `reading-automation/daily-reading-publish-workflow.md` as the primary specification.

## Input Gate

- Prefer direct source material: `pdf`, `epub`, `txt`, highlights, chapter photos, or the user's own notes.
- If the user gives only a title and author, do not pretend the full book was read. Produce a `拆书研究稿` with `source_mode: 导读笔记`, and make the evidence boundary internal rather than turning the public article into a disclaimer.
- Before drafting for publication, create a structured JSON source manifest. It must cover a direct book source or publisher excerpt, the author, a peer framework, an independent critique, and validation evidence. Each source records `type`, `title`, `url`, and the claim it `supports`.
- If a direct book source or publisher excerpt cannot be obtained, stop the publish-ready lane. A title, retailer description, and promotional page are not enough to support a full five-block deconstruction.
- If the source quality is mixed, separate `书中明确内容` from `基于常识/公开信息的推断`.
- Make one main judgment per draft.
  - A good draft should be able to answer: `这本书作为一种思想产品，替换了什么旧叙事，提供了什么新价值？`
- Choose one primary reader before drafting. The note may mention secondary readers, but the body must be designed for one `target_reader`.
- Apply the input promises in [references/reading-input-modes.md](./references/reading-input-modes.md) before drafting.
- Choose a framing lens from [references/reading-writing-modes.md](./references/reading-writing-modes.md) before drafting.
- Apply the default domain questions in [references/reading-domain-focus.md](./references/reading-domain-focus.md) before drafting.

## Workflow

1. Identify the source mode.
   - `精读笔记`: source text or substantial highlights are available.
   - `导读笔记`: only title, author, reviews, or sparse inputs are available.
2. Identify the writing mode.
   - `结构导读`: default mode for clean explanation and framework capture.
   - `诊断模式`: use when the user wants the book turned into a reading of the times, a broken illusion, hidden mechanisms, and现实拷问.
   - `战略模式`: use when the user wants the book mapped directly to a business, product, policy, investment, or operating decision.
   - `分享解读`: use when the book is better shared as a lived reading experience than a full framework map.
     - Best fit: personal growth, psychology, relationships, memoir, life philosophy, lighter leadership, or books whose main value is that they shift how a reader feels or sees.
     - Default move: start from `谁会被这本书接住` or `这本书击穿了什么误解`, then keep only 3 strongest takeaways.
3. Identify the reader design.
   - `target_reader`: one primary reader, such as `企业经营者`, `产品负责人`, `AI 产品团队`, `管理者`, `创业者`, `投资判断者`, or `个人成长读者`.
   - `reading_lens`: one reading lens, such as `产品判断`, `组织管理`, `战略诊断`, `技术落地`, `商业模式`, `投资判断`, or `个人实践`.
   - `reader_problem`: the concrete problem this reader is likely facing.
   - `reading_promise`: the specific judgment the note will improve for this reader.
   - `one_sentence_thesis`: the single claim the whole note serves.
4. Extract one short `核心词`.
   - Use a phrase that helps name the file and captures the tension or promise of the book.
5. Create the output filename.
   - Format: `书名-作者-核心词.md`
   - Keep Chinese names when they are meaningful and readable.
6. Create the source manifest and register its path as `source_manifest` in the note frontmatter.
7. Draft the deconstruction research note with the template in [references/reading-note-template.md](./references/reading-note-template.md). The draft must cover five blocks: `基本信息与时代问题`, `核心展开与对比`, `结构性和本质层透视`, `思想交汇、碰撞与拷问`, and `当下启发与行动`.
8. Make evidence lanes visible.
   - Separate `可直接确认`
   - `基于公开资料的合理推断`
   - `我的分析判断`
9. Save the finished deconstruction draft as markdown.
10. Run a Humanizer polish pass before the draft becomes WeChat article source.
   - Use `/Users/woohuaca/.codex/skills/humanizer/SKILL.md` as the editing standard.
   - Preserve the original note and write a separate polished note, usually `书名-作者-核心词-打磨版.md`.
   - Keep `source_mode`, evidence lanes, target reader, and thesis unchanged unless the original note was internally inconsistent.
   - Remove AI writing patterns: inflated significance, generic praise, mechanical rule-of-three structure, vague attribution, overused `不是……而是……`, filler phrases, and em/en dash style emphasis.
   - Do not add unsupported examples, quotes, chapter claims, or first-person authority.
11. End with a section that seeds the later WeChat article and later visual packaging.
12. Make the confidence level visible.
   - `导读笔记` should not sound like a chapter-by-chapter close reading.
   - `精读笔记` should preserve page, chapter, quote, and evidence detail whenever available.

## 2026-06-24 Backfill: Deconstruction Over Guide

Use this as a hard correction from the `Agentic Sales` rewrite.

- `source_mode: 导读笔记` is an evidence boundary only. It must not make the artifact a public-facing book guide.
- Do not write public-value sentences such as `这篇文章依据公开资料写成`, `这不是逐章精读`, or `这些资料足够支持导读`. Put evidence limits in `内部证据分层`.
- A sparse-source book can still be deconstructed if the draft clearly separates `可直接确认`, `基于公开资料的合理推断`, and `我的分析判断`.
- The first block must expose the old-world narrative the book is replacing. A book intro without the old story is incomplete.
- The second block must compare the book against peer frameworks, earlier solutions, or industry practice. Do not let it collapse into a summary of the book's own claims.
- The third block must name the first principle and causal chain. A framework label is not enough.
- The fourth block must seriously test misuse, evidence gaps, and non-applicable contexts. Do not turn critique into a polite closing note.
- The fifth block records understanding gained and questions left open through dialogue with the author. Include practical extensions only when warranted; no mandatory action count or next-day action.

## Output Contract

- Always include a short metadata block at the top using YAML frontmatter.
- Always state `source_mode` as either `精读笔记` or `导读笔记`.
- Prefer adding `writing_mode` as one of `结构导读` / `诊断模式` / `战略模式`.
- Always include `target_reader`, `reading_lens`, `reader_problem`, `reading_promise`, and `one_sentence_thesis`.
- Also include `old_story`, `book_as_product_value`, `new_view_or_solution`, `validation_and_impact`, and `first_principle`.
- Always include `source_manifest`, pointing to the structured JSON source record used for the draft.
- When the book is primarily shared for resonance, self-observation, relationship reflection, or daily-life application, prefer `分享解读`.
- Always include the five deconstruction blocks:
  - `基本信息与时代问题`: book title, author, author position, era background, old-world narrative, problem and challenge, book-as-product value, validation, influence, application value, and market/social outcome.
  - `核心展开与对比`: how other scholars or practitioners handled the same problem, what previous/current solutions looked like, what is different here, and how the author found the difference.
  - `结构性和本质层透视`: theory sources, first principles, causal chain, assumptions, and boundary conditions.
  - `思想交汇、碰撞与拷问`: opposing views, critiques, evidence gaps, misuse risks, and non-applicable scenarios.
  - `当下启发与行动`: understanding gained, unresolved questions, and optional, justified contemporary applications. The legacy heading does not require actions.
- Always end with `公众号改写线索` and `Guizang 视觉线索`.
- When chapter-level detail is available, add `章节拆解`.
- When only sparse inputs are available, replace fake certainty with `我目前能合理确认的范围`.
- Prefer adding a short `证据分层` view whenever the source is sparse, mixed, or public-only.
- In `诊断模式`, prefer sections such as `时代症候`, `它击穿了什么幻觉`, `隐藏机制`, `认知断层`, `现实拷问`.
- In `战略模式`, prefer sections such as `战略含义`, `决策映射`, `适用边界`, `下一步动作`.
- In `分享解读`, prefer sections such as `这本书会接住哪一种人`, `它最先击穿了什么误解`, `最值得带走的 3 个判断`, `读完先做的一步`.
- In `分享解读`, treat `关键洞见` and `反直觉点` as first-class sources for covers, WeChat pull quotes, and knowledge cards.

## Quality Bar

- Prefer structural clarity over堆砌摘要.
- Prefer one strong thesis over three medium-strength theses.
- Prefer a clear problem the book is diagnosing over a flat list of points.
- Prefer reader-specific analysis over generic book summary.
- Every level-2 heading should make or imply a judgment, not merely name a bucket.
- Every paragraph should do one job: state a claim, explain a mechanism, give evidence, or translate the idea into action.
- In `分享解读`, prefer precision and felt relevance over coverage.
  - The goal is not to summarize the book completely.
  - The goal is to help the reader carry away the few ideas that will stay.
- Use original terminology from the book when it matters.
- Make disagreements visible instead of polishing them away.
- Preserve page numbers or chapter references whenever the source provides them.
- Never hide evidence gaps. The mode label is a promise to the reader.
- For business and management books, always ask:
  - what decision this book improves
  - what mechanism it claims drives outcomes
  - what tradeoff it understates
  - where its advice may fail in real organizations
- Keep the prose closer to analysis than conversation.
  - Avoid filler such as `真正的`, `最值得`, `不是……而是……`, `从某种意义上说` unless genuinely necessary.
- Avoid generic praise such as `很有启发`, `值得一读`, or `适合管理者阅读` unless the next sentence gives a concrete reason.
- Avoid disclaimer prose in public-facing drafts. The reader needs useful boundaries, not author self-protection.
- Treat the five blocks as research functions, not five fixed public headings. Repeated headings and closers across the series are template drift.
- Keep `不是……而是……` to at most three uses in a publish-ready article. Rewrite repeated binary framing as direct claims.
- Short paragraphs are acceptable; fragmented rhythm is not. Do not split every sentence into its own paragraph unless each short line has a clear function.
- Do not let the template flatten the book.
  - The note should still preserve what is distinctive about this specific book.
- A high-quality `拆书研究稿` is not high-quality because it sounds certain. It is high-quality because it makes the book's old story, new value, comparison, first principles, critiques, and usable judgment clear.
- Before handing the draft to WeChat article design, run the Humanizer-style polish pass as an editorial gate. The polished draft should read less like a generated outline and more like a considered research argument, while preserving the evidence boundary.

## Resources

- Detailed note structure: [references/reading-note-template.md](./references/reading-note-template.md)
- Input-mode promises: [references/reading-input-modes.md](./references/reading-input-modes.md)
- Writing lenses: [references/reading-writing-modes.md](./references/reading-writing-modes.md)
- Domain defaults: [references/reading-domain-focus.md](./references/reading-domain-focus.md)
- Copyable starter markdown: [assets/book-note-template.md](./assets/book-note-template.md)
