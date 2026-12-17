---
name: github-bot-pull-requests
description: Open pull requests from a bot machine account's fork, then follow feedback by polling. Use when an agent should propose a change to a repo it must not be able to write to directly.
---

# GitHub bot pull requests

The agent works as a separate machine account that only has a fork. It can push branches to the fork and open PRs, but it structurally cannot write to the upstream repo or damage main. The human reviews and merges — on top of the loop, not inside it approving each step.

## Before committing

Check `git config user.name` / `user.email` in the clone. Worktrees share the main clone's config, so a wrong identity there silently authors every commit under an unlinked name. (This bit us once: the clone was `AI <ai@local>`.) The bot's name, noreply email, and token location are configuration — look them up, never hardcode them into notes or commits, and keep the token out of logs and command lines; read it from its file inside the script that needs it.

Push over HTTPS with the bot token. Verify once that the token authenticates as the bot, can push to the fork, and cannot push upstream — that boundary is the whole safety property. Use the API directly rather than approval-gated tooling; per-call approval prompts put the human back inside the loop.

## Opening the PR

- Branch names get a `bot/` prefix.
- Work in a throwaway worktree so the human's clone and untracked files stay untouched; remove it when done.
- Sweep the diff for personal identifiers and secrets before pushing, especially to a public repo.
- Open the PR via the API as the bot, with `maintainer_can_modify` set so the human can push fixes straight onto the branch. Drafts for throwaway or proof-of-concept PRs.
- Subscribe the bot to the PR at creation, via the GraphQL `updateSubscription` mutation. The REST endpoint needs a notification thread ID that doesn't exist yet, and an unsubscribed bot gets no alerts — the human's comments land in silence. (Also bit us once.)

## Following up

Poll the API — comments, reviews, head SHA, check runs — and diff against saved state so each change is reported once. No email or webhook needed. Before pushing anything new, check the head SHA: the human may have pushed commits onto the branch, and a force-push would erase them.

CI sitting at `action_required` means it's waiting on the human's approve-and-run click (first-time contributor). No bot API call clears it; just say so. Real failures get fixed on the same branch and rechecked without asking each time.

Report with the PR link first, then what still belongs to the human: merging, closing a throwaway, that click.
