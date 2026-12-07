---
icon: lucide/git-branch
---

# Repo and development workflow

## In short

The move to Horizon is a fresh start for the codebase, so it's the right time to set up **how we work**, not just what we build. Today the repo works for one developer, but a lot of it is inherited from Dawn or set up by hand. Before we hire a second front-end developer, we want a setup where **the tools catch mistakes, every change is reviewed, and the docs and changelog keep themselves up to date**.

Estimated effort: **7–10 developer days**, done at the start of the Foundations phase so everything after it benefits.

## Where we are today

What we found in the theme repo (`manmadebrand/manmade`):

- **CI is Dawn's, not ours.** The workflows run Shopify's old Theme Check action and Lighthouse on every push, using outdated action versions. There's also a Shopify contributor-licence (CLA) check that only applies to Shopify's own Dawn repo, and a one-off scheduled merge for a single pull request.
- **Pull request and issue templates are Dawn's.** They mention Dawn release notes and Shopify's theme store.
- **Theme Check has rules turned off** (missing translations among them) and isn't required to pass.
- **Most commits are automatic.** About 185 of the last 300 commits are "Update from Shopify" commits made when someone saves in the theme editor. Our own commits mostly use conventional prefixes (`feat:`, `fix:`), but nothing enforces it.
- **No changelog or version numbers.**
- **`CLAUDE.md` is 547 lines**, mostly about the design system, written for Dawn, and points to a folder on one person's computer (`~/Documents/DS`).
- **The docs site** (this site) already rebuilds automatically when its own repo changes, but it's a separate repo, so theme changes don't update it.

## What we'd set up

### 1. Coding standards and formatting

