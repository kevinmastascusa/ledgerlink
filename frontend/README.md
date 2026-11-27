# LedgerLink Frontend

The frontend for LedgerLink, built with React, TypeScript and Material-UI (Create React App). So far it is one dashboard page with sample data; it doesn't call the backend API yet. The account, transaction and notification features live in the backend.

## What's here

- `src/pages/Dashboard.tsx`: the dashboard, with sample accounts and recent transactions
- `src/components/layout/MainLayout.tsx`: app bar and navigation drawer
- `src/components/common/Logo.tsx` and `src/assets/images/`: the logo
- `src/context/ThemeContext.tsx`: light and dark mode
- `src/App.test.tsx`: a React Testing Library test

## Tech Stack

- React 19 with TypeScript
- Material-UI 7
- React Router 7
- Jest and React Testing Library (through react-scripts)

## Getting Started

### Prerequisites
- Node.js 16.x or later
- npm 8.x or later

### Installation
1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm start
   ```

3. Open http://localhost:3000

## Available Scripts

- `npm start`: start the development server
- `npm test`: run the tests
- `npm run build`: build for production
