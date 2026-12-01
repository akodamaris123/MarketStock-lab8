# MarketStock

Stock, sales and credit book for a small shop. Express, SQLite (`node:sqlite`), plain HTML pages.

## Run it

Needs Node 22.5 or newer.

```
npm install
cp .env.example .env
npm run seed
npm run dev
```

Open http://localhost:3000. Demo logins after seeding:

| Role      | Phone     | Password       |
| --------- | --------- | -------------- |
| Owner     | 670000000 | demo-owner     |
| Assistant | 671000000 | demo-assistant |

## Scripts

| Command          | Does                              |
| ---------------- | --------------------------------- |
| `npm run dev`    | Start the server, restart on save |
| `npm run seed`   | Add demo users and products       |
| `npm run lint`   | Check the code with ESLint        |
| `npm run format` | Format the code with Prettier     |
| `npm test`       | Run the Jest tests                |

## Structure

`src/routes` → `src/controllers` → `src/services` → `src/repositories` → SQLite.
Routes map URLs, controllers read requests, services hold the business rules,
repositories hold all the SQL. Try the API with the files in `requests/`
(VS Code REST Client extension).
