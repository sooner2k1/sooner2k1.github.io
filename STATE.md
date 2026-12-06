# AppSite State

What is true now, for any agent resuming this project. Keep it under 8 KB. Replace, don't append:
finished items leave this file in the same task (history stays in git and `docs/ai-handoffs/`).
Rules: the shared workspace protocol, project-state section.

Last updated: 2026-12-06 by Claude

## Current focus

- None. The site only serves redirects to sfnlab.com for old app links.

## Live state (verify before acting)

- <https://sooner2k1.github.io/>, `/claimcaddy/support/` and `/claimcaddy/privacy/` redirect to sfnlab.com. Last verified 2026-12-06; `curl -s https://sooner2k1.github.io/claimcaddy/privacy/ | grep url=`.
- The repo is public. Every commit uses the GitHub noreply identity, never a personal name or email.

## Decisions

- 2026-12-06: history was rewritten to the noreply identity and the repo was deleted and recreated so GitHub no longer serves the old commits by SHA. Pages is legacy build from `main` at `/`. If the repo is ever recreated again, re-enable Pages with `gh api -X POST repos/sooner2k1/sooner2k1.github.io/pages -f 'source[branch]=main' -f 'source[path]=/'`.
- 2026-12-06: do not put workspace paths, internal repo names, or incident details in this repo. Everything here is public.
