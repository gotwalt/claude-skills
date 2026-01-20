---
description: Generate a standup summary for a team member's GitHub activity
argument-hint: [organization] [username]
allowed-tools: Bash(gh:*), Bash(date:*), Bash(echo:*), Bash(pbcopy:*), AskUserQuestion
---

## Task

Generate a summary of GitHub activity for user `$2` in organization `$1` suitable for sharing with the team.

## Step 1: Detect Day of Week

First, determine what day of the week it is:
```bash
date +%u  # 1=Monday, 7=Sunday
```

## Step 2: Gather Preferences

Use AskUserQuestion with options based on the current day:

**If today is Monday (day 1):**
Ask which time period to summarize (header: "Time period"):
- "Friday" - Just Friday's work
- "Weekend" - Saturday and Sunday
- "Friday + Weekend" - All three days since last standup
- "Yesterday" - Just Sunday

**If today is any other weekday (2-5):**
Ask which time period to summarize (header: "Time period"):
- "Yesterday" - Previous day's work
- "Last week" - The full previous week

**If today is Saturday or Sunday (6-7):**
Ask which time period to summarize (header: "Time period"):
- "Yesterday" - Previous day
- "This week" - Week so far
- "Friday" - Last Friday

Then ask summary length (header: "Length"):
- "1-2 sentences" - Brief summary
- "1 paragraph" - Detailed summary

## Step 3: Query GitHub

Calculate the date first, then query with the specified username.

```bash
# For commits
gh search commits --author=<USER> --owner=<ORG> --committer-date=<DATE> --json repository,sha,commit --limit 100

# For authored PRs
gh search prs --author=<USER> --owner=<ORG> --updated=<DATE> --json title,repository,state,url --limit 50

# For reviewed PRs
gh search prs --reviewed-by=<USER> --owner=<ORG> --updated=<DATE> --json title,repository,state,url --limit 50
```

Where:
- `<ORG>` = the organization from $1
- `<USER>` = the GitHub username from $2
- `<DATE>` = calculated date in YYYY-MM-DD format

## Step 4: Generate Summary

Analyze the activity and generate a summary with these requirements:
- Start with time label and colon (e.g., "Yesterday:", "Last week:")
- Use third person, referring to the user by their GitHub username or name if identifiable
- Active voice, past tense
- No markdown formatting (plain text for Slack)
- Group related work by theme

**1-2 sentence example:**
```
Yesterday: @username fixed MQTT race conditions across firmware and backend, added real-time device info updates to the full stack, and squashed several iOS bugs.
```

**1 paragraph example:**
```
Yesterday: @username completed a major reliability improvement by fixing MQTT subscription race conditions in both the door firmware (PR #39) and cloud infrastructure (PR #78). They added real-time device info updates across the stack with a new DeviceInfoUpdate message type. Also fixed iOS token refresh errors, device list interaction bugs, and WebRTC reconnection issues.
```

## Step 5: Copy to Clipboard

Copy the final summary to clipboard using pbcopy and confirm to the user.