- **Prettier with Shopify's Liquid plugin** formats Liquid, CSS, JavaScript and JSON the same way for everyone, so reviews focus on what changed, not on spacing.
- **Theme Check** (Shopify's linter) runs with Shopify's recommended rules and as few exceptions as possible. The skeleton theme keeps zero exceptions, which is a good target.
- **Editor setup** checked into the repo: recommended VS Code extensions (Shopify Liquid), shared settings and an `.editorconfig`.
- **Pre-commit checks** (with a tool such as Lefthook) run formatting and Theme Check on changed files before each commit.
- **A short coding guide** in the repo: block-first structure, naming (`ds-` for design system), translations for every customer-facing string, `routes.*` for links, CSS and JavaScript in `assets/`, and LiquidDoc (`{% doc %}`) headers on every block and snippet.

### 2. Automated checks on every pull request (CI)

| Check | What it catches |
|---|---|
| **Theme Check** through Shopify CLI (replacing the old action) | Liquid errors, missing files, missing translations, accessibility and performance warnings |
| **Prettier check** | Unformatted code |
| **Pull request title check** | Titles that don't follow conventional commits (see below) |
| **Preview theme** | Each pull request is uploaded as an unpublished preview theme, and a link to it is posted on the pull request so reviewers can click through. The preview is deleted when the pull request closes. |
| **Lighthouse** (pull requests only, not every push) | Performance and accessibility drops, measured on the preview theme against a budget |

Checks are **required to pass** before merging.

### 3. Branches, reviews and the theme editor

The trickiest part of a Shopify repo is that **the theme editor writes to GitHub too**: every save becomes a commit on the connected branch. We keep that working without it fighting our code changes:

- **Write down which branch connects to which theme** on each store (today `main`, `develop` and the live "Manmade - Dawn" theme are all connected).
- **`main` stays connected to the live theme**, as Shopify recommends. Developers work on short-lived branches and merge through pull requests.
- **Pull before you merge:** a branch must be up to date with `main` (including the latest theme editor saves) before it can merge, so code changes never overwrite content.
- **Branch protection** on `main`: no direct pushes, at least one approving review once the second developer joins, and all checks green.
- **`CODEOWNERS`** so the right person reviews design system, product page and checkout-sensitive files.
- **Squash merges** so each pull request becomes one clean commit.
- **New pull request template:** what changed and why, screenshots or the preview link, testing steps (both stores, mobile and desktop), and a "docs updated?" checkbox.

### 4. Conventional commits, versions and the changelog

- **Conventional commits on pull request titles** (`feat:`, `fix:`, `refactor:`, `chore:`, with an optional area such as `feat(pdp):`). Checking the title rather than every commit means the automatic "Update from Shopify" commits don't break anything.
- **Release Please** (a GitHub tool) reads those titles and keeps a **release pull request** open with the next version number and `CHANGELOG.md` entries. Merging it tags a release and updates the theme version in `settings_schema.json`.
- The changelog is **also published on this docs site**, so non-developers can see what shipped and when.

### 5. Documentation that updates with every pull request

We already have the docs site, and it rebuilds whenever its repo changes. We'd connect it to the theme repo:

- **Every merged theme pull request triggers a docs update.** A GitHub Action runs Claude Code on the merged change and opens a **docs pull request** with the suggested updates (for example a new block's settings, or a changed decision). A person reviews and approves it, so nothing is published unchecked.
- **Block and snippet reference pages** are generated from the LiquidDoc headers in the code, so the reference never drifts from the code.
- **The "docs updated?" checkbox** on the pull request template is the human backstop.

### 6. `CLAUDE.md` and AI tooling

- **Rewrite `CLAUDE.md` for Horizon**, shorter and focused on rules that aren't obvious from the code, the way the skeleton theme's `AGENTS.md` does it: non-negotiables, the live theme guardrails we already have, how the theme editor sync works, and the commands to run.
- **Move design system detail** into the design system's own docs and link to it, instead of a path on one machine.
- **Add an `AGENTS.md`** with the same rules, so other AI tools read them too.
- **Add Shopify's Dev MCP server** to the project setup. It gives Claude Code Shopify's current docs and validates generated Liquid with Theme Check as it writes.
- **Shared Claude Code settings** in the repo (allowed commands, the "never touch the live theme" rule), so the second developer gets the same guardrails.

### 7. Onboarding a second developer

- **README** with a 15-minute setup: install Shopify CLI, get a store login, run `shopify theme dev` against a development theme (never the live one).
- **Their own access**: a staff account on both stores and a Theme Access password for the CLI, so no one shares logins.
- **`CONTRIBUTING.md`**: branch naming, the pull request flow, how to test on both stores, and how releases work.
- **Secrets in GitHub**, never in the repo: store URLs, Theme Access tokens and the Lighthouse token.

## Effort

| Work | Effort |
|---|---|
| Clean out Dawn's CI, templates and the one-off workflow | ½ day |
| Prettier, Theme Check rules, editor setup, pre-commit checks, coding guide | 1–1½ days |
| CI: Theme Check, formatting, title check, preview themes, Lighthouse on pull requests | 2–3 days |
| Branch protection, CODEOWNERS, pull request template, documenting the theme editor sync | ½–1 day |
| Release Please, changelog and versioning | ½–1 day |
| Docs automation (Claude Code action, generated block reference) | 1–1½ days |
| `CLAUDE.md` / `AGENTS.md` rewrite and Dev MCP setup | ½–1 day |
| README, `CONTRIBUTING.md` and access setup | ½ day |
| **Total** | **7–10 days** |

## Questions to settle

1. **Which branches are connected to which themes** on each store today, and which can we retire?
2. **One repo or two for docs?** Keep the docs site in its own repo (the automation opens pull requests there), or move it into the theme repo? A separate repo keeps the theme repo clean for Shopify's GitHub integration.
3. **Who reviews** until the second developer starts? (For example, a required self-review checklist plus the automated checks.)
4. **Which Lighthouse budget** do we hold the line at? Best to measure the current theme first.

??? note "Technical details and sources"
    - Current workflows: `.github/workflows/ci.yml` (`shopify/lighthouse-ci-action@v1`, `shopify/theme-check-action@v1`, `actions/checkout@v3`, on every push); `cla.yml` (`Shopify/shopify-cla-action`); `auto-merger.yml` (scheduled squash-merge of PR #10, date-guarded to 2026-12-01). `.theme-check.yml` disables `MatchingTranslations` and `TemplateLength`. `.prettierrc.json` exists without the Liquid plugin dependency (no `package.json`).
    - Commit history (last ~300 on `main`): 185 by `shopify[bot]` ("Update from Shopify for theme …" from `Manmade - Dawn`, `manmade/main`, `manmade/develop`).
    - Theme Check runs through Shopify CLI (`shopify theme check`); Theme Check 2.x moved into the CLI and the VS Code extension. [Theme Check docs](https://shopify.dev/docs/api/shopify-cli/theme/theme-check) · [Migrate to Theme Check 2.x](https://shopify.dev/docs/storefronts/themes/tools/theme-check/migrate)
    - GitHub integration: admin edits commit to the connected branch and can't be turned off; keep `main` published and use other branches for campaigns. [Shopify GitHub integration](https://shopify.dev/docs/storefronts/themes/tools/github) · [Version control best practices](https://shopify.dev/docs/storefronts/themes/best-practices/version-control)
    - Preview themes in CI: `shopify theme push --unpublished --json` with a Theme Access password, then post the preview URL; `shopify theme delete` on close.
    - Dev MCP: `claude mcp add --transport stdio shopify-dev-mcp -- npx -y @shopify/dev-mcp@latest`. [Shopify AI Toolkit / Dev MCP](https://shopify.dev/docs/apps/build/devmcp) · [Dev MCP supports Liquid](https://shopify.dev/changelog/dev-mcp-now-supports-liquid)
    - Docs site: this repo's `.github/workflows/docs.yml` already builds with Zensical and deploys to GitHub Pages on push to `main`, so the committed `site/` folder isn't needed.
