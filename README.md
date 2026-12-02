# Slice of Life AI

A habit and wellness tracker with an AI coach. It started as a spreadsheet tracker and is now a web app: daily check-ins, scoring and rank tiers, analytics, weekly reviews and a Gemini-powered coach that judges your day.

## Features

- **Daily check-in**: habits, screen time and spending, scored into rank tiers
- **Dashboard**: trends and weekly review
- **Reward protocol**: unlock rewards as your score streak grows
- **AI coach**: Gemini gives feedback on your day and writes a daily "verdict"
- **AI portraits**: optional verdict images generated with Cloudflare Workers AI (FLUX.1 schnell)
- **Cloud sync**: accounts with server-side sessions; data saves automatically to MongoDB and restores on any device
- **Local-first**: works without an account, with JSON import and export

## How it's built

| Layer | Details |
|---|---|
| Frontend | React single-page app (`app.jsx`) with hand-written CSS |
| Backend | Dependency-light Node.js server (`server.js`) on the built-in `http` module; the only runtime dependency is the MongoDB driver |
| Auth | scrypt password hashing with per-user salts, random session tokens stored as SHA-256 hashes, `timingSafeEqual` comparisons |
| AI | Gemini API (coach and verdicts), Cloudflare Workers AI (images); keys stay server-side |
| Hosting | Netlify (frontend) proxies `/api/*` to Render (API) |

## API

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/register` · `/api/auth/login` · `/api/auth/logout` | Accounts |
| GET | `/api/auth/session` | Current session |
| GET / PUT | `/api/tracker` | Load or save tracker data |
| POST | `/api/coach` | AI coach feedback |
| POST | `/api/judgment` | Daily verdict (with optional portrait) |
| GET | `/api/config` · `/api/cloudflare/status` | Feature and status checks |

## Deployment

The React frontend is deployed to Netlify. Netlify forwards all `/api/*` requests to the Render backend, so the Gemini key and MongoDB URI remain server-side.

1. In Netlify, choose **Add new project**, import `venkateshsharma7/sliceoflife`, and deploy with the repository defaults. The included `netlify.toml` publishes this frontend and proxies API calls to Render.
2. Keep the Render web service connected to the same repository. It runs the Node API.
3. In Render Environment, add `MONGODB_URI` and paste your MongoDB connection string. `MONGODB_DATABASE` is already set to `sliceoflife`.

## Local Run

```powershell
cd path\to\sliceoflife
copy .env.example .env
npm.cmd start
```

Add your Gemini key to `.env`:

```text
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.5-flash
```

Cloud save is optional. To enable it, add a MongoDB connection string:

```text
MONGODB_URI=mongodb+srv://username:password@cluster.example.mongodb.net/?retryWrites=true&w=majority
MONGODB_DATABASE=sliceoflife
```

When MongoDB is connected, create an account to keep your tracker private. The app restores your account data at sign-in and saves changes shortly after every edit, on every device where you sign in.

For fresh AI-generated daily verdict portraits, optionally add `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` to Render. The app uses Cloudflare Workers AI with `@cf/black-forest-labs/flux-1-schnell`; the Workers Free plan includes a daily allocation, so it is a free quota rather than unlimited generation.

Then open:

```text
http://localhost:5173
```
