# 2026 Calendar App

A React-based wall calendar interface with month themes, date-range selection, and date-wise note tracking.

## Live Demo

Public URL: https://2026calender.vercel.app/

## Features

- Interactive monthly wall-calendar layout
- Next/previous month navigation with flip transitions
- Month theme accents and seasonal styling
- Date-range selection
- Date-wise notes with add/delete support
- Mobile-friendly responsive behavior

## Tech Stack

- React (Create React App)
- JavaScript (functional components + hooks)
- CSS + inline component styling

## Project Structure

```text
.
|- public/
|- src/
|  |- App.js
|  |- App.css
|  |- WallCalendar.jsx
|  |- index.js
|  \- index.css
|- package.json
\- README.md
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Run development server

```bash
npm start
```

App runs at `http://localhost:3000` by default.

## Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Runs tests in watch mode
- `npm run build` - Builds production bundle in `build/`

## Notes

- `node_modules` is excluded via `.gitignore` and should not be committed.
- The app was bootstrapped with Create React App and then customized for the calendar UI.
