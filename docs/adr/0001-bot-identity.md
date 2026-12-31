# 1. A bot opens pull requests, a person approves them

Date: 2026-12-30

## Status

Accepted.

## Context

Claude Code used Jon's GitHub access, so GitHub saw Jon as the author of its pull requests. Nobody can approve their own pull request, so no approval could be required.

## Options

- **Machine account:** free, and both local and cloud sessions can use it. It is one more account to look after.
- **GitHub App:** needs a private key and short-lived tokens, and we found no documented way for cloud sessions to act as it.

## Decision

Use a machine account, `mostlybirds-bot`. The bot opens the pull request and assigns Jon once checks pass. Jon approves or requests changes on GitHub. Auto-merge may be turned on only where that approval is required. The assistant never merges directly.

Commits and pull requests don't mention the assistant, because the accounts already show who did what. The bot opens the pull request, so the automation is visible there. Commits carry Jon's name, because he reviews the code and is responsible for it.

## How to set it up

**Repository**

- Give the bot Write, never Admin.
- Add a branch ruleset on the default branch: 1 approval, code owner review, dismiss stale approvals, with a bypass for repository admins on pull requests only.
- Name the person, not the bot, in `CODEOWNERS`.
- Turn off attribution in `.claude/settings.json`: `commit` and `pr` set to `""`, `sessionUrl` set to `false`.

**Computer**

- Sign `gh` and git in as the bot. Keep no full login for the person.
- For personal repositories, use a fine-grained token that can't write to the organization.

**Cloud sessions**

- Connect GitHub as the bot.
- Set `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME` and `GIT_COMMITTER_EMAIL` to the person's.

## Consequences

- Where the ruleset is in place, the bot's pull requests need the person's approval. Admins can still bypass it.
- The person's own pull requests need the admin bypass.
- Cloud commits made this way aren't marked Verified.
- The bot can't push to repositories it hasn't been given. It can still fork public ones.
