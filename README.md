# 🏀 TCG Arena

A full-stack **basketball trading card game**: collect player cards, open boosters, build decks and play matches.

Team project built at [La Plateforme_](https://laplateforme.io) (Marseille).

## Features

- **Authentication**: sign-up / sign-in, passwords hashed with bcrypt
- **Collection**: 48 cards in 3 themes (Legends, Talents, Specials), with ATK / DEF stats and positions
- **Boosters**: open packs (Bronze, Diamond, Legends, Talents) to unlock new cards
- **Deck builder**: build and save your decks
- **Game**: play matches with your deck
- **Marketplace** and **player profile** (level, cards)
- **Admin** routes to manage the game
- **API documentation** with Swagger

## Tech stack

| Front-end | Back-end | Database & tools |
|---|---|---|
| React 19 · TypeScript · Vite | Node.js · Express · TypeScript | PostgreSQL · Prisma |
| CSS | REST API · Swagger | Docker · Adminer |
| | Jest · Supertest | Git / GitHub |

## Architecture

```
tcg-arena/
├── frontend/        # React app (pages, components, services, store)
├── backend/         # Express REST API
│   ├── routes/      # auth, cards, collection, decks, boosters, players, admin
│   └── prisma/      # database schema
├── config/          # SQL init scripts for PostgreSQL
└── docker-compose.yaml
```

## Getting started

**Prerequisites:** Node.js 20+, Docker

```bash
# 1. Clone the repo
git clone https://github.com/anne-gaelle-bernard/Tcg-arena.git
cd Tcg-arena

# 2. Start PostgreSQL + Adminer
docker compose up -d

# 3. Install dependencies
npm install

# 4. Start the API (http://127.0.0.1:5000)
npm run dev:api

# 5. Start the front-end (http://localhost:5173)
npm run dev
```

Set the database connection in a `.env` file: `DB_HOST`, `DB_PORT` (5434 with Docker), `DB_NAME`, `DB_USER`, `DB_PASSWORD`.

| Service | URL |
|---|---|
| Front-end | http://localhost:5173 |
| API | http://127.0.0.1:5000/api |
| API docs (Swagger) | http://127.0.0.1:5000/api-docs |
| Adminer | http://localhost:8081 |

## Tests

```bash
npm test
```

## Team

- [Anne-Gaëlle Bernard](https://github.com/anne-gaelle-bernard)
- [Jeffry Khalife](https://github.com/jeffry-khalife)
