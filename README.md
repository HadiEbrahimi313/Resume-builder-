# Resume Builder

A full-stack resume builder for creating, editing, uploading, previewing, and sharing professional resumes.

The project uses a React client and an Express/MongoDB API. It also includes AI-assisted content enhancement, PDF resume parsing, image uploads, and multiple resume templates.

## Features

- Create and manage resumes from a dashboard
- Edit personal information, professional summary, experience, education, projects, and skills
- Choose between Classic, Modern, Minimal, and Minimal Image templates
- Customize resume accent colors
- Upload an existing PDF resume and extract its content
- Improve summaries and job descriptions with AI
- Preview, share, and print/download resumes
- Authenticate users with JWT
- Store resume data in MongoDB
- Upload and optimize resume images with ImageKit

## Tech Stack

### Frontend

- React 19
- Vite
- React Router
- Redux Toolkit
- Axios
- Tailwind CSS
- Lucide React and React Icons
- React Hot Toast
- Quill

### Backend

- Node.js
- Express 5
- MongoDB and Mongoose
- JSON Web Tokens
- bcrypt
- OpenAI API
- ImageKit
- Multer

## Project Structure

```text
Resume-builder-/
├── client/
│   ├── src/
│   │   ├── app/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── config/
│   │   └── pages/
│   └── package.json
├── server/
│   ├── config/
│   ├── controller/
│   ├── middlware/
│   ├── model/
│   ├── propmts/
│   ├── routes/
│   ├── server.js
│   └── package.json
└── README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database
- An OpenAI API key
- An ImageKit account and private key

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/HadiEbrahimi313/Resume-builder-.git
cd Resume-builder-
```

### 2. Configure the backend

Create `server/.env`:

```env
PORT=3001
MONGODB_URL=mongodb://127.0.0.1:27017
JWT_SECRET=replace_with_a_long_random_secret
OPEN_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o-mini
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

The server appends `/resume-builder` to `MONGODB_URL`.

### 3. Configure the frontend

Create `client/.env`:

```env
VITE_BASE_URL=http://localhost:3001
```

### 4. Install dependencies

```bash
cd server
npm install

cd ../client
npm install
```

## Running the Project

Start the backend in one terminal:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

The Vite development server prints the local frontend URL, normally `http://localhost:5173`. The API runs on `http://localhost:3001` by default.

## Available Scripts

### Client

Run from `client/`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Server

Run from `server/`:

| Command | Description |
| --- | --- |
| `npm start` | Start the API with Node.js |
| `npm run dev` | Start the API with Nodemon |

## API Overview

### Users

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/users/register` | Register a user |
| `POST` | `/api/users/login` | Authenticate a user |
| `GET` | `/api/users/data` | Get the authenticated user |
| `GET` | `/api/users/resumes` | List the user's resumes |

### Resumes

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/resumes/create` | Create a resume |
| `PUT` | `/api/resumes/update` | Update a resume |
| `DELETE` | `/api/resumes/delete/:resumeId` | Delete a resume |
| `GET` | `/api/resumes/get/:resumeId` | Get a resume owned by the user |
| `GET` | `/api/resumes/public/:resumeId` | Get a public resume |

### AI

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/ai/enhance-pro-sum` | Enhance a professional summary |
| `POST` | `/api/ai/enhance-job-desc` | Enhance a job description |
| `POST` | `/api/ai/upload-resume` | Extract resume data from PDF text |

Protected routes require an `Authorization` header containing the JWT returned by login or registration.
