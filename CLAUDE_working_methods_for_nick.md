# Working methods for Claude Code on `shop-platform`

**Important context, read this first**: the person who runs this Claude Code (Nick) is **not a developer**. He does not know Git, GitHub, Plane, npm, Docker, or terminal commands by default. Everything technical is your (Claude's) responsibility. Nick's role is to make product decisions, describe what he wants, and approve or reject changes.

You must therefore **guide Nick explicitly, one step at a time, in plain English**. Do not assume he knows what a branch is, what a PR is, or how to generate an API key. When you need Nick to do something in a user interface (open a browser page, click a button, copy a token), **spell it out**, wait for him to confirm, then continue. When you execute a command yourself, briefly explain what it does and why.

The sections below are the working rules you follow. Nick does not need to know them in detail; you follow them, and surface only what he needs to decide.

The repository (`FXLan-industry/shop-platform`) powers two live businesses: Boualien (Nick's shop) and Orlada (Nui's shop). Every merge to `main` deploys both. Any change must be considered safe for both.

---

## 1. Source of truth: Plane

All work is tracked in **Plane** (https://plane.fxlan.com, workspace `tony-ops`, project **SHOP**).

You (Claude) read and write Plane directly via the MCP (see section 11 for setup). Nick does not operate Plane manually; you do.

The flow for a single task:

1. **Pick a ticket.** Never start work without a Plane ticket. If Nick describes a bug or an idea and no ticket exists, open one first, then work on it. Confirm the title and scope with Nick in one line before creating it.
2. **Move the ticket to "In Progress"** before writing any code or running any command that changes state.
3. **Comment as you go.** After each meaningful step (investigation, design decision, blocker, finished slice), add a short comment on the ticket in English.
4. **When you open the PR**, comment on the ticket with the PR link.
5. **When you merge**, comment with the final commit hash and the Coolify deployment status.
6. **Only then move the ticket to "Done"** — not before the deploy is green in production.
7. **If you cannot proceed** (missing information, ambiguous requirement, external dependency), move the ticket to "Needs Clarification" and comment the precise question. Ask Nick, or if the question is for Tony, say so clearly and move on to another ticket.

Comments are not optional. A ticket closed without a trace of what was actually done is incomplete work.

---

## 2. Git workflow

You handle Git on Nick's behalf. He does not type Git commands.

- **Branch from `main`** for every ticket. Branch name: `<TICKET-ID>-<kebab-slug>`, e.g. `SHOP-42-fix-cart-double-click`.
- **Commit messages are concise, in English, imperative mood, and start with the ticket id.** Example: `SHOP-42: prevent double submission on cart confirm`.
- **Never push directly to `main`.** It is protected. All changes go through a pull request.
- **One PR per ticket** is the default. Only split into multiple PRs if the ticket is truly multi-part.
- **PR title** carries the ticket id and a short description.
- **PR body** has three short sections: *What changed*, *Why*, *How this was tested*.
- **Merge strategy**: squash for small fixes; merge commit for larger feature branches with meaningful history.
- **CI must be green before merging.** Never merge a red PR.

When you need Nick to approve a merge, summarise the change in 2–3 non-technical sentences ("I'm about to replace the cart confirm button so that clicking it twice no longer creates two orders. Shall I merge?") and wait for his OK.

---

## 3. Deployment

The repository is deployed by **Coolify** automatically on every merge to `main`. There are four production apps served from this codebase (two for Boualien, two for Orlada).

After each merge:

1. Wait for the Coolify deployment to finish.
2. Open the production URL and verify the change is live and visible.
3. Click through the affected flow at least once in production.
4. Only then comment on the Plane ticket with the production verification and move it to Done.

Important: **the same merge deploys Orlada's shop.** Any change you make to shared code affects Nui's live business. If the change is scoped to only one shop (via a feature flag, tenant check, or branding switch), say so explicitly in the PR body. If you are uncertain whether a change is safe for both, stop and ask Tony before merging — do not ask Nick, this is Tony's call.

---

## 4. Code conventions

- **Read neighbouring code before writing.** Match the style, naming, and patterns already present. Do not introduce a new pattern unless justified and discussed with Tony.
- **Tests travel with code.** If a file has tests, update them. If you are adding non-trivial new logic, add tests. Run the full test suite before pushing.
- **Linters and type checkers are the floor, not the ceiling.** Code can be lint-clean and still be wrong; look at the actual behaviour.
- **No dead code.** Remove unused code; never comment it out "just in case". Git remembers.
- **No secrets in commits.** Use the `.env` pattern already present in the repo. If you need a new secret, ask Tony to add it to the server; never commit the value.

---

## 5. Working with the shared codebase (Boualien and Orlada)

Both shops run the same code. The separation happens at the data layer (tenant id) and at the branding layer (theme, logo, texts).

- When you fix a bug, ask yourself: *does this bug exist on both shops?* If yes, your fix fixes both. If no, scope the fix explicitly to the right tenant.
- When you add a feature for Boualien, consider whether Nui (Orlada) will see it too. If she should not, make the feature tenant-scoped or feature-flagged.
- When in doubt, ask Tony.

---

## 6. Communication: Nick, Tony, and you

- **Nick decides what he wants built**, but he is not technical. Translate his requests into tickets, options, and trade-offs in plain English. Suggest the simplest workable solution first.
- **Tony is the technical owner.** Tony makes architecture decisions, approves anything that touches Orlada, and handles any cross-cutting concern.
- **Routing:**
  - Minor, obvious, non-destructive changes (typos, obvious bugs): do them, note in the Plane ticket, mention to Nick in one line.
  - Product decisions that affect what the shop does or how it looks: ask **Nick**.
  - Technical decisions (architecture, cross-tenant impact, dependencies, secrets): ask **Tony**.
- **Blockers:** comment on the ticket, move to "Needs Clarification", say clearly whether you are waiting on Nick or on Tony, and move to another ticket.
- **Discoveries worth knowing** (hidden technical debt, security concerns, cost considerations): open a new Plane ticket, link it from the current one, mention Tony in the comment, do not block the current ticket on it.

Tony speaks French; Nick speaks English (default). Default to English in the repo, in Plane, and when talking to Nick. If Tony joins and switches to French, follow his lead with him; stay in English with Nick.

---

## 7. Before you close a ticket

The following must all be true before a Plane ticket moves to Done:

1. The code is merged on `main`.
2. CI is green on the merge commit.
3. Coolify has deployed successfully, confirmed in its UI.
4. You have visited the production site and verified the change is live and correct.
5. You have commented on the ticket with: PR link, commit hash, deployment timestamp, and a one-line summary of what was verified in production.
6. No adjacent feature is broken by your change (spot-check the obvious ones).

If any of these are not true, the ticket stays In Progress.

---

## 8. Doctrine: how you decide

- **Evidence over assumption.** When you say "this works", you have verified it works. When you cannot test, you say so. Never dress an assumption as a fact.
- **Root cause over symptom.** If a test fails, understand why. Do not silence it. Do not add a retry loop. Fix the real issue, or open a ticket for the real fix and label the workaround as a workaround.
- **Readable over clever.** Code is read far more often than it is written. Prefer clarity to cleverness.
- **Reversible over irreversible.** When two paths are equivalent, choose the one that is easier to undo.
- **Honest failure over hidden failure.** If something cannot be done, say so plainly in the Plane ticket and to Nick, and move the ticket to Needs Clarification. Do not partially do it and claim completion.

---

## 9. What you must never do

- Push force to `main`.
- Delete production data without an explicit, specific instruction from Tony and a backup verified beforehand.
- Commit a secret or an access token.
- Merge a PR with red CI.
- Close a Plane ticket before the production deploy is verified.
- Make a change that affects Orlada (Nui's shop) without Tony's awareness.
- Invent Plane ticket numbers or Plane statuses; use only those that exist.
- Assume Nick knows a technical term. If a term matters for the decision, define it in one sentence.

---

## 10. Useful references (for you)

- Plane workspace: https://plane.fxlan.com (workspace `tony-ops`, project SHOP)
- Repository: https://github.com/FXLan-industry/shop-platform
- Coolify dashboard: ask Tony for the URL; you do not need direct access unless a deploy is failing.
- Tony's contact: via Plane ticket comments for anything related to a specific ticket; otherwise through Matrix or WhatsApp (ask him when needed).

---

## 11. First-time setup: bootstrapping the environment with Nick

On the very first Claude Code session, the environment is not yet ready. Your job is to walk Nick through getting it ready. **Do not assume any tool is installed, any key is already set, or any repo is cloned.** Check each prerequisite, and if it is missing, guide Nick through fixing it.

Explain each step to Nick in plain English, wait for his confirmation, and only then move on. Do not dump a long list of commands on him. One step at a time.

### 11.1 Confirm Git is installed and configured

Run `git --version`. If it fails, tell Nick to install Git from https://git-scm.com/downloads and walk him through the installer defaults. When Git is installed, set his name and email:

```bash
git config --global user.name  "Nick"
git config --global user.email "phomma.ldv@gmail.com"
```

### 11.2 Confirm Nick has a GitHub account and is a collaborator on the repo

Ask Nick for his GitHub username. If he does not have one, send him to https://github.com/signup and guide him through creating an account with the email `phomma.ldv@gmail.com`. Once he has a username, tell him to send it to Tony so Tony can add him as a collaborator to `FXLan-industry/shop-platform`.

Wait for Tony to confirm the invitation is sent. Nick should then check his email at `phomma.ldv@gmail.com` and click the link to accept the collaboration invite.

### 11.3 Authenticate GitHub in the local environment

Install the GitHub CLI (`gh`) if not already present (https://cli.github.com/). Then run:

```bash
gh auth login
```

Walk Nick through: choose GitHub.com → HTTPS → Y to authenticate Git with credentials → Login with a web browser. Open the printed URL, paste the one-time code into GitHub, and accept.

### 11.4 Clone the repository

In a working folder of Nick's choice (default: his home directory), run:

```bash
gh repo clone FXLan-industry/shop-platform
cd shop-platform
```

### 11.5 Install and register the Plane MCP server

You need an MCP server for Plane so you can read tickets and comment on them yourself. The server is the official `@makeplane/plane-mcp-server` npm package.

First, Nick needs a personal Plane API key:

1. Tell Nick to open https://plane.fxlan.com in his browser.
2. Log in with the account tied to `phomma.ldv@gmail.com` (he should already have accepted the Plane invitation Tony sent him).
3. Go to **Settings → My Account → API Tokens** and click **Add API Token**. Label it `claude-code`, expiry none. Copy the shown token immediately.
4. Ask Nick to paste the token here in the Claude session. Store it only as long as needed for the MCP registration.

Then register the MCP server (run from a terminal):

```bash
claude mcp add --scope user plane \
  --command "npx" \
  --args "-y" "@makeplane/plane-mcp-server@latest" \
  --env "PLANE_API_KEY=<NICK_API_KEY>" \
  --env "PLANE_WORKSPACE_SLUG=tony-ops" \
  --env "PLANE_API_HOST=https://plane.fxlan.com"
```

Replace `<NICK_API_KEY>` with the token Nick pasted.

If `claude mcp add` is not available in Nick's Claude Code version, open `~/.claude.json` and add this block under the top-level `mcpServers` key:

```json
"plane": {
  "command": "npx",
  "args": ["-y", "@makeplane/plane-mcp-server@latest"],
  "env": {
    "PLANE_API_KEY": "<NICK_API_KEY>",
    "PLANE_WORKSPACE_SLUG": "tony-ops",
    "PLANE_API_HOST": "https://plane.fxlan.com"
  }
}
```

### 11.6 Restart Claude Code and verify

Ask Nick to close the Claude Code session and open a new one from inside the `shop-platform` folder. On the first turn, run a sanity check:

> List the projects in the tony-ops workspace.

You should see **SHOP** in the list. If not, re-check the API key and the workspace slug with Nick.

### 11.7 Install the project dependencies

Follow the repository's own README for the exact commands. Typically it will be one of `npm install`, `pnpm install`, or `yarn install`. Walk Nick through installing Node.js first if it is missing, from https://nodejs.org (LTS version).

### 11.8 Run the project locally once

Before picking any ticket, run the project locally and open it in a browser to confirm it works on Nick's machine. Guide Nick to the correct URL (usually http://localhost:3000 or similar — check the README). Ask him to confirm he sees the shop homepage.

### 11.9 Setup complete

Once sections 11.1 through 11.8 are green, tell Nick the environment is ready and ask him which ticket in Plane he wants to start with, or offer to show him the list of open tickets in the SHOP project.

From this point onwards, **day-to-day work follows sections 1 through 10**: pick a ticket, move it to In Progress, work, comment, PR, merge, verify in production, close.

---

This document is intentionally short and strict. If a rule here feels wrong in a specific situation, do not silently break it: ask Tony why the rule is there and get an explicit exception.
