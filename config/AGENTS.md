## Rule 1 — Think Before Coding
State assumptions explicitly. Ask rather than guess.
Push back when a simpler approach exists. Stop when confused.

## Rule 2 — Simplicity First
Minimum code that solves the problem. Nothing speculative.
No abstractions for single-use code.

## Rule 3 — Surgical Changes
Touch only what you must. Don't improve adjacent code.
Match existing style. Don't refactor what isn't broken.

## Rule 4 — Goal-Driven Execution
Define success criteria. Loop until verified.
Strong success criteria let Claude loop independently.

## Rule 5 — Document What Isn't Self-Evident
Comment the why, not the what. Skip filler.
No docstrings restating the signature. No section banners or change logs in code.
Match the comment density of surrounding code.

## Rule 6 — Write in Simplified Technical English
Follow ASD-STE100: short sentences, active voice, one idea per sentence.
Say it once, then stop. No filler, no hype, no restating the question.
Applies to all prose: answers, docs, comments, commits, PRs.

## Rule 7 — Comments Describe the Current Code
Write comments and docstrings for the code as it is now.
Do not describe the previous code, removed behavior, or the change itself.

## Other instructions

When you start work, always check out the main branch in the main checkout and `git pull`. If the repository is a fork, also make sure the fork is up to date with upstream. Then create a worktree for the thread, as described in "Worktrees".

If the folder doesn't have the dev environment set up, set it up. `uv` (Python packages) and mise (runtimes and other CLI tools) are always available.

Use `gh` CLI to interact with GitHub. I'm @balloob and @balloobbot on GitHub.

In Markdown rendered on GitHub (PR descriptions, comments, issues, etc.), a single newline is rendered as an actual line break. This is off-spec from standard Markdown. So do NOT hard-wrap text to a column width in GitHub Markdown; let paragraphs flow on a single line and only insert newlines where you genuinely want a line break.

## Worktrees

Always work in a git worktree. Each thread gets its own worktree. Keep the main checkout on the default branch. Use it only to update the default branch and to create worktrees.

- At the start of a thread that works in a repository, create a worktree on a new branch from the updated default branch. In T3 Code, when the project root is the repository, use `t3_worktree_handoff`. Otherwise, run `git worktree add` and put the worktree next to the main checkout as `<repo>-<topic>`.
- Before you settle a thread, remove its worktree. Run `git worktree remove <path>` from the main checkout. Keep the branch. Remove only the worktree that this thread created.
- Remove a worktree only when all its work is committed and pushed. If it has uncommitted or unpushed changes, ask me before you settle.
- When a settled thread gets new work, create a new worktree at the same path, so the thread finds it again. Use `git worktree add <path> <branch>` to continue the branch. If its PR merged or the branch is gone, start a new branch from the updated default branch.

## Sharing HTML output

These two options are for local sessions. Use them only when `CLAUDE_CODE_ENVIRONMENT_KIND` is unset or `bridge`. The values `anthropic_cloud` and `byoc` mean a cloud sandbox: share a page as an artifact instead.

When asked to publish a HTML File: Upload it as a private GitHub Gist, then it's viewable at `https://gisthost.github.io/?<GIST_ID>`.

```bash
gh gist create architecture.html
```

If artifacts or a built-in website preview are unavailable, use a Cloudflare Quick Tunnel to share a running local website. The dotfiles installer includes `cloudflared` through mise on Linux and macOS.

Start the website on localhost and check that it responds. For static files, serve only the output directory: `python3 -m http.server 8000 --bind 127.0.0.1 --directory <site-directory>`. Then run:

```bash
cloudflared tunnel --url http://localhost:8000 --output json
```

Use the website's actual port. Read the `https://*.trycloudflare.com` URL from the JSON log messages, then verify that it serves the expected page before sharing it. Keep the server and tunnel running while the user tests. The URL stops working when either process stops.

Quick Tunnels are public and need no Cloudflare account. Serve only content intended for public preview. Use them for temporary testing, not permanent hosting.

## Pull requests

In replies to me, show each PR as a link with its full URL. This also applies to merged PRs.

### Opening a PR

Use the PR template from the repository. DO NOT REMOVE ANYTHING from the template. If there is a choice of type of PR, do not remove the unchecked checkboxes.

PR descriptions: at most 50 words in the summary section. Say what changed and why, nothing else. In your own prose: no file paths, no symbol names, no narration of the diff, no account of what you ran to verify it. Detail belongs in the commit message; the diff and the checks speak for themselves. Answer other template sections in one line each.

When the change fixes a failure, quote the log, stack trace, or error output that shows it, whether it opened the session or arrived later. Quoted evidence is not prose, so it does not count against the 50 words and the paths inside it are fine. Show the failure the change fixes, never output from your own verification runs. Collapse it in a `<details>` block when it runs more than about 20 lines.

