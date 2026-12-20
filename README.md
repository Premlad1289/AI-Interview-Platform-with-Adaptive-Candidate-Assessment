# Live Interview AI Platform

An AI-powered mock interview and peer-practice platform featuring a 3D interactive avatar interviewer, real-time voice interaction, multimodal feedback analytics, and an AI resume analyzer.

## Key Features

- **3D Avatar Interviewer**: Interactive 3D interviewer built with Three.js, React Three Fiber, and Drei (`Avatar`, `Desk`, `Experience`).
- **Real-Time Voice & Chat**: Voice input/output using Web Speech, Whisper (`whisper-wasm` / `@xenova/transformers`), and TTS (`src/utils/tts.js`), paired with Groq/Gemini LLM-powered interview conversations.
- **Peer-to-Peer Mock Interviews**: Real-time peer matching and interview rooms powered by Socket.io (`PeerSearchPage`, `PeerRoomPage`).
- **Analytics & Multimodal Feedback**: Performance tracking, interview history, and multimodal feedback dashboards (`AnalyticsPage`, `MultimodalDashboardPage`, `ResearchPage`).
- **AI Resume Analyzer**: Analyzes resumes alongside historical interview performance (`ResumeAnalyzerPage`).
- **Authentication & Persistence**: User authentication and database persistence via Supabase.

## Tech Stack

- **Frontend**: React 18, Vite, Tailwind CSS, Zustand, React Router, Three.js (`@react-three/fiber`, `@react-three/drei`), Chart.js, Radix UI, Lucide React
- **Backend**: Node.js, Express, Socket.io, Supabase (`@supabase/supabase-js`)
- **AI & Speech**: Groq SDK (`groq-sdk`), Google Generative AI (`@google/generative-ai`), `@xenova/transformers`, `whisper-wasm`, `gtts`, Microsoft Cognitive Services Speech SDK

## Project Structure

```text
interview-platform/
├── backend/
│   ├── config/          # Database & environment configuration
│   ├── middleware/      # Auth & error handling middleware
│   ├── routes/          # API routes (interviews, analytics, resume, peer)
│   ├── services/        # Business logic (chatbot, interview, resume, analytics)
│   ├── sockets/         # Socket.io handlers (interview.socket.js, peer.socket.js)
│   └── app.js           # Express & Socket.io server entry point
├── src/
│   ├── components/      # 3D avatar, dashboards, layout, and UI components
│   ├── lib/             # Supabase client and utilities
│   ├── pages/           # Application pages (Landing, Dashboard, InterviewRoom, PeerRoom, etc.)
│   ├── store/           # Zustand state management (authStore.js)
│   ├── utils/           # TTS and helper utilities
│   └── App.jsx          # Main React router and auth listener
├── public/              # Static assets and local models
├── supabase-schema.sql  # Supabase database schema and RLS policies
└── package.json         # Root scripts and dependencies
```

## Quick Start

### 1. Install Dependencies

From the `interview-platform/` directory:

```bash
npm install
# or
pnpm install
```

Install backend dependencies if needed:

```bash
cd backend
npm install
cd ..
```

### 2. Environment Variables

Create a `.env` file in `interview-platform/` (and/or `.env.local` for Vite frontend variables). At minimum, configure:

- **Supabase**: `SUPABASE_URL`, `SUPABASE_ANON_KEY` (and `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` for the frontend)
- **LLM / AI**: `GROQ_API_KEY` and/or `GEMINI_API_KEY`
- **Server**: `PORT` (defaults to `5000`), `NODE_ENV`, `ALLOWED_ORIGIN`

### 3. Database Setup

1. Create a Supabase project.
2. Open the Supabase SQL Editor and run `supabase-schema.sql` to create the required tables (`interviews`, `peer_*`, etc.) and policies.

### 4. Run Development Servers

Run both the Vite frontend and Express/Socket.io backend concurrently from `interview-platform/`:

```bash
npm run dev
```

Or run them separately:

```bash
# Terminal 1 - Backend
npm run dev:server

# Terminal 2 - Frontend
npm run dev:client
```

### 5. Models & Assets

Place any local Whisper or 3D avatar models under `public/models` as described in [PIPELINE_VISUAL.md](file:///c:/Users/Prem/Desktop/college/2nd%20Year/sem%201/EDI/Project/interview-platform/PIPELINE_VISUAL.md). Large model files are git-ignored.

## Production Build

```bash
npm run build
npm start
```

## License

This project is licensed under **CC BY-NC 4.0** for non-commercial use.
For commercial use, contact the author to obtain a commercial license.
