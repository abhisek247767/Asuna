# Asuna

Asuna is a workspace rental website for Liyue Workspaces. Customers can browse rooms by floor, estimate rental prices, and submit booking requests. Administrators can manage rooms, floors, employees, orders, and visitors, and view earnings.

## Technology

- Next.js 12 and React 17
- Chakra UI and Sass for styling
- Axios for API requests

## Getting started

### Prerequisites

- Node.js 20 for compatibility with the existing Next.js version
- npm
- A running Asuna backend API

### Install and configure

1. Install dependencies from the project root.

   ```bash
   npm ci
   ```

2. Create a `.env.local` file in the project root and replace the example address with your backend URL.

   ```dotenv
   NEXT_PUBLIC_API_URL=http://localhost:5000
   PRIVATE_API_URL=http://localhost:5000
   JWT_COOKIE_EXPIRES_IN=24
   ```

   `NEXT_PUBLIC_API_URL` is used by the browser. `PRIVATE_API_URL` is used by the Next.js server. They can differ if the backend has separate public and server-accessible addresses. `JWT_COOKIE_EXPIRES_IN` sets cookie expiration in hours.

3. Start the development server.

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3001](http://localhost:3001).

The backend is a separate service and is not included in this repository. Room listings, bookings, accounts, and administrative data require a compatible API.

## Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server on port 3001 |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build on port 3001 |
| `npm run eslint-check` | Run ESLint |
| `npm run format-check` | Check formatting with Prettier |

## Features

### Customers

- Browse rooms by floor and view room details and photos.
- Register, sign in, and manage a profile.
- Select rental months and years, check an estimated price, and submit a booking.
- View transaction history.

### Administrators

- Create and edit rooms, floors, and employees.
- Manage orders and room visitors.
- View lifetime earnings and individual income records.

## Project structure

```text
pages/        Website routes and Next.js API handlers
components/   Reusable interface elements and forms
utils/        API helpers, pricing, formatting, and route definitions
styles/       Custom Sass styles
public/       Images and other static assets
```

## Production

Set the backend URL environment variables in your hosting environment, then run `npm run build` and `npm start` for a Node.js deployment. Rebuild after changing `NEXT_PUBLIC_API_URL` so the browser receives the updated value.

The production build was verified with Node.js 20. Node.js 26 failed during page generation with the existing Next.js version.
