# HealthNav

Real-time hospital finder and health navigation system. Locate nearby hospitals, check facility availability (ICU, oxygen, ambulance, blood bank), and get directions — all in real time.

## Features

- Real-time hospital search by location
- Filter by available facilities (ICU, oxygen, ambulance, emergency 24/7, pharmacy, blood bank, trauma, pediatric)
- Search history tracking
- Interactive map interface
- SQLite-backed data persistence

## Tech Stack

- **Frontend**: Vite + TypeScript
- **Backend**: Express.js + TypeScript
- **Database**: SQLite (better-sqlite3)
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
npm install
```

### Environment Variables

Copy the example env file and fill in your values:

```bash
cp healthnav-realtime/.env.example healthnav-realtime/.env
```

See `.env.example` for required variables (Gemini API key, app URL).

### Run

```bash
npm run dev
```

## License

MIT
