    # AI Coding Agent Instructions - Indian Information Portal

## Project Overview
**Indian Information Portal** is a web application with a clear separation of concerns:
- **BACK_END/**: Node.js REST API server (currently `SERVER.js`)
- **FRENT_END/**: Frontend application (note: named "FRENT_END", NOT "FRONT_END")

The portal is designed to provide accessible information about India - likely covering government services, cultural information, or civic data.

## Architecture Decisions

### Backend Service Boundaries
- **SERVER.js**: Primary entry point for the Node.js API server
- Expected structure: RESTful API endpoints serving the frontend application
- Technologies likely: Express.js (standard for Node backends), potentially MongoDB or similar for data persistence
- When adding features: Keep API routes modular and consider middleware for auth, logging, and error handling

### Frontend Isolation
- The FRENT_END folder is designated for the frontend application
- Unknown framework at this stage (React, Vue, vanilla JS, etc.)
- All API calls should route to the BACK_END/SERVER.js endpoints
- Maintain clear separation: no backend logic in frontend, no frontend templates in backend

## Development Workflows

### Starting the Backend Server
1. Navigate to `BACK_END/` directory
2. Install dependencies with `npm install` (when package.json exists)
3. Run `node SERVER.js` or use npm scripts defined in package.json
4. Server should listen on a configured port (typically 3000, 5000, or 8000)

### Frontend Development
- Frontend should be built/run independently in FRENT_END folder
- All API calls should reference the backend server URL (e.g., `http://localhost:3000/api/...`)
- Coordinate port assignments to avoid conflicts

## Project-Specific Conventions

### Naming & File Organization
- **Folder names**: Use UPPERCASE (BACK_END, FRENT_END) - maintain consistency
- **Server file**: Entry point is `SERVER.js` (capitalized)
- Keep structure flat initially; create subdirectories (routes/, models/, middleware/) as the backend grows

### Communication Patterns
- Backend → Frontend: JSON responses from REST endpoints
- Frontend → Backend: HTTP requests (GET, POST, PUT, DELETE) to `/api/*` routes
- Error handling: Return appropriate HTTP status codes (400, 404, 500) with meaningful error messages

### Environment & Configuration
- Assume backend will need environment variables (database URL, port, API keys)
- When adding SERVER.js logic: Use dotenv for .env file support
- Document any required environment variables in a `.env.example` file

## Integration Points
- **API-Frontend Communication**: Define API contracts (endpoint paths, request/response formats) early
- **CORS Configuration**: Backend must allow CORS headers if frontend runs on different origin
- **Error Handling**: Standardize error response format across all endpoints (e.g., `{error: "message", code: 400}`)

## When Adding Features
1. Always maintain the clear BACK_END/FRENT_END separation
2. Backend changes: Add to appropriate SERVER.js section or new module
3. Frontend changes: Keep within FRENT_END folder structure
4. Test communication between layers before considering feature complete
5. Document new API endpoints and their expected request/response formats

## Note
- The folder is misspelled "FRENT_END" rather than "FRONT_END" - maintain this naming for consistency across the project
