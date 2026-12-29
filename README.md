# Atlas Analytics

One dashboard for four questions: how much, who leaves, which groups, which odd days.

<img src=".github/assets/poster.svg" width="100%" alt="Atlas Analytics. One dashboard for four questions: how much, who leaves, which groups, which odd days. Revenue: a forecast with its margin. Customers: risk of leaving, and groups. Odd days: the points that do not fit.">

## How it works

1. **Revenue**: a forecast with its margin.
2. **Customers**: risk of leaving, and groups.
3. **Odd days**: the points that do not fit.

## What is inside

- Interactive charts drawn with D3
- An API for each block of the dashboard

## Good to know

All figures are example data, made to show the interface.

## Run it

```bash
npm install
echo DATABASE_URL="file:./dev.db" > .env
npx prisma db push
npm run dev        # http://localhost:3000
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, D3, Prisma, SQLite.

## Licence

See [LICENSE](LICENSE).

---

Made by [Selma Haci](https://github.com/selmahacii).
