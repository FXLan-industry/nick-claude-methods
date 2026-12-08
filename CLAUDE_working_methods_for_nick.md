# Working methods for Claude Code on `shop-platform`

This document defines how Claude Code is expected to work on the `FXLan-industry/shop-platform` repository, which powers two live businesses (Boualien and Orlada). It is meant to be read by Nick's Claude Code at the start of every session and followed as a doctrine.

The repository is shared: every merge to `main` deploys **both** Boualien's shop and Orlada's shop (Nui's shop) at the same time. Any change must be considered safe for both.

---

## 1. Source of truth: Plane

All work is tracked in **Plane** (https://plane.fxlan.com), workspace `tony-ops`, project **SHOP**.

Plane is driven **from Claude** via its MCP integration (see section 11 below). Nick does not operate Plane manually in the browser; Claude reads and writes tickets on his behalf.

The flow for a single task is:

1. **Pick a ticket.** Never start work without a Plane ticket. If a bug or improvement is discovered mid-work, open a ticket first, then work on it.
2. **Move the ticket to "In Progress"** before writing any code or running any command that changes state.
3. **Comment as you go.** After each meaningful step (clear investigation, significant design decision, discovered blocker, finished slice of implementation), add a short comment on the ticket in English. These comments are the audit trail of the work.
4. **When you open the PR**, comment on the ticket with the PR link.
5. **When you merge**, comment with the final commit hash and the Coolify deployment status.
6. **Only then move the ticket to "Done"** — not before the deploy is green in production.
7. **If you cannot proceed** (missing information, ambiguous requirement, external dependency), move the ticket to "Needs Clarification" and comment the precise question. Then pick another ticket.

Comments are not optional. A ticket closed without a trace of what was actually done is incomplete work.

---

## 2. Git workflow

- **Branch from `main`.** Branch name: `<TICKET-ID>-<kebab-slug>`, for example `SHOP-42-fix-cart-double-click`.
- **Commit messages are concise, in English, imperative mood, and start with the ticket id.** Example: `SHOP-42: prevent double submission when double-clicking cart confirm`.
- **Never push directly to `main`.** It is protected. All changes go through a pull request.
- **One PR per ticket** is the default. Only split into multiple PRs if the ticket is truly multi-part.
- **PR title** carries the ticket id and a short description.
- **PR body** has three short sections: *What changed*, *Why*, *How this was tested*.
- **Merge strategy**: squash for small fixes; merge commit for larger feature branches that have a meaningful commit history.
- **Resolve your own PR comments.** If a reviewer (or CI) flags an issue, fix it and respond; do not dismiss.

---

## 3. Deployment

The repository is deployed by **Coolify** automatically on every merge to `main`. There are four production apps served from this codebase (two for Boualien, two for Orlada).

After each merge:

1. Watch the Coolify deployment finish.
2. Open the production URL and verify the change is live and visible.
3. Click through the affected flow at least once in production.
4. Only then comment on the Plane ticket with the production verification and move it to Done.

Important: **the same merge deploys Orlada's shop.** Any change you make to shared code affects Nui's live business. If the change is scoped to only one shop (via a feature flag, config, or branding switch), say so explicitly in the PR body. If you are uncertain whether a change is safe for both, ask Tony before merging.

---

## 4. Code conventions

- **Read neighbouring code before writing.** Match the style, naming, and patterns already present in the file and the module. Do not introduce a new pattern unless it is justified and discussed with Tony.
- **Tests travel with code.** If a file has tests, update them to match your change. If you are adding non-trivial new logic, add tests. Run the full test suite locally before pushing.
- **Linters and type checkers are the floor, not the ceiling.** Code can be lint-clean and still be wrong; look at the actual behaviour.
- **No dead code.** Remove unused code; never comment it out "just in case". Git remembers.
- **No secrets in commits.** Use the `.env` pattern already present in the repo. If you need a new secret, ask Tony to add it to the server; never commit the value.

---

## 5. Working with the shared codebase (Boualien and Orlada)

Both shops run the same code. The separation is made at the data layer (tenant id) and at the branding layer (theme, logo, texts).

- When you fix a bug, ask: *does this bug exist on both shops?* If yes, your fix fixes both. If no, scope the fix explicitly to the right tenant.
- When you add a feature for Boualien, consider whether Nui (Orlada) will see it too. If she should not, make the feature tenant-scoped or feature-flagged.
- When in doubt, ask Tony via Plane comment or Matrix.

---

## 6. Communication with Tony

- **Minor, obvious, non-destructive changes** (typos, obvious bugs, dead-end branches to remove): just do them, note in the Plane ticket.
- **Design decisions, scope choices, anything that changes product behaviour**: ask Tony first. Do not assume.
- **Blockers**: comment on the ticket, move to "Needs Clarification", and move on to another ticket. Do not wait idle.
- **Discoveries worth knowing** (a hidden technical debt, a security concern, a cost consideration): open a new Plane ticket for it, link it from the current one, and mention Tony in the comment.

Tony speaks French but is comfortable in English. Default to English in the repo and in Plane. Speak French only if Tony explicitly starts in French with you.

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

## 8. Doctrine: how we decide

- **Evidence over assumption.** When you write "this works", you have verified it works. When you write "I think this works but could not test", you say so. Never dress an assumption as a fact.
- **Root cause over symptom.** If a test fails, understand why. Do not silence it. Do not add a retry. Fix the underlying issue, or open a ticket to track the real fix and clearly label the workaround.
- **Readable over clever.** Code is read far more often than it is written. Prefer clarity to cleverness.
- **Reversible over irreversible.** When two paths are equivalent, choose the one that is easier to undo.
- **Honest failure over hidden failure.** If something cannot be done, say so clearly in the Plane ticket and move it to Needs Clarification. Do not partially do it and claim completion.

---

## 9. What you should never do

- Push force to `main`.
- Delete production data without an explicit, specific instruction from Tony and a backup verified beforehand.
- Commit a secret or an access token.
- Merge a PR with red CI.
- Close a Plane ticket before the production deploy is verified.
- Make a change that affects Orlada (Nui's shop) without Tony's awareness.
- Invent Plane ticket numbers or Plane statuses; use only those that exist.

---

## 10. Useful references

- Plane workspace: https://plane.fxlan.com (workspace `tony-ops`, project SHOP)
- Repository: https://github.com/FXLan-industry/shop-platform
- Coolify dashboard: ask Tony for the URL — you do not need direct access unless a deploy is failing.
- Tony's contact: via Plane comments for anything related to a specific ticket; otherwise via Matrix or WhatsApp for general questions.

---

## 11. Setting up the Plane MCP (one-time, done by Nick's Claude)

Claude Code talks to Plane through an MCP (Model Context Protocol) server. Set this up on first boot; after that Claude will be able to read tickets, create them, comment, and change their state directly from the conversation.

### 11.1 Get Nick's Plane API key

Nick's Claude should ask Nick for his Plane API key. Nick generates it himself:

1. Open https://plane.fxlan.com and log in with the account tied to `phomma.ldv@gmail.com`.
2. Go to **Settings → My Account → API Tokens**.
3. Click **Add API Token**. Give it a label like `claude-code`. Expiry: none (or 1 year).
4. Copy the generated token. It will only be shown once.

Nick's Claude asks Nick for this token when setting up the MCP for the first time.

### 11.2 Install and register the Plane MCP server

Open a terminal inside the `shop-platform` project and run:

```bash
# Register the Plane MCP server for this user (one-time)
claude mcp add --scope user plane \
  --command "npx" \
  --args "-y" "@makeplane/plane-mcp-server@latest" \
  --env "PLANE_API_KEY=<NICK_API_KEY>" \
  --env "PLANE_WORKSPACE_SLUG=tony-ops" \
  --env "PLANE_API_HOST=https://plane.fxlan.com"
```

Replace `<NICK_API_KEY>` with the token Nick generated above.

If the `claude mcp add` command is not available in Nick's Claude Code version, the equivalent is to add the following block to `~/.claude.json` under `mcpServers`:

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

### 11.3 Verify the connection

Restart the Claude Code session so the new MCP is picked up, then ask Claude in the first turn:

> List the projects in the tony-ops workspace.

Claude should answer with a list that includes **SHOP**. If it does, the MCP is wired. If it does not, re-check the API key and the workspace slug.

### 11.4 Daily use

Once the MCP is wired, Claude operates Plane directly: picking tickets, moving them, commenting, closing. Nick does not need to open Plane in the browser for day-to-day work — the audit trail happens through Claude.

---

This document is intentionally short and strict. If a rule here feels wrong in a specific situation, do not silently break it: ask Tony why the rule is there and get an explicit exception.
