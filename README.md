# Node.js TypeScript App

A Node.js application built with TypeScript and Express, running on port 3300.

## Setup

1. Install dependencies:
```bash
npm install
```


## Usage

### Development (with auto-reload)
Run the app in development mode with auto-reload:
```bash
npm run dev:watch
```

### Development (without auto-reload)
Run TypeScript directly with ts-node:
```bash
npm run dev
```

### Production
Build and run the compiled JavaScript:
```bash
npm run build
npm start
```

### Watch mode
Automatically recompile on file changes:
```bash
npm run watch
```

## API Endpoints

- `GET /` - Welcome message and server info
- `GET /health` - Health check endpoint

## Server

The server runs on **port 3300** by default.

Access the app at: http://localhost:3300

## Project Structure

```
.
├── src/           # TypeScript source files
│   └── index.ts   # Main server file
├── dist/          # Compiled JavaScript (generated)
├── tsconfig.json  # TypeScript configuration
└── package.json   # Project dependencies and scripts
```
