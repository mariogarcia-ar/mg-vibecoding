# Simple Issue Tracker

A minimal, local-only issue tracking system for managing project tasks and bugs.

## Requirements

- Track issues with title, description, status, and priority
- Create, view, update, and delete issues
- Filter issues by status (Open, In Progress, Closed)
- Local file-based storage (no database required)
- Simple command-line or web interface

## Tech Stack

- **Backend**: Node.js with Express
- **Storage**: JSON file system
- **Frontend**: HTML/CSS/JavaScript (vanilla)
- **Runtime**: Node.js 18+

## Milestones

### Milestone 1: Core Data Model
- Define issue schema (id, title, description, status, priority, timestamps)
- Implement JSON file read/write operations
- Create basic CRUD functions

### Milestone 2: REST API
- Build Express server with endpoints (GET, POST, PUT, DELETE)
- Add input validation
- Implement error handling

### Milestone 3: Basic UI
- Create simple HTML interface
- Add forms for creating/editing issues
- Display issue list with basic styling

### Milestone 4: Filtering & Search
- Add status filter dropdown
- Implement search by title/description
- Add priority sorting

### Milestone 5: Polish
- Improve UI/UX with better CSS
- Add confirmation dialogs for delete operations
- Include basic usage documentation
