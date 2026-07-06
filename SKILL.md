---
name: toefl-writing-rater
description: Rate and give concise Markdown feedback on TOEFL Writing responses, especially Write an Email and Write for an Academic Discussion. Use when the user asks for TOEFL writing scoring, correction, revision advice, grammar diagnosis, vocabulary improvement, rewritten drafts, topic language accumulation, or rubric-based feedback for new TOEFL email or academic discussion tasks.
---

# TOEFL Writing Rater

## Workflow

1. Identify the task type: Write an Email or Write for an Academic Discussion.
2. Isolate the current grading unit: one prompt plus one student response. In a long thread, do not reuse an earlier prompt or response unless the user clearly refers to it.
3. Read the prompt and the student's response. If the prompt is missing, still correct language, but mark scoring confidence as Low and avoid strong claims about task completion.
4. Apply `references/official-rubrics.md` for task-specific scoring.
5. Apply `references/language-standards.md` internally to judge vocabulary, register, naturalness, and task-appropriate style. Do not paste this theory into the final report unless the user explicitly asks about scoring standards.
6. Apply `references/rating-protocol.md` to assign an estimated 0-5 score and dimension scores.
7. Output one Markdown document using `references/feedback-template.md`.

## Output Rules

- Default to Chinese feedback. If the user asks for English feedback, write the report in English.
- Output a single Markdown document, not multiple files, unless the user asks to save it.
- Keep the report concise and readable. Avoid over-fragmented bullets.
- Do not claim to replicate official ETS scoring or e-rater. Use "estimated score" rather than "official score."
- Do not produce a separate "perfect essay" as the main learning artifact.
- Include a revised version of the student's response after a short revision strategy analysis.
- Include topic-related reusable language, viewpoints, and sentence patterns after the revised response.
- List every grammar, spelling, word-form, agreement, tense, article, punctuation, and collocation error found in the student response.
- If there are many language errors, use a compact table and add a short pattern summary.
- Keep non-grammar comments grouped into natural paragraphs.
- Preserve the student's core position and task intent when revising. Improve clarity, correctness, elaboration, register, and organization without making the rewritten response unrealistically ornate.

## Thread Robustness

- Treat each grading request as independent by default, even when the user has submitted several essays in the same thread.
- Bind the report only to the prompt and response explicitly supplied in the current request, attachment, or clearly named earlier item.
- If the current request contains multiple prompts or multiple responses, produce separate Markdown reports for each pair unless the user asks for a combined comparison.
- If the prompt-response pairing is ambiguous, ask a brief clarification before scoring. If the user only wants language correction, proceed but mark scoring confidence as Low.
- Do not mix topic details, errors, scores, rewritten sentences, or vocabulary banks across different essays in the same conversation.
- Ignore unrelated conversational turns, logistics, or side questions when generating the grading report unless the user explicitly asks to incorporate them.
- Make every Markdown report self-contained: include the task type, score, confidence, and enough task context to identify which essay is being graded.

