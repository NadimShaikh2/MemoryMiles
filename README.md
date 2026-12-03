# MemoryMiles

MemoryMiles is a full-stack travel journal. Users sign up, log in, and keep a private collection of travel stories. Each story has a title, a write-up, a cover image, the places visited, and the date of the visit. Stories can be marked as favourites, searched by keyword, and filtered by date range.

## Features

- Sign up and log in with email and password. Passwords are hashed with bcrypt, and the session is a JWT stored in an HTTP-only cookie.
- Create, edit, and delete travel stories.
- Upload a cover image for each story. Images are stored on Cloudinary.
- Tag each story with one or more visited locations.
- Mark stories as favourites. Favourites are listed first.
- Search stories by title, story text, or location (case-insensitive).
- Filter stories by visit date range.
- View a story in a modal.
- Protected routes on the frontend: logged-out users are redirected to `/login`.

## Tech stack

| Layer    | Tools |
|----------|-------|
| Frontend | React 19, Vite 8, React Router 7, Redux Toolkit with redux-persist, Tailwind CSS 4, daisyUI, Axios, react-day-picker, react-modal, react-toastify, react-icons, moment |
| Backend  | Node.js, Express 5, Mongoose 9 (MongoDB), JSON Web Tokens, bcryptjs, Multer (in-memory storage), Cloudinary, cookie-parser, cors, dotenv |

## Project structure

```
MemoryMiles/
├── backend/
│   ├── index.js                 # Express app, middleware, route mounting
│   ├── Controllers/
│   │   ├── auth.controller.js   # signup, login
│   │   ├── story.controller.js  # story CRUD, image upload/delete, search, filter
│   │   └── user.controller.js   # get user, logout
│   ├── Lib/
│   │   ├── ConnectDB.js         # MongoDB connection
│   │   ├── cloudinary.js        # Cloudinary config
│   │   ├── multer.js            # Multer memory storage for uploads
│   │   └── verifyUser.js        # JWT cookie auth middleware
│   ├── Models/
│   │   ├── user.model.js
│   │   └── story.model.js
│   └── routes/
│       ├── auth.route.js
│       ├── story.route.js
│       └── user.route.js
└── frontend/
    ├── index.html
    ├── vite.config.js
    └── src/
        ├── App.jsx              # routes: /, /login, /signup
        ├── main.jsx             # Router, Redux Provider, PersistGate
        ├── Components/          # Navbar, cards, story form, selectors, inputs
        ├── pages/
        │   ├── Auth/            # Login, Signup
        │   └── Home/            # Home (story list), ViewTravelStory
        ├── redux/               # store and user slice
        └── utils/               # axios instance, image upload, helpers
```

## Data models

**User**

| Field      | Type   | Notes |
|------------|--------|-------|
| username   | String | required, unique |
| email      | String | required, unique |
| password   | String | required, bcrypt hash |
| createdAt / updatedAt | Date | added by Mongoose timestamps |

**Story**

| Field           | Type       | Notes |
|-----------------|------------|-------|
| title           | String     | required |
| story           | String     | required |
| visitedLocation | [String]   | defaults to `[]` |
| isFavourite     | Boolean    | defaults to `false` |
| userId          | ObjectId   | ref `User`, required |
| imageURL        | String     | required, Cloudinary URL |
| visitedDate     | Date       | required |
| createdAt / updatedAt | Date | added by Mongoose timestamps |

## API reference

All routes are prefixed with `/api`. Routes marked "Yes" under Auth need the `token` cookie set at login or signup.

### Auth — `/api/auth`

| Method | Path      | Auth | Body | Description |
|--------|-----------|------|------|-------------|
| POST   | `/signup` | No   | `{ username, email, password }` | Create an account and set the auth cookie |
| POST   | `/login`  | No   | `{ email, password }` | Log in, set the auth cookie, return the user without the password |

### User — `/api/user`

| Method | Path        | Auth | Description |
|--------|-------------|------|-------------|
| GET    | `/get-user` | Yes  | Get the current user |
| POST   | `/logout`   | No   | Clear the auth cookie |

### Story — `/api/story`

| Method | Path              | Auth | Input | Description |
|--------|-------------------|------|-------|-------------|
| POST   | `/story`          | Yes  | `{ title, story, visitedDate, imageURL, visitedLocation }` | Create a story. `visitedDate` is a timestamp in milliseconds |
| PUT    | `/story/:id`      | Yes  | same as above | Update a story |
| DELETE | `/story/:id`      | Yes  | — | Delete a story and its Cloudinary image |
| GET    | `/allstory`       | Yes  | — | List the user's stories, favourites first |
| PATCH  | `/likeStory/:id`  | Yes  | `{ isFavourite }` | Set or clear the favourite flag |
| GET    | `/search`         | Yes  | query `?query=` | Search title, story text, and locations |
| GET    | `/filter`         | Yes  | query `?startDate=&endDate=` (ms timestamps) | Stories visited within the date range |
| POST   | `/image`          | No   | multipart form field `image` | Upload an image to Cloudinary, returns `{ imageURL }` |
| DELETE | `/image`          | Yes  | `{ imageURL }` | Delete an image from Cloudinary |

## Getting started

### Prerequisites

- Node.js 20 or later and npm
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account

### 1. Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
PORT=3000
MongoURL=<your MongoDB connection string>
SECRET_KEY=<random string used to sign JWTs>
CLOUD_NAME=<Cloudinary cloud name>
API_KEY=<Cloudinary API key>
API_SECRET=<Cloudinary API secret>
```

`backend/package.json` has no start script yet, so run the server directly:

```bash
node index.js
# or, with auto-reload
npx nodemon index.js
```

The API listens on `http://localhost:3000` (or the `PORT` you set).

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Vite serves the app at `http://localhost:5173`.

The API base URL is hardcoded in `frontend/src/utils/axiosInstance.js` and points to the deployed backend on Render. To use a local backend, change `BASE_URL` to `http://localhost:3000/api`.

Note: the auth cookie is set with `secure: true` and `sameSite: "none"`, so browsers only send it over HTTPS. Over plain `http://localhost`, login may succeed but later authenticated requests can fail unless you relax these cookie options for local development.

### Frontend scripts

| Command           | Description |
|-------------------|-------------|
| `npm run dev`     | Start the Vite dev server |
| `npm run build`   | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint`    | Run ESLint |

## Deployment

The backend is deployed on Render, and the frontend calls it at `https://memorymiles-backend-y80z.onrender.com/api`. CORS accepts any origin with credentials, so the frontend can be hosted on any domain.
