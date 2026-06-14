# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A minimal Express.js "Hello World" app deployed on [Render](https://render.com). The entire application is a single file (`app.js`) that serves one HTML page with a confetti animation.

## Commands

```bash
yarn          # Install dependencies
node app.js   # Start the server (default port 3001, overridable via PORT env var)
```

There are no tests, no lint scripts, and no build step.

## Architecture

The whole app lives in `app.js`:
- Creates an Express server listening on `process.env.PORT || 3001`
- Serves a single `GET /` route that returns inline HTML
- Sets `keepAliveTimeout` and `headersTimeout` to 120s (required for Render's load balancer)
- The HTML template is defined as a template literal at the bottom of the file after the server starts (hoisting is intentional since it's a `const` — the route handler captures it by reference at call time, not at definition time)

## Deployment

Deployed to Render with:
- **Build Command:** `yarn`
- **Start Command:** `node app.js`

Live at https://express.onrender.com
