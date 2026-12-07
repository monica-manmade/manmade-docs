---
icon: lucide/git-branch
---

# Repo and development workflow

Horizon is a fresh start for the codebase, so it's the time to set up **how we work** as well as what we build. We'll hire a second front-end developer, and the foundation should be in place before they join. Today our CI, pull request templates and Theme Check settings are leftovers from Dawn, most commits are automatic theme editor saves, there's no changelog, and `CLAUDE.md` is long and tied to one person's machine.

| Area | What we set up |
|---|---|
| **Coding standards** | Prettier with Shopify's Liquid plugin, Theme Check with Shopify's recommended rules, shared editor settings, pre-commit checks and a short coding guide |
| **CI on every pull request** | Theme Check, formatting, a pull request title check, a **preview theme link** for reviewers, and Lighthouse for performance. All required to pass. |
| **Conventional commits and changelog** | Pull request titles like `feat(pdp): …`, an automatic `CHANGELOG.md` and version numbers, also published on this site |
| **Docs that keep up** | Every merged pull request opens a docs pull request (drafted by Claude Code, approved by a person); block reference generated from the code |
| **AI tooling** | A shorter `CLAUDE.md` and `AGENTS.md` for Horizon, Shopify's Dev MCP server, and shared Claude Code guardrails |
| **Onboarding** | README with a 15-minute setup, `CONTRIBUTING.md` |

About **3–5 days**, done as its own phase before Foundations.
