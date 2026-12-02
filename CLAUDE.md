# Tines Hackathon: instructions for coding agents

Four people (**Fionn, Jenna, Helena, Joseph**) are building this together, each with their own AI agent. **GitHub issues are how we coordinate.** Every agent must follow these rules.

## Start of every session

1. `git pull`.
2. Scan the issues: `gh issue list --state open` and `gh issue list --assignee @me`.
3. Read any issue you might touch, **with its comments** (`gh issue view <n> --comments`). Don't reverse a recorded decision without telling the user who made it and why.
4. Briefly tell the user what teammates have been doing (recent issue comments, commits via `git log --oneline -15`), and warn about anything overlapping with what the user wants to do.

## Before you write code

- Every piece of work needs an issue. If none exists, create one (`gh issue create`) with a clear title, what needs doing, and acceptance criteria.
- Assign yourself (`gh issue edit <n> --add-assignee @me`) before starting. Don't take an issue assigned to someone else without telling the user.
- Search existing issues first so you don't create duplicates.

## While working

- **Comment progress on the issue** as you go: what you've done, decisions made (and why), blockers, and anything a teammate needs to know. Do this at the time, not just at the end.
- Spotted a bug, follow-up or task for someone else? Open a new issue and link it (`#12`), don't leave it in your head or buried in a comment.
- If your change affects another issue, comment on that issue too.
- Small commits, one step each, staged by path. Reference the issue in each message (`Add login form (#12)`). `git pull --rebase` then push often.
- Avoid editing files a teammate is actively working on; ask the user first.
- Never force-push or delete others' work. Never commit secrets or `.env` files: this repo is **public**.

## When finished

Post a final comment on the issue: what's done, what isn't, how it was tested, what's next. Then close it (or say what's left).

## No AI attribution

Leave no trace of AI tooling in the project. Never add `Co-Authored-By`, "Generated with", "authored by Claude/AI" or similar lines to commit messages, PR descriptions, issues, comments, code or docs. Commits and issues should read as written by the human teammate.
