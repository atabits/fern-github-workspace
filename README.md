# Fern GitHub Workspace (`com.fern.github-workspace`)

Official two-way **GitHub Workspace** plugin for [Fern](https://github.com/atabits/fern) built with TypeScript and JSX (`@fern/sdk`).

## Features

- **Sidebar Workspace (`SegmentedTabs`):**
  - **Assigned Issues** — open issues assigned to you
  - **Review Requests** — open pull requests awaiting your review
  - **My PRs** — your open pull requests
  - **Notifications** — unread GitHub notifications with single-item Mark Read and Mark All Read
- **Two-Way Sync with Fern Tasks:**
  - **Repositories -> Lists** (`fern.lists`) with automatic color assignment and `fern.meta("list", id, "github", ...)` linkage
  - **GitHub Labels -> Tags** (`fern.tags`) preserving your personal Fern tags with an optional tag prefix
  - **Markdown Checkboxes (`- [ ]` / `- [x]`) -> Native Task Checklist** (ignoring fenced code blocks and HTML comments)
  - **Clean Task Notes** — sync linkage stays in `fern.meta("task", id, "github", ...)` with no metadata clutter in task descriptions
  - **Task Completion -> Close GitHub Issue** (`task.completed`, never auto-closes PRs) with optional confirmation and closing comment via `beforeTaskComplete`
  - **Optional Reopen** (`task.reopened`) -> reopen GitHub Issue
  - **Background Sync** via `fern.timers.setInterval` with `ETag` (`If-None-Match`) conditional requests so `304 Not Modified` responses do not consume GitHub API rate limits
- **In-App Inspection & Quick Actions:**
  - Native `<Markdown>` rendering for descriptions and comments
  - **CI Checks** (GitHub Actions Check Runs + legacy Commit Statuses) and diff stats for PRs
  - Quick commenting modal via `openModalView` (with recent comments and optional close-on-comment)
  - **To Today** button to create/update a linked Fern task scheduled for today
  - Command Search provider (`gh:`) and commands (`GitHub: Sync Workspace Now`, `GitHub: Sign in with OAuth 2.0`, `GitHub: Sign out of OAuth 2.0`, `GitHub: Open URL in Browser`)
- **Zero-Secret-Exposure Auth:**
  - **Fine-Grained PAT** (`type: "secret"`, injected by Fern's Rust host via `Authorization: Bearer ${secret:token}`; raw tokens are never exposed to plugin JS)
  - **OAuth 2.0 Loopback** (`fern.oauth.authorize` with `http://127.0.0.1:18481/callback`, PKCE, and automatic refresh-token rotation)

## Setup

Install from Fern's **Settings -> Plugins -> Browse** catalog (`atabits/fern-plugins`), or build and install locally:

```bash
npm ci
npm run typecheck
npm run build
npm test
npm run install:fern
```

To install into an isolated Fern data directory:

```bash
FERN_DATA_DIR=/tmp/fern-dev npm run install:fern
```

Then open **Settings -> Plugins -> Installed** in Fern, approve the plugin's permissions, and configure authentication:

1. **Fine-Grained PAT (recommended):**
   - Create a GitHub token with `Issues: Read & Write`, `Pull requests: Read & Write`, `Commit statuses: Read`, `Checks: Read`, and `Notifications: Read & Write` (or Classic PAT with `repo`, `notifications`, `read:user`).
   - Paste the token into **Personal Access Token (PAT)** in plugin settings.
2. **OAuth 2.0 (optional):**
   - Register callback URL `http://127.0.0.1:18481/callback` in your GitHub OAuth App or GitHub App.
   - Select **OAuth 2.0 (Loopback)** in plugin settings, configure **OAuth Client ID** (and **OAuth Client Secret** if required), and run **GitHub: Sign in with OAuth 2.0**.

## Packaging for `fern-plugins`

```bash
npm run build
npm run pack
```

This builds `dist/plugin.zip` (deterministic archive with POSIX paths) and prints its lowercase SHA-256 checksum for `atabits/fern-plugins`.

## Note on `@fern/sdk`

This repository vendors a snapshot of `@fern/sdk` under `vendor/fern-sdk/` (from `atabits/fern/sdk/fern-sdk`) so `npm run typecheck`, `npm run build`, and `npm test` run completely standalone with no external registry dependency.

## License

MIT (see [LICENSE](LICENSE)).
