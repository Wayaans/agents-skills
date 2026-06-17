# Open Skills

A small collection of agent skills for coding workflows.

## Skills

- `goal-driven-development` — define verifiable goals and checks before implementation.
- `orchestrated-implementation` — coordinate implementation with subagents, reviews, and final verification.

## Install

Install all skills from this repository:

```bash
npx skills add <owner>/<repo> --skill '*'
```

Install one skill:

```bash
npx skills add <owner>/<repo> --skill goal-driven-development
```

Before publishing, test locally from the repo root:

```bash
npx skills add . --list
```

## Structure

```text
skills/
  <skill-name>/
    SKILL.md
```

Each skill lives in its own directory and includes a `SKILL.md` file with `name` and `description` frontmatter.
