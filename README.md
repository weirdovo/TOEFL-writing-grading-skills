# TOEFL Writing Rater

An agent skill for grading and feedback on **NEW TOEFL Writing** tasks:

- **Write an Email**
- **Write for an Academic Discussion**

Paste a prompt and your response; the agent returns a single Markdown report with an estimated score, dimension breakdown, error list, revision advice, a revised draft, and topic-related language you can reuse.

## What you get

- Estimated **0–5 score** in terms of structure / content / language
- Full grammar, spelling, and usage error list
- Concise revision strategy and a **revised version** of your answer
- Reusable vocabulary, viewpoints, and sentence patterns for the topic

Feedback is in **Chinese by default**. Ask for English if you prefer.

## How to use

1. Install or copy this folder into your agent's skills directory. The exact path depends on your tool—for example, `~/.cursor/skills/` or `~/.codex/skills/`.
2. In chat, send the **task prompt** and your **response** together.
3. Ask for scoring, correction, or revision—for example: *“Rate this TOEFL email response.”*

For multiple essays in one thread, label each prompt–response pair clearly so the agent grades the right one.

## Project layout

```
toefl-writing-rater/
├── SKILL.md                      # Agent workflow and output rules
└── references/
    ├── official-rubrics.md       # Task-specific rubrics
    ├── language-standards.md     # Vocabulary, register, naturalness
    ├── rating-protocol.md        # Scoring steps and bands
    └── feedback-template.md      # Report structure
```

## Disclaimer

Scores are **estimates** for practice and learning. This skill does not replicate official ETS scoring or e-rater.
