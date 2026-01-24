---
description: Generate a standup summary of GitHub activity
argument-hint: [organization]
allowed-tools: Bash(gh:*), Bash(date:*), Bash(echo:*), Bash(pbcopy:*), AskUserQuestion
---

## Task

Generate a summary of GitHub activity for the organization `$ARGUMENTS` suitable for sharing with the team.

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

First, calculate the timezone-aware date range. GitHub interprets plain dates in UTC, so we use ISO 8601 datetime format with timezone offset to query local time correctly.

```bash
# Get timezone offset and format for ISO 8601
TZ_OFFSET=$(date +%z)  # e.g., "-0800"
TZ_FORMATTED="${TZ_OFFSET:0:3}:${TZ_OFFSET:3:2}"  # e.g., "-08:00"

# For "Yesterday":
YESTERDAY=$(date -v-1d +%Y-%m-%d)
DATE_RANGE="${YESTERDAY}T00:00:00${TZ_FORMATTED}..${YESTERDAY}T23:59:59${TZ_FORMATTED}"

# For multi-day ranges (e.g., "Friday + Weekend"):
START_DATE=$(...)  # Calculate start date
END_DATE=$(...)    # Calculate end date
DATE_RANGE="${START_DATE}T00:00:00${TZ_FORMATTED}..${END_DATE}T23:59:59${TZ_FORMATTED}"
```

Then query with the timezone-aware range:

```bash
# For commits
gh search commits --author=@me --owner=<ORG> --committer-date="${DATE_RANGE}" --json repository,sha,commit --limit 100

# For authored PRs
gh search prs --author=@me --owner=<ORG> --updated="${DATE_RANGE}" --json title,repository,state,url --limit 50

# For reviewed PRs
gh search prs --reviewed-by=@me --owner=<ORG> --updated="${DATE_RANGE}" --json title,repository,state,url --limit 50
```

Where:
- `<ORG>` = the organization from $ARGUMENTS
- `DATE_RANGE` = timezone-aware datetime range (e.g., `2026-01-22T00:00:00-08:00..2026-01-22T23:59:59-08:00`)

## Step 4: Generate Summary

Analyze the activity and generate a summary with these requirements:
- Start with time label and colon (e.g., "Yesterday:", "Last week:")
- Active voice, past tense
- No "I" or first-person pronouns
- No markdown formatting (plain text for Slack)
- Group related work by theme

**1-2 sentence example:**
```
Yesterday: Fixed MQTT race conditions across firmware and backend, added real-time device info updates to the full stack, and squashed several iOS bugs.
```

**1 paragraph example:**
```
Yesterday: Completed a major reliability improvement by fixing MQTT subscription race conditions in both the door firmware (PR #39) and cloud infrastructure (PR #78). Added real-time device info updates across the stack with a new DeviceInfoUpdate message type. Also fixed iOS token refresh errors, device list interaction bugs, and WebRTC reconnection issues.
```

## Step 5: Copy to Clipboard

Copy the final summary to clipboard using pbcopy and confirm to the user.
