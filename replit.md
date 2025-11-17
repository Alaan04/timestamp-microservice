# Timestamp Microservice

## Overview
This is a FreeCodeCamp backend challenge project - a Timestamp Microservice API built with Node.js and Express. The application provides timestamp conversion endpoints that accept date strings or Unix timestamps and returns both formats.

## Project Type
Full-stack web application with:
- **Backend**: Express.js server serving both API endpoints and static content
- **Frontend**: Simple HTML interface with usage examples
- **Port**: 5000 (configured for Replit environment)
- **Host**: 0.0.0.0 (required for Replit proxy)

## Project Structure
```
├── index.js           # Main Express server
├── package.json       # Node.js dependencies
├── views/
│   └── index.html    # Frontend HTML page
├── public/
│   └── style.css     # Styling
└── sample.env        # Environment variable template
```

## Setup History
**November 17, 2025**: Initial Replit setup
- Configured server to run on port 5000 with 0.0.0.0 binding
- Installed dependencies (express, cors)
- Set up workflow for automatic server startup
- Added .gitignore for Node.js and Replit files

## Dependencies
- express: ^4.12.4 - Web framework
- cors: ^2.8.0 - Cross-origin resource sharing middleware

## API Endpoints
- `GET /` - Serves the frontend interface
- `GET /api/hello` - Test endpoint returning a greeting
- `GET /api/:date` - Timestamp conversion endpoint (to be implemented)

## Running the Application
The app automatically starts via the configured workflow:
```bash
npm start
```

Server runs on port 5000 and is accessible through Replit's webview.
