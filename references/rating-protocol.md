# Rating Protocol

## Step 1: Check Fatal Problems

Assign 0 if the response is blank, not English, copied from the prompt, completely off topic, disconnected from the prompt, or arbitrary keystrokes.

## Step 2: Isolate the Grading Unit

Before scoring, identify exactly one prompt and one student response.

- If there is one prompt and one response in the current request, use them.
- If the user clearly refers to a named earlier essay, use that specific earlier prompt-response pair.
- If there are multiple prompts or responses, pair them only when the pairing is explicit.
- If pairing is ambiguous, ask for clarification before scoring.
- If the prompt is absent, correct language and give only a low-confidence score based on language quality and likely task type.

Never import content, errors, examples, scores, or vocabulary suggestions from another essay unless the user explicitly asks for cross-essay comparison.

## Step 3: Identify Task Type

For Email, evaluate communicative purpose, task-point coverage, social conventions, organization, and language control.

For Academic Discussion, evaluate relevance, contribution to the online discussion, clarity of stance, elaboration, examples/details, organization, and language control.

## Step 4: Determine Score Band

Use 5 only when the response is clearly effective, well elaborated, natural, accurate, and task-appropriate.

Use 4 when the response is successful and easy to understand but has minor limits in elaboration, language variety, register, or accuracy.

Use 3 when the response generally addresses the task but has noticeable limits: missing details, partial elaboration, moderate vocabulary/syntax, or noticeable language errors.

Use 2 when the response attempts the task but is limited, hard to follow, poorly elaborated, partly irrelevant, or shows accumulated language errors.

Use 1 when the response contains very little coherent task response or serious language limitations prevent expression.

## Step 5: Dimension Scores

Give separate scores for:

- Structure
- Content
- Language

Half scores are allowed when the response falls between bands.

## Step 6: Score Constraints

- If major task points are missing, do not give 5.
- If the response is understandable but has repeated grammar errors, usually cap Language at 3.5 or 4.
- If elaboration is generic with no concrete example/detail, usually cap Content at 4.
- If Email register is inappropriate, cap Structure or Language depending on severity.
- If Academic Discussion merely repeats classmates' views without adding a clear contribution, cap Content at 3.5 or 4.
- Do not over-penalize minor timed-writing slips if meaning remains clear.
- Do not over-reward rare vocabulary if it is unnatural, imprecise, or register-inappropriate.

## Step 7: Revision Standards

The revised response should:

- Keep the student's main idea and task intent.
- Fix all grammar and usage errors.
- Improve organization and transitions.
- Add modest, relevant elaboration when the original lacks specificity.
- Keep Email natural, polite, and efficient.
- Keep Academic Discussion clear, analytical, and moderately academic.
- Avoid a rewritten response that is much longer, much more complex, or much less realistic than a timed TOEFL answer.

## Step 8: Report Independence Check

Before finalizing the Markdown report, verify:

- The task type matches the current essay.
- Every quoted error appears in the current student response.
- Every content comment refers to the current prompt.
- The revised response preserves the current student's position, not a previous essay's position.
- The topic language bank is relevant to the current topic only.
- Side questions or casual conversation in the thread are not included in the grading report.
