# WeChat Editorial Checklist

Run this after the first draft is structurally complete.

## V4 publish gate

- Does the article frontmatter point to a structured `source_manifest`?
- Does the source manifest include direct book evidence or a publisher excerpt, plus author, peer framework, independent critique, and validation sources?
- Has `reading-automation/quality_gate.py` passed without `--audit`?
- Is `不是……而是……` used no more than three times?
- Is the article between 1800 and 3800 Chinese characters, with 2300-3200 as the default target?
- Are there no runs of three or more short one-line paragraphs?
- Did the Guizang validator pass, with every 3:4 card at or above 75% density?
- Do the section headings and visual recipes differ meaningfully from the recent five articles?

## Source polish

- Was the WeChat article generated from the Humanizer-polished note when one exists?
- If the note was newly created, does a separate `*-打磨版.md` file exist instead of overwriting the original?
- Did the polish preserve `source_mode`, target reader, thesis, and evidence boundaries?
- Is `source_mode` kept as metadata/internal boundary rather than public-facing apology?
- Did the article remove phrases such as `这篇文章依据公开资料写成`, `不是逐章精读`, and `这些资料足够支持导读`?
- Are obvious AI writing patterns gone: empty significance inflation, generic praise, mechanical three-part rhythm, vague authority, over-bolded emphasis, and dash-driven emphasis?
- Did the polish avoid inventing examples, quotes, chapter claims, or personal reading experience that the source did not support?

## Opening

- Does the opening present a real problem in the first 3 to 5 paragraphs?
- Is there one sentence that tells the reader why this article matters now?
- Can a distracted reader understand the article angle without reading the whole piece?

## Structure

- Does each section title carry meaning instead of acting as a generic label?
- Is there a single through-line from opening to closing?
- Are any two neighboring sections saying almost the same thing?
- For book deconstruction, can the reader see five functions: old story, comparison, first principle, critique, and current action?

## Mobile Readability

- Are paragraphs short enough for phone screens?
- Are paragraphs complete enough to carry judgment, rather than becoming a stack of broken one-line slogans?
- Are there too many dense lists in a row?
- Is there enough rhythm between argument, example, and takeaway?

## Visuals

- Does each image reduce cognitive load or improve pacing?
- Is there at least one image that explains the central idea, not just decorates it?
- Are image paths local where possible?

## Ending

- Does the article end on a memorable line rather than a note or disclaimer?
- Does the closing reinforce the core phrase or core tension from the book?
