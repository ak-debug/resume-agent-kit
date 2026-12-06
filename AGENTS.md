# AGENTS.md

This repository is a resume-authoring workspace, not an application codebase. Agents working here optimise for factual accuracy, a recruiter-friendly voice, ATS compatibility and low-risk edits.

## Mandatory first step

Before writing, editing, tailoring or reviewing any resume text, summary, skills line, LinkedIn text or experience-record wording, load the `resume-writer` skill (`.agents/skills/resume-writer/SKILL.md`; if your agent cannot load skills, read that file directly) and read `profile/brand.md`. The skill is the canonical persona, tone, bullet formula and self-review checklist. Subagents doing resume work must load it too.

Slash commands (OpenCode and Claude Code): `/resume <task>`, `/resume-review <file>`, `/add-fact <fact>`. In other agents, ask in plain words, e.g. "use the resume-writer skill to review my master resume".

## Layout

- `profile/brand.md`: who the person is, strengths in order, headline numbers, approved wording, framing limits, names to keep off resumes.
- `profile/`: contact and overview, skills, education and certifications, projects, recognition, open questions.
- `experience/<employer>/`: `role.md` plus one file per customer, project or initiative. Each file starts with a "Resume-Ready Summary" (what it is, role, results, tools, approved bullets) followed by background notes.
- `career_log/<year>.md`: dated facts and decisions. Newer entries win over older notes.
- `evidence/`: an index of proof (certificates, praise emails, links) and where it is stored. Never store confidential employer or customer material.
- `job_search/`: target roles, one record per job, one record per actual application, templates.
- `resumes/templates/`: the LaTeX template. `resumes/master/`: broad master resumes. `resumes/applications/`: job-specific versions.
- `tasks/lessons.md`: corrections from the user turned into rules. Read it at the start of resume work.

## Source of truth

- Fact files (`profile/`, `experience/`, `career_log/`) are the only source for resume content. Resumes derive from them, never from memory.
- The user's own account in chat is a valid source. Record it in the right fact file and the career log immediately, then use it.
- Resolve conflicts by date and user confirmation; do not keep two competing current claims.

## Collaborative workflow

1. Start from the job description; map each requirement to evidence (strong, partial, missing).
2. Ask the user numbered questions before building: facts to confirm, framings to approve, numbers that would strengthen a line.
3. For each gap, propose a concrete action the user can finish before applying (certification, project, writeup, measurable result). Items the user commits to may appear on the resume only if tracked on a "complete before applying" checklist.
4. Draft in the approved voice, self-review, compile, check the PDF.
5. End with three lists: questions, actions before applying, claims that depend on answers.

## Framing latitude

- Best-light framing of real facts is expected: strong verbs, generous but honest scope, confident outcomes. Do not shrink the person's work or argue them down.
- Never invent employers, titles, customers, dates, certifications, tools or numbers.
- Do not list weaknesses or gaps on the resume; raise them only in the questions and action lists.

## Build and check

- Compile: `pdflatex -interaction=nonstopmode -halt-on-error -output-directory=resumes resumes/<name>.tex` (use the subfolder path for files in `master/` or `applications/`).
- Text check: `pdftotext -layout <pdf> -`
- Visual check: `pdftoppm -png -r 60 <pdf> <tmpdir>/<name>`, then read each page image.
- YAML, if any: `yamllint <file>`.

## Style

- Markdown: ATX headings, short sections, scannable bullets, backticks for files and commands.
- LaTeX: single column, packages from the template only, escape `%`, `&`, `_`, `#`.
- File names: lowercase with underscores; ATS resumes start with `ats_`, e.g. `ats_acme_devops_engineer.tex`.

## Privacy

This repository holds personal data. Keep your own copy private. Never commit confidential employer or customer material, internal documents, source code or credentials. Internal-only names stay off external resumes (see `profile/brand.md`).
