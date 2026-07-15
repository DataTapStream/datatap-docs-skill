# datatap-docs

An [Agent Skill](https://www.anthropic.com/news/skills) for integrating against the
**DataTapStream API** — authentication, endpoints, request/response schemas, workflows,
and integration guides, grounded on the real docs and OpenAPI specs.

Install it into any coding agent that supports the Agent Skills format (Claude Code,
and others) and it gains deep, current knowledge of the DataTap API when you're
writing integration code.

## Install

Copy this repo into your project's skills directory:

```bash
git clone https://github.com/DataTapStream/datatap-docs-skill.git .claude/skills/datatap-docs
```

Or with the [`skills` CLI](https://github.com/anthropics/skills):

```bash
npx skills add DataTapStream/datatap-docs-skill
```

## Staying current

This skill is **compiled automatically** from DataTapStream's live docs and OpenAPI
specs — it isn't hand-written and doesn't go stale. Every time the docs change, it's
recompiled and republished here.

## What's inside

- `SKILL.md` — the skill manifest (name, description, and a reference index).
- `references/` — the ingested docs pages and OpenAPI specs (public + premium + admin),
  carried through verbatim rather than paraphrased, so an agent reading this skill sees
  the real API surface.

Questions about the DataTap API itself: [info@datatapstream.com](mailto:info@datatapstream.com).
