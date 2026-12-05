# I2IT Library

A lightweight library management app with a standalone Java server and a Node.js serverless app for deployment. Both provide a responsive green-themed interface and use CSV files for catalog, checkout, and account data.

## Run Locally

Install a JDK 17 or newer, open this folder in terminal, and run:

```bash
javac --add-modules jdk.httpserver Main.java
java --add-modules jdk.httpserver Main
```

Then open [http://localhost:8080](http://localhost:8080). To use another port, set the `PORT` environment variable or pass it after `Main` (e.g. `java --add-modules jdk.httpserver Main 8081`).

## Run the Node API

With Node.js 18 or newer, run `npm start` to start the API at [http://localhost:8080](http://localhost:8080). Successful account, catalog, checkout, and return changes are saved in the CSV files under `data/`.

## Deploy with Vercel

The Vercel configuration routes the app through the Node.js function in `api/index.js`; no Dockerfile or build step is required.

1. Import this repository in the [Vercel Dashboard](https://vercel.com).
2. Keep the default project settings and deploy. The app uses the `api/index.js` serverless function and includes a `package.json` Node.js runtime requirement.
3. Open the deployed URL. New users can create an account from the sign-in page.

> **Data storage:** CSV changes are written to local files. On Vercel, the app copies its starter data to `/tmp/i2it-library-data`, which is temporary, instance-local storage. Changes can be lost when an instance restarts and are not reliably shared between instances. This deployment is suitable for a demo, not durable production use. Before using it for real library records, replace CSV persistence with a shared database or another durable, shared storage service.

## Features

- Dashboard with catalog, available-copy, active-checkout, and overdue counts
- Search by title, author, or ISBN and filter by category
- Add books, check books out to students for 14 days, and record returns
- Remove books after all copies have been returned
- Register an account, sign in, and sign out; passwords are stored as salted PBKDF2 hashes
- Persistent CSV data and a starter collection for first-time use

The first visit opens the account sign-up page. Account records are stored in `accounts.csv`. Sessions last up to 12 hours or until sign-out.
