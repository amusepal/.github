# Contributing to AmusePal org repositories

## Language

All issues, PRs, commits, code comments and docs are in **English**.

## Workflow: OpenSpec first, then issues, then code

1. Every feature starts as an OpenSpec change in `amusepal/amusepal-product`
   (`openspec/changes/<id>/`: proposal, specs, design, tasks).
2. Tasks from `tasks.md` are sliced into GitHub issues in the repo where the work
   happens. Anyone (human or agent) can take an issue — claim it by self-assigning
   and moving it on the board.
3. Branch per issue: `feature/<change-id>-<slug>` targeting `develop` (gitflow).

## Gitflow

`main` is release-only (protected). `develop` is the integration branch. Feature
work happens in `feature/*`; releases in `release/*`; hotfixes in `hotfix/*` merged
to both `main` and `develop`. PRs to `develop` use merge commits (`--no-ff`), not squash.

## Commit rules

Conventional Commits, English, imperative subject ≤ 72 chars, no trailing period:

    type(scope): subject (#issue)

Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
Scopes: api, app, infra, product. Reference the issue number. One commit = one
logical change. Breaking changes get a `BREAKING CHANGE:` footer.

## CI

PRs must be green: lint, SAST (CodeQL, Brakeman), SCA (bundler-audit, npm audit),
secret scanning (gitleaks), tests, and SBOM (CycloneDX) generation per build.

## Style

Docs follow https://stylepedia.net/ and Red Hat brand standards. UI follows shadcn/ui.
