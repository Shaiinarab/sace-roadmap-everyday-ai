---
type: AgentInstructions
title: SACE Everyday AI — repository instructions
status: active
verified: 2026-12-25
---

# Agent instructions — SACE Everyday AI

## Project identity

This is an independent SACE student-learning project. It is not an official page or representative of Zand Institute or another institution. Any venue, sponsorship or institutional partnership mentioned in proposals remains unconfirmed until separately approved.

## Canonical sources

- content/: curriculum, session plans and proposal content.
- web/templates/: Go-rendered HTML templates.
- web/ts/: browser enhancements compiled by TypeScript.
- web/static/vendor/runtime/: locally vendored htmx 4 runtime and extensions.
- scripts/vendor-assets.mjs: reproducible asset download script.
- wants/README.md and wants/wants.json: research-task protocol.

Do not duplicate canonical curriculum content in templates or README. Update the source and rendered presentation together.

## Pinned toolchain

- Go 1.27.5 (go.mod language version 1.27.0 plus toolchain go1.27.5)
- TypeScript 7.1.2
- htmx 4.0.2
- Node.js 24
- Production site: GitHub Pages static export
- Local application/container: Go server

## Build and verification

```bash
npm ci
npm run typecheck
npm run check:htmx
go build ./...
go vet ./...
go test ./...
npm run vendor
go run ./cmd/server freeze dist
```

The vendor command downloads and pins the htmx runtime/extensions and font assets. The published HTML must not depend on remote runtime scripts or stylesheets.

## htmx 4 rules

- Use htmx 4 attributes and event names; do not copy htmx 2 examples.
- Run the pinned upgrade checker after changing templates.
- Keep progressive enhancement: the quiz and key forms must remain usable without JavaScript where their native POST fallback is defined.
- Keep SSE behavior aligned with the vendored hx-sse extension and test reconnect/error paths.

## UX, accessibility and privacy

- Preserve Persian RTL; isolate English identifiers, code, URLs and numeric values.
- Use semantic HTML, keyboard access, visible focus and screen-reader status announcements.
- Keep local fonts and static assets; do not add third-party runtime CDN dependencies.
- Do not upload student records, API keys, private source code or institutional data to public AI services.
- Avoid claims about available rooms, equipment, grants, institutional approval or service access unless verified.

## Documentation and research tasks

Before filling a wants item, read this file, README.md, AI-LEARNING.md and wants/README.md. Claim one open item, write only to its declared target_path, cite primary sources with URLs and access dates, and mark unverified availability/cost as OPEN. Research-only tasks must not change product code.
