# Prompts

# Module 0

## Github Copilot

### Grok
mode: agent
model: Grok Code Fast 1 

Build a full Jira clone with auth, teams, analytics, dark mode, and AI assistant.


### Claude Sonnet 4.5
mode: agent
model: Claude Sonnet 4.5

Build a full Jira clone with auth, teams, analytics, dark mode, and AI assistant.


## Claude

### Claude Sonnet 4.5
mode: agent
model: Claude Sonnet 4.5

Build a full Jira clone with auth, teams, analytics, dark mode, and AI assistant.


## Prompt

```markdown
# Simple Issue Tracker System

**Goal:** Build a minimal issue tracker for a small development team that allows users to view a list of issues, add new issues, and update their status. The system should have a clean, functional interface with three status options (Open, In Progress, Closed) and persist data to a simple JSON file or SQLite database. This represents a realistic MVP that a solo developer could build in a day and actually use.

The tracker should display issues in a sortable list showing title, status, and creation date. Users can add new issues with a title and optional description, and change status via a dropdown or button click. No authentication, no complex workflows, no analytics—just the core loop of "see issues, add issues, update issues" that forms the foundation of any task management system.
```


# Module 1

## Anti Pattern Prompt:

```markdown
Hey AI, build me an issue tracker app in React with everything we’ll ever need.
```

## Prompt:

```markdown
Write a short README for a simple Issue Tracker with requirements, tech stack, and up to 5 milestones. Keep it minimal and local-only.
```



