# MediQuik AI

[![Live Website](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://mediquik-ai.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mouli2925/MediQuik-Ai)

> 🌐 **Live Website:** [https://mediquik-ai.onrender.com](https://mediquik-ai.onrender.com)
>
> An India-focused healthcare navigation application that turns reported symptoms into cautious decision-support guidance and helps people find appropriate care nearby.

MediQuik AI combines a React experience with an Express API, a curated hospital directory, and an optional Gemini-powered assessment layer. It is designed to help users understand possible next steps—not to replace a doctor, emergency service, or professional diagnosis.

## Highlights

| Area | What it provides |
| --- | --- |
| Symptom assessment | Captures symptoms, severity, onset, demographic context, and red flags; returns a structured, cautious assessment. |
| AI with a safe fallback | Uses Gemini when `GEMINI_API_KEY` is available; otherwise continues with a deterministic reference-dataset matcher. |
| Care discovery | Searchable directory of government and private hospitals across Indian states and cities, with specialties, contacts, Maps links, and emergency filters. |
| Next-step planning | Creates a care plan from the latest assessment and routes users to relevant specialists and hospitals. |
| Health assistant | Context-aware chat endpoint with guardrails and a local fallback response path. |
| Local continuity | User preferences, symptom history, and appointment requests are retained in the browser's `localStorage`. |
| Dataset tools | Admin-facing endpoint to normalize, deduplicate, and merge uploaded dataset rows. |

## Safety notice

MediQuik AI is for health-information and care-navigation support only. It does **not** diagnose conditions, prescribe treatment, confirm hospital availability, or replace a licensed clinician.

For severe chest pain, major breathing difficulty, fainting, uncontrolled bleeding, confusion, sudden weakness, or possible stroke, call **108 / 112** or go to the nearest emergency department immediately. Always confirm hospital services, availability, pricing, and contact details directly before travelling.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Motion, Lucide icons
- **Backend:** Express 4 with Vite middleware in development
- **AI:** Google Gen AI SDK with structured JSON responses
- **Build:** Vite for the client and esbuild for the production server bundle
- **Data:** TypeScript reference datasets; runtime additions remain in memory for the current server process

## Architecture

```text
Browser (React + TypeScript)
  │
  ├─ symptom checker / care plan / hospital locator / chat
  │
  ▼
Express API (server.ts)
  ├─ Gemini assessment and chat, when configured
  ├─ deterministic dataset fallback
  ├─ hospital filtering and runtime additions
  └─ dataset standardization and deduplication
  │
  ▼
Reference data (src/data/mockDatasets.ts)
```

## Quick start

### Prerequisites

- Node.js 20 LTS or later recommended
- npm 10 or later
- A Gemini API key only if you want AI-powered assessments and chat

### 1. Clone and install

```bash
git clone https://github.com/Mouli2925/MediQuik-Ai.git
cd MediQuik-Ai
npm install
```

### 2. Configure environment variables

Copy the example environment file and add your Gemini API key.

```bash
copy .env.example .env.local
```

On macOS or Linux, use `cp .env.example .env.local` instead.

```dotenv
GEMINI_API_KEY="your_gemini_api_key"
APP_URL="http://localhost:3000"
```

`GEMINI_API_KEY` is optional. Without it, the application still works with built-in rule-based assessment and chat fallbacks.

Google Sign-In is reserved for a verified server-side OAuth integration. To enable it, create a Google OAuth 2.0 web client, add your deployed app URL to its authorized JavaScript origins, then configure both `VITE_GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_ID`. Google recommends using its Identity Services library and verifying the returned ID token on the backend before creating an application session. [Google's setup guide](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid) explains the required configuration.

### 3. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The development server serves both the API and the Vite application.

### Install on a mobile phone

Once deployed over HTTPS, MediQuik AI can be installed as a Progressive Web App:

- **Android (Chrome/Edge):** open the site and select the in-app **Install app** button or the browser's **Install app** menu item.
- **iPhone/iPad (Safari):** open the site, tap **Share**, then choose **Add to Home Screen**.

The installed app opens without browser chrome, uses the MediQuik AI home-screen icon, and caches the previously visited app shell for basic offline access. Live AI and hospital API requests still require an internet connection.

> The browser's refresh button is controlled by Chrome or Safari and cannot be removed from a normal browser tab. Installing MediQuik AI opens it in standalone app mode, which removes the browser toolbar. The in-app reload action has also been removed.

### Build a true Android APK

The project now includes a Capacitor Android app (`android/`) with the MediQuick logo, phone-safe layout, and on-device fallback guidance. The Express/Gemini backend does **not** run inside an APK; deploy it over HTTPS and provide its URL while building. This keeps the Gemini key on the server and lets the app work with offline fallback guidance if the server cannot be reached.

The chat includes a language picker, microphone input, and a **Listen** button for every assistant reply. On Android, the app asks for microphone access only after the person taps the microphone. Voice languages depend on the speech-recognition and text-to-speech languages installed on that phone; the live AI uses the selected language for its answer.

1. Deploy the Express backend and set `GEMINI_API_KEY`, `APP_URL`, and `ALLOWED_ORIGINS`. Android requests are accepted from `https://localhost` automatically.
2. Set `VITE_API_URL` to that deployed HTTPS backend URL, then run:

   ```powershell
   $env:VITE_API_URL = "https://your-api.example"
   npm run apk:debug
   ```

   This needs Java 21 and the Android SDK. The debug APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`.
3. Without local Android tools, push to `main`, open the **Build Android APK** GitHub workflow, and download the `mediquick-ai-debug-apk` artifact. Add the same backend URL as the repository variable `API_URL` for live AI features.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Express server with Vite middleware for local development. |
| `npm run lint` | Runs TypeScript type checking without emitting files. |
| `npm run build` | Builds the Vite client and bundles the Express server into `build/`. |
| `npm run build:apk` | Builds the static web app that is bundled into Android. |
| `npm run cap:sync` | Builds and copies the web app into the Android project. |
| `npm run apk:debug` | Builds an installable Android debug APK (requires Java 21 and Android SDK). |
| `npm start` | Runs the production server from `build/server.cjs`. |
| `npm run preview` | Serves the Vite production client for previewing the frontend. |

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Returns server status and whether Gemini is configured. |
| `POST` | `/api/predict` | Produces a structured symptom-pattern assessment. Requires a non-empty `symptoms` array. |
| `POST` | `/api/chat` | Provides health-information guidance with optional conversation context. |
| `GET` | `/api/hospitals` | Lists hospitals. Supports `state`, `city`, `specialty`, `type`, and `emergency=true` filters. |
| `POST` | `/api/hospitals` | Adds a hospital to the current server process. Requires `name`, `state`, and `city`. |
| `POST` | `/api/datasets/merge` | Normalizes, deduplicates, and returns rows supplied in `csvDatasets`. |

### Example: find emergency care in Bengaluru

```bash
curl "http://localhost:3000/api/hospitals?state=Karnataka&city=Bengaluru&emergency=true"
```

### Example: request an assessment

```bash
curl -X POST http://localhost:3000/api/predict \
  -H "Content-Type: application/json" \
  -d "{\"symptoms\":[\"High Fever (>101°F)\",\"Severe Body Ache / Muscle Pain\"],\"age\":30,\"gender\":\"female\",\"assessment\":{\"onset\":\"today\",\"severity\":6,\"redFlags\":[]}}"
```

## Data and persistence

- `src/data/mockDatasets.ts` contains the bundled disease, symptom, state/city, and hospital reference data.
- Hospital entries are available by state and city and include phone numbers, addresses, specialties, emergency availability, and Google Maps links.
- `POST /api/hospitals` stores additions **in memory**. They reset when the server restarts; connect a database before relying on user-generated data in production.
- The browser stores the signed-in profile, assessment history, and appointment requests in `localStorage` under the `mediquick_*` keys.

## Production deployment

```bash
npm run build
npm start
```

Set `NODE_ENV=production`, `PORT`, `GEMINI_API_KEY`, and `APP_URL` in the deployment environment. The production server serves the static client from `build/` and falls back to `index.html` for client-side routes.

Before deploying publicly, add persistent storage, authenticated admin access, rate limiting, audit logging, request validation, monitoring, and a clinical/legal review appropriate to your use case.

## Project structure

```text
.
├── server.ts                   # Express API and Gemini integration
├── src/
│   ├── App.tsx                 # Application state and routing between views
│   ├── components/             # Symptom, hospital, chat, care-plan, and admin UI
│   ├── data/mockDatasets.ts    # Bundled health and hospital reference data
│   └── types.ts                # Shared TypeScript contracts
├── .env.example                # Environment variable template
├── package.json
└── vite.config.ts
```

## Contributing

1. Create a branch from `main`.
2. Make focused changes with TypeScript types kept up to date.
3. Run `npm run lint` and `npm run build`.
4. Open a pull request that explains the user impact, validation performed, and any changes to health-data sources.

When adding or updating hospital contact information, use primary hospital or government sources and include a reminder in the UI that live availability and services must be confirmed directly.

## License

No license has been specified for this repository. Add an appropriate license before redistributing or accepting external contributions.
