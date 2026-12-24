---
type: AgentInstructions
okf_version: "0.3"
title: (Go app — no static index.html title) — agent instructions
description: Per-repo agent harness for sace-roadmap-everyday-ai (Uni roadmap folder everyday-AI). Pointer-style; the Uni spine at ../../AGENTS.md and the sace-roadmap skill hold the standards.
tags: [sace, uni, instructions, okf, everyday-AI]
status: active
verified: 2026-12-11
---

# (Go app — no static index.html title) — agent instructions

Repo `sace-roadmap-everyday-ai` (folder `association/roadmaps/everyday-AI/`, independent git clone — the Uni
workspace is not one repo, so there is no workspace-level undo here).

## Read first (pointers, do not rediscover)

- `../../AGENTS.md` — Uni spine: pathway standard, fonts standard, file/git safety.
- `../../README.md` — taxonomy authority (naming `sace-<kind>-<subject>`).
- `../../docs/2026-12-11-sace-status.md` — live state + checks actually run.
- `../../wants/wants.md` — things the owner must supply; never invent them.
- `../../.agents/skills/sace-roadmap/SKILL.md` — the sace-roadmap skill.

## Local quirks (verified 2026-12-11)

- SPECIAL — Go application, not a static page: cmd/, internal/, web/, go.mod, Dockerfile, render.yaml. No assets/sace-pathway.css — the static pathway/fonts pattern does not apply.
- Fonts: already self-hosted in web/static/fonts/ — do not add assets/fonts.css here.
- Verify: go build ./... / go test ./... (only what you touched).
## Safety (full rules in ../../AGENTS.md)

- Never hard-delete; never bulk `sed -i`; `write_file` replaces whole files —
  append via str_replace/python and `wc -l` after.
- Never print tokens/`.env` values. Push only on explicit ask, small commits, no force-push.
- `media/technofan/` (Uni root) belongs to another agent: top-level `ls` only.

## Verify (only what you touched)

- Run the repo-local check above; report honestly what ran and what did not —
  never claim a check that did not run.
- Frontmatter: every concept `.md` needs parseable YAML + non-empty `type`.
