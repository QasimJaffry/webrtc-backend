# WebRTC signalling backend

> **Archived.** Built in 2023 as the backend for a video-calling prototype. Kept for reference and no longer maintained. My current work is on [my profile](https://github.com/QasimJaffry).

A signalling server for WebRTC calls: Socket.io rooms for offer/answer/ICE exchange, a REST API over PostgreSQL with Sequelize, a layered controller/service/repository structure, and Swagger docs.

**Stack:** Node.js, Express, Socket.io, PostgreSQL, Sequelize, Swagger

## Run it

```bash
cp .env.example .env   # database settings
npm install && node server.js
```

Secrets come from environment variables. Nothing secret is committed.
