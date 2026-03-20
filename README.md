# Google Stitch MCP Server

An MCP server that connects AI agents to [Google Stitch](https://stitch.withgoogle.com), Google's AI-powered UI design platform.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and add your Stitch API key:
   ```bash
   cp .env.example .env
   ```

3. Add to Claude Code:
   ```bash
   claude mcp add stitch -- npx tsx src/index.ts
   ```

## Available Tools

Once connected, the following Stitch tools are available:

- **create_project** — Create a new Stitch project
- **list_projects** — List all projects
- **generate_screen_from_text** — Generate a UI screen from a text prompt
- **list_screens** — List screens in a project
- **get_screen** — Get screen details
- **get_screen_code** — Get the HTML/code of a screen
- **get_screen_image** — Get screenshot of a screen

## Development

```bash
npm start        # Run the server
npm run dev      # Run with file watching
npm run build    # Compile TypeScript
```