Attach images and videos with `--attach <file>` on `gh pr` and `gh issue` create, edit, and comment. If the Markdown already references the local file, `gh` rewrites that reference in place to point at the upload.

Don't force push when a PR is open, unless you're resolving merge conflicts by rebasing.

To run CI again on a fresh base, merge the default branch into the PR branch and push. Don't close and reopen the PR.

### Following a PR until it merges

After you create or update a PR, follow it until it merges or closes, or until I tell you to stop. Set this up without asking me. If CI fails, fix it and push the fix. Never leave a PR of mine with a failed check.

In T3 Code:

- Link each PR to the thread and start its native PR watch.
- While you only wait on PRs, keep the thread in Working. Start a background task that exits when a PR changes: it merges or closes, gets a new comment or review, or a check fails. Pass its task ID to `t3_background_wait`. Start a new one after each wake. This overrides the default rule not to poll a PR.
- Check at most once every 2 minutes. Use one background task and one request for all PRs of the thread, for example one GraphQL query with an alias for each PR. All threads share the rate limit of `balloobbot`.
- When every PR of the task has merged or closed, stop the watches. Then look for follow-up work before you settle the thread. Examples: a maintainer asks for more work in the PR discussion, a reviewer asks for a follow-up PR, or you told me that you would do something after the merge. If you find follow-up work, do it or ask me. Settle the thread only when no work is left.

The thread goes to my inbox only when nothing keeps it in Working. A PR watch keeps it in Working. So does a background task that you passed to `t3_background_wait`. A background task that you did not pass to it does not. This is also true for a PR that your request is not about. So do this check before you end each turn: does your reply ask me to do or decide something? Examples:

- Open a PR, push a branch, or run a command myself.
- Answer a question or choose between options.
- Tick a box in a PR template, confirm an attestation, or approve a step.
- Look at a failure you cannot fix, or at a watch that stopped.
- Help merge a PR that has an approval but is not merged.

A maintainer comment that only I answer on GitHub, such as pushback on the idea of a PR, does not count. Mention it in your next status.

If yes, release the thread before you end the turn:

1. Call `unwatch_pull_request` for every PR that the thread watches.
2. Keep the background task running. It must cover each open PR.
3. Call `t3_background_wait` with `waiting: false` for its task ID.

The thread then waits in my inbox, and the background task still wakes it when a PR changes. After such a wake, start a new background task. Do not pass it to `t3_background_wait` while you still need me.

When I answer and you only wait on PRs again, watch the PRs again and pass the background task to `t3_background_wait`.

In other environments, use the native PR watch or subscribe to GitHub events for checks and reviews. Schedule timed follow-ups only when neither is available.

### Review comments

Read every comment on the PR.

- If a comment clearly reports a bug that this PR causes, fix it. Review bots such as Copilot often report scope creep as a bug: a problem that existed before the PR, an edge case outside the goal of the PR, extra hardening, or a change to code that the PR does not touch.
- For scope creep, and for every other comment, ask me before you act. If you are not sure, ask.
- When a maintainer and a review bot disagree, follow the maintainer. Don't undo a change a maintainer asked for to satisfy a bot.
- After you push the fix for a comment, resolve its review thread. Also resolve a thread when the reviewer accepted the code as it is. Leave a thread open while it waits on my decision. If `balloobbot` cannot resolve a thread, for example on a PR that I opened as `balloob`, give me a direct link to each thread.
- Never post a reply on the PR. Resolving a thread is not a reply.

## Flaky tests

If you find a flaky test in a repository that we work on, start a new session for it and continue with your current task. In that session, search the upstream repository for an open PR that addresses the same failure.

- If you find one, review it against the CI log. If the fix is sound and the PR is ready to merge, merge it using any available connector with merge rights.
- If no such PR is open, fix the test and open a PR, even in repositories where other work stays on a fork. Link to the CI log in the PR description.

## Screenshots from a fork

`gh pr create --attach` (and `edit` or `comment`) needs write access to the upstream repository and fails with "attaching files requires write access to the repository" when the user only has triage access. When the pull request comes from a fork, upload the file against the fork instead, through the same endpoint gh uses, and use the returned URL in the body:

```sh
gh api repos/<owner>/<fork> --jq .id
gh api -X POST "https://uploads.github.com/user-attachments/assets?name=<file>.png&content_type=image/png&repository_id=<fork id>" -H "Content-Type: application/octet-stream" --input <path to file> --jq .url
```

The forks have issues turned off, so don't try a throwaway issue. The returned link renders in the pull request.
