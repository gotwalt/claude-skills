# Standup Summary

Generate standup summaries from GitHub activity across an organization.

## Commands

### `/standup <organization>`
Summarize your own GitHub activity (commits, PRs) for sharing with your team.

### `/standup-user <organization> <username>`
Summarize a specific team member's GitHub activity.

### `/standup-team <organization>`
Summarize all merged PRs across the organization, grouped by theme and importance.

## Features

- **Day-of-week aware**: On Monday, offers Friday/Weekend/Friday+Weekend options. Other days offer Yesterday/Last week.
- **Flexible output**: Choose between brief (1-2 sentences) or detailed (paragraph/bullet points) summaries.
- **Slack-ready**: Plain text output with no markdown formatting, automatically copied to clipboard.
- **Theme grouping**: Groups related work across repos by outcome, not by individual PR.

## Installation

```
/plugin marketplace add gotwalt/claude-skills
/plugin install standup-summary
```

## Usage Examples

```
/standup doma-home
/standup-user doma-home octocat
/standup-team doma-home
```
