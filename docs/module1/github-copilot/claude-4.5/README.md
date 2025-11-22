# Simple Issue Tracker

A minimal, local-only issue tracking system for small development teams.

## Requirements

- View a list of all issues with title, status, and creation date
- Add new issues with title and optional description
- Update issue status (Open, In Progress, Closed)
- Persist data locally (no server required)
- Clean, functional interface
- Sort issues by status or date

## Tech Stack

- **Frontend:** React + Vite
- **Styling:** CSS (or Tailwind CSS)
- **Data Storage:** Local JSON file or SQLite
- **State Management:** React hooks (useState, useEffect)

## Milestones

### Milestone 1: Project Setup
- Initialize React project with Vite
- Set up basic folder structure
- Create initial data model for issues

### Milestone 2: Issue List View
- Display issues in a table/list format
- Show title, status, and creation date
- Implement basic sorting functionality

### Milestone 3: Add New Issues
- Create form to add new issues
- Validate input (title required)
- Save to local storage

### Milestone 4: Update Issue Status
- Add status dropdown/buttons for each issue
- Update status in local storage
- Reflect changes immediately in UI

### Milestone 5: Data Persistence
- Implement JSON file storage or SQLite integration
- Add error handling for file operations
- Test data persistence across sessions
