[README.md](https://github.com/user-attachments/files/35467770/README.md)
# Murjan AI

**Murjan AI** is a web-based AI chat assistant. It gives you a clean, modern chat interface backed by large language models (Google Gemini by default), with user accounts, streaming replies, file/image attachments, text-to-speech and an experimental camera-based body-language detector.

It was created by **Hammadi-01**, a student at **IDN Boarding School** (Bogor, West Java, Indonesia), and the assistant introduces itself accordingly.

---

## Project Goal

The goal of Murjan AI is to build a **friendly, intelligent assistant for everyday tasks, research and creative work** that is:

- **Easy to use**: a ChatGPT-style interface with a welcome screen, chat history and a responsive layout.
- **Flexible**: the backend can talk to several AI providers (Google Gemini, OpenRouter, a local Ollama server, or a fully in-browser WebLLM model), so it is not locked to one vendor.
- **Secure**: API keys stay on the server (in environment variables or a database), never in the browser. Chat endpoints require a logged-in user (JWT).
- **A learning project**: it combines React, Vite, Tailwind, Hono, MySQL and Laravel tooling into one full-stack app that can be deployed to Cloudflare Pages or Netlify.

---

## What It Does

- 💬 **AI chat with streaming**: answers appear in real time, rendered as Markdown (headings, bold text, lists, blockquotes).
- 🧠 **Multiple AI providers**
  - **Google Gemini** (`gemini-2.5-flash`, `gemini-2.5-flash-lite`), the default.
  - **OpenRouter**, with automatic fallback between free models.
  - **Ollama** for running models locally (default `qwen2.5:7b`).
  - **WebLLM** for running a model entirely in the browser (offline).
- 📎 **Attachments**: send images/files together with your message (Gemini).
- 🗂️ **Chat management**: create, rename and delete chats. History is stored in the browser.
- 🔐 **Authentication**: register, login, profile editing, forgot/reset password by email, and optional **Sign in with Google**.
- 🔊 **Text-to-speech**: have responses read aloud, with play / pause / stop controls.
- 📷 **Body Language Detector** (experimental feature): uses your webcam with TensorFlow.js PoseNet to read body posture and speak a description of it.
- ✨ **Polished UI**: dark theme, animations (Framer Motion), interactive 3D/Spline elements, legal pages (Privacy Policy, Terms of Service).

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite, Tailwind CSS 4, Framer Motion, Lucide icons, react-markdown |
| Backend API | [Hono](https://hono.dev) (Node.js locally, Cloudflare Pages Functions / Netlify Functions in production) |
| AI | Google GenAI SDK, OpenRouter API, Ollama, `@mlc-ai/web-llm` |
| Auth | JWT, bcryptjs, Google OAuth2, Nodemailer (Gmail) |
| Database | MySQL (users and API keys), managed with phpMyAdmin or any MySQL client |
| Tooling | Laravel (serves the app shell), ESLint, Wrangler, Concurrently |

---

## Project Structure

```
Murjan-AI/
├── resources/
│   ├── js/                 # React app (components, hooks, services, constants)
│   ├── css/app.css         # Tailwind styles
│   └── views/app.blade.php # Laravel view that mounts the React app
├── server/                 # Hono backend
│   ├── app.js              # Routes + auth middleware
│   ├── dev.js              # Local dev server (port 3001)
│   ├── db.js               # API-key lookup + MySQL helper
│   └── routes/             # gemini.js, openrouter.js, ollama.js, auth.js
├── functions/api/          # Cloudflare Pages entry point
├── netlify/functions/      # Netlify entry point
├── database.sql            # MySQL schema (api_keys, users)
├── vite.config.js          # Vite config + /api proxy to localhost:3001
├── netlify.toml            # Netlify config
└── wrangler.toml           # Cloudflare config
```

---

## Installation

### Prerequisites

- [Node.js](https://nodejs.org) 18 or newer, and npm
- [MySQL](https://www.mysql.com) (or XAMPP/Laragon with phpMyAdmin)
- [PHP](https://www.php.net) 8.2+ and [Composer](https://getcomposer.org), only if you use `npm start` (it launches `php artisan serve`)
- *(Optional)* [Ollama](https://ollama.com), if you want to run local models
- A **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey) (and/or an [OpenRouter](https://openrouter.ai) key)

### Step 1: Clone the repository

```bash
git clone https://github.com/Hammadi-03/Murjan-AI.git
cd Murjan-AI
```

### Step 2: Install dependencies

```bash
npm install
composer install      # only needed if you use `npm start`
```

### Step 3: Set up the database

1. Start MySQL.
2. Import the schema:

   ```bash
   mysql -u root -p < database.sql
   ```

   This creates the `murjan_ai` database with the `api_keys` and `users` tables.
3. *(Optional)* Instead of environment variables, store your API keys in the database. Open phpMyAdmin and replace the placeholder values in the `api_keys` table:

   | key_name | key_value |
   |----------|-----------|
   | `gemini_api_key` | your Gemini key |
   | `openrouter_api_key` | your OpenRouter key |

### Step 4: Configure environment variables

Create a file named `.env` in the project root (it is git-ignored, never commit it):

```env
# AI providers (or store them in the api_keys table instead)
GEMINI_API_KEY=your_gemini_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
OLLAMA_BASE_URL=http://127.0.0.1:11434

# Database
DB_HOST=127.0.0.1
DB_USERNAME=root
DB_PASSWORD=
DB_DATABASE=murjan_ai

# Auth
JWT_SECRET=change-this-to-a-long-random-string
APP_URL=http://localhost:5173

# Password-reset emails (Gmail app password)
MAIL_FROM_ADDRESS=your@gmail.com
GMAIL_APP_PASSWORD=your_gmail_app_password

# Optional: Google sign-in
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:5173/auth/google/callback
```

> ⚠️ Always set your own `JWT_SECRET`. Never use the default value in production.

### Step 5: Run the project

**Option A: one command (needs PHP/Composer)**

```bash
npm start
```

This runs the Laravel server, the Hono API and the Vite dev server together.

**Option B: two terminals (Node only)**

```bash
# Terminal 1: backend API on http://localhost:3001
npm run server

# Terminal 2: frontend on http://localhost:5173
npm run dev
```

Open **http://localhost:5173**, create an account and start chatting.

### Step 6 (optional): Use a local model with Ollama

```bash
ollama pull qwen2.5:7b
ollama serve
```

Murjan AI checks `OLLAMA_BASE_URL` and shows whether Ollama is online.

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Vite frontend dev server |
| `npm run server` | Start the local Hono backend (port 3001) |
| `npm start` | Run Laravel + backend + frontend together |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run pages:dev` | Test the build locally with Wrangler (Cloudflare Pages) |

---

## Deployment

- **Cloudflare Pages**: build with `npm run build`, publish `dist/`. API routes are served by `functions/api/[[route]].js`. Set `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `JWT_SECRET` and the other variables in the Cloudflare dashboard (not in `wrangler.toml`).
- **Netlify**: `netlify.toml` is already configured. It builds to `dist/` and routes `/api/*` to `netlify/functions/api.js`.

---

## Contributing

Pull requests and suggestions are welcome. Please open an issue first to discuss major changes.

## License

Released under the [MIT License](LICENSE). © 2026 Hammadi-01.
