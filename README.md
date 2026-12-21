# FindIt AI — Lost & Found Management System

A MERN-stack web application for reporting lost and found items, discovering possible matches, and managing ownership claims. Designed for campuses and similar communities.

## Problem and solution

Lost-item reports are often scattered across messages and noticeboards. FindIt AI brings reports into one searchable platform and supports claim review and AI-assisted matching.

## Features

- User registration, login and JWT-based authentication.
- Report lost or found items with descriptions, categories, locations and photos.
- Search, filter and browse item reports.
- Submit proof of ownership and track claim status.
- Admin claim review, moderation and analytics.
- Gemini-assisted semantic matching with a fallback matching approach.
- Input sanitization, rate limiting and centralized API error handling.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| AI integration | Google Gemini API |
| File uploads | Multer |
| Development | Git, GitHub, VS Code, Code0 |

## Architecture

```text
React frontend (client)
        |
        | REST API / JWT
        v
Express + Node.js (server)
        |                 |
        v                 v
MongoDB / Mongoose     Gemini API
```

### Project structure

```text
Lost-and-Found-MERN_Stack/
├── client/             # React frontend
├── server/             # Express API
│   ├── config/
│   ├── middleware/
│   ├── routes/
│   ├── tests/
│   └── .env.example
├── package.json
├── start-dev.bat
└── README.md
```

## Setup and installation

### Prerequisites

- Node.js 18 or 20 LTS and npm
- MongoDB locally or a MongoDB Atlas connection string
- Gemini API key for AI matching
- Git

### 1. Clone and install

```bash
git clone https://github.com/eshikawadhwani30/Lost-and-Found-MERN_Stack.git
cd Lost-and-Found-MERN_Stack
npm run install-all
```

### 2. Configure environment variables

Copy `server/.env.example` to `server/.env`. On Windows Command Prompt:

```cmd
copy server\.env.example server\.env
```

Edit `server/.env` with your own values:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/lost_and_found_db
CLIENT_URL=http://localhost:5173
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
GEMINI_API_KEY=your_gemini_api_key
UPLOAD_PATH=uploads
MAX_FILE_SIZE=5242880
```

Start MongoDB locally, or replace `MONGO_URI` with your Atlas URI and configure database access. Never commit `.env`, passwords or API keys.

### 3. Run the application

From the project root:

```bash
npm run dev
```

Open http://localhost:5173 for the frontend and http://localhost:5000/api/health for the backend health check. On Windows, `start-dev.bat` is also available.

To run separately, use `npm run server` and `npm run client` in two terminals from the root directory.

## User workflow

1. Register or log in.
2. Report a lost or found item with relevant details.
3. Browse and filter reports; use AI matching to explore possible matches.
4. Submit proof of ownership for a found item.
5. An authorized admin reviews the claim and records a decision.
6. Check the claim status in the application.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check server and database status |
| POST | `/api/auth/register` | Register an account |
| POST | `/api/auth/login` | Log in |
| GET | `/api/auth/me` | Get current user |
| GET | `/api/categories` | List categories |
| GET | `/api/items` | Browse and filter reports |
| POST | `/api/items` | Report an item |
| GET | `/api/items/:id` | View item details |
| DELETE | `/api/items/:id` | Remove a report (authorized user) |
| POST | `/api/claims` | Submit a claim |
| GET | `/api/claims/my-claims` | View own claims |
| PUT | `/api/claims/:id/status` | Review a claim (admin) |
| POST | `/api/ai/match` | Find potential matches |
| GET | `/api/admin/stats` | Admin analytics |
| GET | `/api/admin/claims` | Admin claim review queue |

Protected endpoints require a bearer token.

## Testing and debugging

Run the API verification suite from the project root with a configured database:

```bash
cd server
npm run test:api
```

### Manual verification checklist

Record the actual result and any fixes after running each test.

| Workflow | Expected result | Actual result |
| --- | --- | --- |
| Register and log in | Valid credentials succeed; invalid ones fail | Pending |
| Report an item | Valid report is saved and displayed | Pending |
| Search and filter | Matching reports are returned | Pending |
| Submit and review a claim | Authorized review updates claim status | Pending |
| AI matching | Matches or fallback results are returned | Pending |
| Invalid input / unauthorized access | Appropriate error response | Pending |


## AI development experience — Code0

The following example development log illustrates how Code0 can support this project. Confirm or edit each entry to reflect your actual Code0 usage and verification before submission.

| Activity | How Code0 helped | Independent verification | Final outcome |
| --- | --- | --- | --- |
| Application architecture | Suggested separating the React client from the Express server and organizing routes, models and middleware. | Review imports, folder responsibilities and startup scripts. | A clearer separation of frontend and backend responsibilities. |
| React report form | Suggested reusable form components and validation for required item details. | Submit valid and incomplete forms; check error messages and navigation. | A more consistent reporting workflow. |
| REST API development | Assisted with structuring item and claim routes and handling API errors. | Send valid and invalid requests; check status codes and response bodies. | More consistent API responses and error handling. |
| MongoDB integration | Suggested Mongoose schema validation and queries for item reports and claims. | Inspect saved documents and verify filtering and claim updates. | Better structured data and predictable queries. |
| Debugging and testing | Helped identify possible authentication and request-handling issues and suggested test cases. | Reproduce issues, review proposed changes and rerun workflow tests. | Improved confidence in the main workflows after verification. |

### Independent learning

Code0 can accelerate code exploration and debugging, but its suggestions should be reviewed rather than accepted blindly. Be prepared to explain the client-server request flow, JWT authentication, MongoDB persistence and the matching logic in the final implementation.

## Known limitations

- AI matching quality depends on report descriptions and API availability.
- Gemini integration requires an API key; fallback matching may be less accurate.
- Local uploads require persistent storage when deployed.
- Admin decisions still require human verification of ownership.

## Submission

- Public repository: https://github.com/eshikawadhwani30/Lost-and-Found-MERN_Stack
