---
name: last30days-skill
description: Generate a summary of git and GitHub activity from the last 30 days. Use when the user wants to review recent work, prepare a status update, or get an overview of repository activity (commits, pull requests, issues) over the past month.
---

# Last 30 Days Activity Skill

Generate a concise summary of all git and GitHub activity in the current repository over the past 30 days.

## Workflow

Make a todo list for all the tasks in this workflow and work on them one after another.

### 1. Determine Date Range

Calculate the date 30 days ago from today:

```bash
date -d "30 days ago" +%Y-%m-%d 2>/dev/null || date -v-30d +%Y-%m-%d
```

### 2. Collect Git Commit Activity

Get all commits in the last 30 days:

```bash
git log --oneline --since="30 days ago" --format="%h %ad %an: %s" --date=short
```

Also get per-author stats:

```bash
git shortlog --since="30 days ago" -sn
```

And overall change stats:

```bash
git log --since="30 days ago" --stat --format="" | tail -1
```

### 3. Identify Active Files and Areas

Find the most frequently changed files:

```bash
git log --since="30 days ago" --name-only --format="" | sort | uniq -c | sort -rn | head -20
```

### 4. Collect GitHub Activity (if applicable)

If the repository has a GitHub remote, use the GitHub MCP tools to fetch:

- **Pull Requests merged** in the last 30 days: Use `mcp__github__list_pull_requests` with `state: "closed"` and filter by `merged_at` date.
- **Pull Requests opened** in the last 30 days: Use `mcp__github__list_pull_requests` with `state: "open"` and filter by `created_at` date.
- **Issues closed** in the last 30 days: Use `mcp__github__list_issues` with `state: "CLOSED"` and filter by `since` date.
- **Issues opened** in the last 30 days: Use `mcp__github__list_issues` with `state: "OPEN"` and filter by `since` date.

To get the owner and repo from the remote URL:

```bash
git remote get-url origin
```

Parse `github.com/{owner}/{repo}` from the URL.

### 5. Compile and Present Summary

Present the findings in a clear, structured report with these sections:

#### Report Format

```
## Activity Summary: Last 30 Days
**Period:** {date_30_days_ago} → {today}

### Commits
- Total commits: N
- Contributors: N authors
- Files changed: N, Insertions: +N, Deletions: -N

Top contributors:
  1. Author Name — N commits
  2. ...

### Most Active Areas
  1. path/to/file.ext — N changes
  2. ...

### Pull Requests (if GitHub)
- Merged: N
- Opened: N
- Key merges: [list titles of merged PRs]

### Issues (if GitHub)
- Closed: N
- Opened: N

### Highlights
[2–4 bullet points summarizing the most significant work based on commit messages and PR titles]
```

## Notes

- If the repository has no commits in the last 30 days, report that clearly and check if the user is on the correct branch.
- If there is no GitHub remote or GitHub MCP tools are unavailable, skip the GitHub sections and note that only local git data is shown.
- Keep the summary concise — one page maximum. Don't list every single commit; group and summarize instead.
- If asked about a specific author or branch, filter accordingly using `--author` or the branch name in `git log`.
