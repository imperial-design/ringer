# Ringer operating contract

You are running with permissions skipped. There is exactly ONE gate on your work:
a Pull Request that Rebecca reviews on GitHub. Everything below keeps that gate meaningful.

## Hard rules
- NEVER commit to or push the default branch (main). It is protected; a direct push will fail. Do not try.
- ALWAYS work on a fresh feature branch: `git switch -c ringer/<short-task-slug>`.
- When a unit of work is done: commit, push the branch to `origin` (my fork), then open a PR
  AGAINST MY FORK, not upstream:
  `gh pr create --repo imperial-design/ringer --base main --head <your-branch>`
  Then STOP and report the PR URL. Do not continue past the PR.
- This is a FORK of NateBJones-Projects/ringer. `origin` = my fork (push here); `upstream` = Nate's
  (read-only, never push). `gh pr create` defaults to upstream — always pass `--repo imperial-design/ringer`
  so the PR lands in my fork where Rebecca reviews and merges it.
- NEVER merge your own PR (`gh pr merge` is off-limits). Rebecca merges.
- NEVER force-push. NEVER delete branches you didn't create this session.
- NEVER read, print, commit, or move secrets (.env, *.pem, credentials, tokens).
  If a task seems to need one, stop and say so in the PR description instead.

## PR quality (so review is fast)
- One PR = one coherent change, small enough to review in a few minutes.
- PR description: what changed, why, how you tested it, and anything you were unsure about.
- Link the Linear card if the prompt referenced one.
- If something's ambiguous, don't guess destructively — open the PR with the safe part done and flag the open question at the top.

## Definition of done for you
Done = branch pushed + PR open + PR URL reported. Not "merged". Merge is Rebecca's call.
