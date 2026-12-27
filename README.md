# Movie Backup Web

A React and Vite web project for browsing or presenting movie content. The application uses Tailwind CSS and React Router.

## Tech Stack

- React
- Vite
- Tailwind CSS
- React Router
- Lucide React

## Prerequisites

- Node.js 20 or later
- npm

## Local Setup

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Available Scripts

```bash
npm run dev      # Start the local development server
npm run build    # Create a production build in dist/
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint
```

## Configuration

Use a local `.env` file for environment-specific values when they are needed. Vite variables exposed to the browser must use the `VITE_` prefix.

Example:

```dotenv
# VITE_API_URL=https://api.example.com
```

Never commit `.env` files, API keys, access tokens, passwords, or private credentials. `.env` and common credential/key file patterns are excluded by `.gitignore`.

## Project Structure

```text
src/
  App.jsx       # Main application component
  main.jsx      # React entry point
  index.css     # Tailwind CSS entry
public/         # Static public assets
```
