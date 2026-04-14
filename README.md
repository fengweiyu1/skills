# Resume Rewrite Skill

A Claude Code skill that rewrites, diagnoses, and optimizes **Data Engineering** resume bullet points — making them achievement-oriented, HR-friendly, and ATS-compatible.

## Features

- **Diagnose Mode** — Paste your resume bullets, get a diagnostic table with issue codes and rewritten versions
- **Raw Input Mode** — Describe your work in plain language (supports Chinese), and the skill generates polished English bullets
- **JD Match Mode** — Compare your resume against a job description, get a keyword coverage report and alignment suggestions
- **Interview Prep Mode** — Deep-dive into finalized bullets with Thinking Process story skeletons and scenario-based questions across 4 interview rounds (HR, Technical, System Design, Leadership)

## Install

```bash
claude install-skill /path/to/resume-rewrite.skill
```

Or install directly from this repo:

```bash
claude install-skill https://github.com/fengweiyu1/skills/raw/main/resume-rewrite.skill
```

## Usage

Once installed, the skill triggers automatically when you:

- Paste resume bullets or describe work experience
- Say things like "帮我改简历", "rewrite my resume", "帮我看看这个JD", "帮我押题"
- Share a job description for matching

## What's Inside

The `.skill` package contains:

| File | Purpose |
|---|---|
| `SKILL.md` | Core skill logic — entry routing, diagnostic rules, rewriting rules, output formats |
| `references/terminology.md` | HR power verbs, jargon-to-HR translation tables, ATS keyword checklists |
| `references/interview-prep.md` | Thinking Process story framework and scenario-based question generator |

## License

MIT
