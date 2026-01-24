---
description: Generate a team-wide standup summary of GitHub activity across an organization
argument-hint: [organization]
allowed-tools: Bash(gh:*), Bash(date:*), Bash(echo:*), Bash(pbcopy:*), AskUserQuestion
---

## Task

Generate a summary of all GitHub activity across organization `$ARGUMENTS` for the entire team, grouped and sorted by importance.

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
- "Brief" - High-level themes only
- "Detailed" - Include specific PRs and contributors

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

Then query merged PRs in the organization.

IMPORTANT: `merged:` is a query term (no dashes), NOT a flag. Do NOT use `--merged`.

**Correct syntax:**
```bash
gh search prs --owner <ORG> "merged:${DATE_RANGE}" --json title,repository,url --limit 100
```

**WRONG - do not use:**
```bash
gh search prs --owner <ORG> --merged <DATE> ...   # WRONG: --merged is not a valid flag
gh search prs --owner <ORG> --merged=<DATE> ...   # WRONG: --merged is not a valid flag
```

Where:
- `<ORG>` = the organization from $ARGUMENTS
- `DATE_RANGE` = timezone-aware datetime range (e.g., `2026-01-22T00:00:00-08:00..2026-01-22T23:59:59-08:00`)

## Step 4: Analyze and Prioritize

Group and sort completed work by importance:

### Priority 1: Features & Fixes
- User-facing features
- Bug fixes
- Production-impacting changes

### Priority 2: Infrastructure & Backend
- API changes
- Performance improvements
- Cross-repo coordination

### Priority 3: Maintenance
- Dependency updates
- Refactoring
- Documentation
- CI/CD improvements

### Grouping Strategy
1. Identify themes across repos (e.g., "device connectivity improvements" touching firmware + backend + mobile)
2. Group related PRs together regardless of repo
3. Summarize the outcome, not the individual PRs

## Step 5: Generate Summary

Format based on selected length:

**Brief format:**
```
Team Update - Yesterday:

Fixed device connectivity issues across firmware and backend, added real-time status updates to mobile apps, and corrected CloudWatch alarm configuration.
```

**Detailed format:**
```
Team Update - Yesterday:

Device Connectivity
- Fixed MQTT race condition that was causing weather data loss on device connect
- Updated cloud handler to sync device data only after subscription confirmed
- iOS app now handles WebRTC reconnection when returning from settings

Real-time Device Info
- Added new message type for broadcasting device info changes
- Backend now pushes firmware version and IP address updates to mobile apps
- Mobile apps display live device info without requiring refresh

Infrastructure
- Fixed inverted logic in TURN instance health alarm
- Reduced mDNS discovery log noise in firmware
```

## Output Format Requirements

- Start with "Team Update - [time period]:"
- Group by theme/outcome, not by repo or contributor
- Focus on what was accomplished, not who did it
- Describe the user-facing or system impact
- No markdown formatting (plain text for Slack)
- Brief: 1-3 sentences covering major themes
- Detailed: Grouped bullet points by area

## Step 6: Copy to Clipboard

Copy the final summary to clipboard using pbcopy and confirm to the user.
