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
