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



# Module 2

## Anti Pattern Prompt:

```markdown
Let’s use Next.js, Prisma, Postgres, Redis, Docker, and Kubernetes for this tiny Issue Tracker.
```

## Prompt:

### github copilot

mode: agent
model: claude sonnet 4.5

```markdown
write a github copilot instructions for 

Standardize on: React + Vite + localStorage. For the course, explicitly say: “No backend, no DB, no auth in v1. Single-page app only."
```

### claude


```markdown
write a claude instructions for:

Standardize on: React + Vite + localStorage. For the course, explicitly say: "No backend, no DB, no auth in v1. Single-page app only."
```

**Claude Instructions:**

```markdown
# Tech Stack Standards for Issue Tracker

## Mandatory Stack
- **Frontend Framework:** React 18+
- **Build Tool:** Vite
- **State & Persistence:** localStorage only

## Explicit Constraints for v1

**NO backend** - All logic runs client-side
**NO database** - Use localStorage for persistence
**NO authentication** - Single user, local-only app
**Single-page app ONLY** - No server, no API routes, no SSR

## Implementation Guidelines

1. **Project Setup:**
   - Use `npm create vite@latest` with React template
   - Keep dependencies minimal (React, React DOM only)
   - No routing libraries unless explicitly needed

2. **Data Persistence:**
   - Store all data in localStorage as JSON
   - Implement simple CRUD operations with localStorage API
   - No complex state management libraries (useState/useReducer sufficient)

3. **Architecture:**
   - Component-based structure
   - Inline state management
   - No external API calls
   - All data operations synchronous

4. **What to AVOID:**
   - Any backend frameworks (Express, Next.js API routes, etc.)
   - Database libraries (Prisma, Mongoose, etc.)
   - Authentication libraries (Auth0, Firebase Auth, etc.)
   - Server-side rendering or static site generation
   - API layer abstractions

## Rationale
This is a learning project focused on building a functional MVP quickly. The constraints force focus on core React concepts and essential features without infrastructure complexity. Future versions can add backend/auth once core functionality is proven.
```




