# Steam Player Count Tracker

A Cloudflare Worker that displays the current most-played games on Steam with live player counts.

## Features

- Real-time player count data from Steam API
- Top 25 most-played games
- Responsive design with hover effects
- Auto-refresh every 5 minutes
- Gold/silver/bronze highlighting for top 3 games
- Cached responses for better performance

## Tech Stack

- Cloudflare Workers
- Steam Web API
- Vanilla JavaScript
- HTML/CSS

## Development

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Cloudflare account (for deployment)

### Local Development

1. Clone the repository:
```bash
git clone <repository-url>
cd cloudflare-worker-steamdb-website
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

The worker will be available at `http://localhost:8787`

### Deployment

1. Login to Cloudflare:
```bash
npx wrangler login
```

2. Deploy to Cloudflare Workers:
```bash
npm run deploy
```

## Project Structure

```
├── src/
│   └── index.js        # Main worker script
├── wrangler.toml       # Cloudflare Worker configuration
├── package.json        # Project dependencies
└── README.md          # This file
```

## API Endpoints

- `/` - Main HTML interface showing the games
- `/api/games` - JSON API returning game data

## Data Source

The worker fetches player counts from Steam's public API (`ISteamUserStats/GetNumberOfCurrentPlayers`). No API key is required for this endpoint.

## License

MIT