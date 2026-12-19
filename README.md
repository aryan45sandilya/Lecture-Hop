<div align="center">

# 🎓 Lecture Hop

**AI-powered YouTube playlist sequencer — learn in the right order, every time.**

[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square)](LICENSE)

</div>

---

## ✨ What is Lecture Hop?

Lecture Hop is a curriculum sequencing prototype. Enter a playlist URL and optionally a topic hint to generate a proposed curriculum. The server orders the generated topics by their prerequisite graph. Compare the result against the original course before relying on the suggested order.

### How it works

```
Playlist URL + topic hint → generated curriculum → prerequisite graph → suggested order
```

| Step | What happens |
|------|-------------|
| 🔍 **Segment prototype** | Uses generated segment text from the curriculum response or demo fallback |
| 🧠 **Embedding prototype** | Generates placeholder 384-dimensional values for the demo |
| 🗂 **Clustering prototype** | Simulates clustering progress in the demo pipeline |
| 🔗 **Prerequisite Mapping** | Reads the dependencies included in the generated curriculum |
| 📊 **Topological Sort** | Orders topics from the generated edges and groups videos by topic order |
| ⚠️ **Gap Detection** | Flags missing foundational concepts that block learning |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) v20+
- A [Groq API key](https://console.groq.com) (free)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/aryan45sandilya/Lecture-Hop.git
cd Lecture-Hop

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env
# Add your GROQ_API_KEY to .env

# 4. Start the API server (Terminal 1)
npm run dev:api:build
npm run dev:api

# 5. Start the frontend (Terminal 2)
npm run dev:ui
```

Open **http://localhost:5173** in your browser.

---

## 🔑 Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
APP_URL=http://localhost:3001
```

> ⚠️ **Never commit your `.env` file.** It's in `.gitignore` by default.

Get a free Groq API key at [console.groq.com](https://console.groq.com) — no credit card required.

---

## 📁 Project Structure

```
lecture-hop/
├── src/
│   ├── archive/initial-ui/App.tsx          # Main React UI
│   ├── archive/initial-ui/main.tsx         # React entry point
│   └── archive/initial-ui/index.css        # Global styles
├── server/server.ts            # Express API + AI pipeline
├── vite.config.ts       # Vite configuration
├── tsconfig.json        # TypeScript config (frontend)
├── tsconfig.server.json # TypeScript config (backend)
├── package.json         # Dependencies & scripts
└── .env.example         # Environment template
```

---

## 🛠 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev:api:build` | Compile server TypeScript → JS |
| `npm run dev:api` | Start Express API server on port 3001 |
| `npm run dev:ui` | Start Vite dev server on port 5173 |
| `npm run build` | Production build (frontend + backend) |
| `npm run start` | Run production server |

---

## 🎨 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 19, TypeScript, Tailwind CSS v4, Framer Motion |
| **Backend** | Node.js, Express, TypeScript |
| **AI** | Groq API (llama-3.3-70b-versatile) |
| **Build** | Vite 6, esbuild, tsx |
| **Icons** | Lucide React |

---

## 📸 Screenshots

> Drop your screenshots here after first run!

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📄 License

[Apache 2.0](LICENSE)

---

<div align="center">
  <sub>Built with ❤️ using React, Express & Groq AI</sub>
</div>

## File organization

The active browser application is in `src/`, and the API entry point is `server/server.ts`. The unused root-level UI copy is retained in `archive/initial-ui/`. Package commands and Render configuration use the server entry point in its new location.

## Walkthrough and local checks

The curriculum is a prototype with simulated embedding and clustering stages. See the [code walkthrough](docs/curriculum-prototype.md) and [local verification guide](docs/curriculum-prototype-checks.md).

## Verify the local API connection

The development API listens on port `3001`. Open `http://localhost:3001/api/health` to verify it started, then use the web URL printed by Vite in the other terminal. During local development, Vite forwards `/api` requests to the server on `3001`.

If analysis requests fail after a clean checkout, check the API terminal first and confirm you built the API before starting it. See the [server entry point](server/server.ts), [Vite proxy](vite.config.ts), and [package scripts](package.json).
