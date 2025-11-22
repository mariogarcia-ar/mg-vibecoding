# GitHub Copilot Instructions

## Project Constraints for v1

**IMPORTANT:** This is a learning project focused on simplicity and rapid prototyping.

- **No backend** - All logic runs in the browser
- **No database** - Use `localStorage` only for data persistence
- **No authentication** - No login, no user management, no auth flows
- **Single-page application only** - No routing required unless explicitly requested

## Tech Stack

- **Framework:** React 18+
- **Build Tool:** Vite
- **Storage:** Browser localStorage (with JSON serialization)
- **Styling:** CSS Modules or plain CSS (keep it simple)

## Code Generation Guidelines

### Data Persistence
- Always use `localStorage` for saving and retrieving data
- Store data as JSON strings using `JSON.stringify()` and `JSON.parse()`
- Handle localStorage errors gracefully (quota exceeded, disabled storage)
- Example pattern:
  ```javascript
  // Save
  localStorage.setItem('issues', JSON.stringify(issues));
  
  // Load
  const stored = localStorage.getItem('issues');
  const issues = stored ? JSON.parse(stored) : [];
  ```

### Component Structure
- Prefer functional components with hooks
- Keep components small and focused
- Use `useState` for local state, `useEffect` for side effects
- No state management libraries needed (Redux, Zustand, etc.) unless complexity demands it

### State Management
- Store application state in React component state
- Sync state changes to localStorage
- Load initial state from localStorage on mount

### Naming Conventions
- Components: PascalCase (e.g., `IssueList.jsx`)
- Functions/variables: camelCase (e.g., `handleSubmit`)
- Constants: UPPER_SNAKE_CASE (e.g., `STORAGE_KEY`)

### What NOT to Suggest
- Backend frameworks (Express, NestJS, etc.)
- Database integrations (Prisma, MongoDB, Supabase)
- Authentication libraries (Auth0, Clerk, NextAuth)
- API routes or server endpoints
- Environment variables for API keys
- Complex deployment strategies (Docker, Kubernetes)

### What TO Suggest
- Simple, readable React code
- localStorage utilities and helpers
- Client-side form validation
- Basic error handling
- Responsive CSS using Flexbox/Grid
- Browser API usage (localStorage, Date, etc.)

## Project Setup

When initializing a new project, use:
```bash
npm create vite@latest project-name -- --template react
cd project-name
npm install
npm run dev
```

## Development Priorities

1. **Functionality first** - Make it work
2. **Simplicity** - Avoid over-engineering
3. **Readability** - Clear code over clever code
4. **No premature optimization** - Build features, not infrastructure

## Common Patterns

### localStorage Key Convention
Use a consistent prefix for all storage keys:
```javascript
const STORAGE_KEYS = {
  ISSUES: 'issueTracker_issues',
  SETTINGS: 'issueTracker_settings'
};
```

### Data Models
Define simple object structures:
```javascript
const issue = {
  id: Date.now(), // Simple ID generation
  title: 'Issue title',
  description: 'Optional description',
  status: 'Open', // 'Open' | 'In Progress' | 'Closed'
  createdAt: new Date().toISOString()
};
```

### useEffect for Persistence
Sync state to localStorage whenever it changes:
```javascript
useEffect(() => {
  localStorage.setItem('issues', JSON.stringify(issues));
}, [issues]);
```

---

**Remember:** This is v1. Keep it simple, keep it local, keep it functional. Future versions can add complexity when needed.
