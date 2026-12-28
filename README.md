# Mexpense AI

An AI-assisted expense tracker built with Next.js, Clerk, Prisma and PostgreSQL.

**Live demo:** https://mexpenseai.vercel.app

## Overview

Sign in, log expenses, see your spending in charts and get AI-generated insights about your habits. Expense data is stored per user in PostgreSQL, and AI features run through OpenRouter using the OpenAI SDK.

## Features

- Authentication with Clerk (sign in and sign up pages).
- Add and delete expense records with a description, amount, date and category.
- AI category suggestion based on the expense description.
- AI insights on spending patterns, with follow-up answers for individual insights.
- Best and worst expense highlights and spending statistics.
- Charts built with Chart.js.
- Expense history list.
- Light and dark theme toggle.
- About and contact pages.

## Tech stack

- Next.js 15 (App Router, server actions), React 19, TypeScript
- Tailwind CSS 3
- Clerk for authentication
- Prisma with PostgreSQL (`User` and `Record` models)
- OpenAI SDK pointed at OpenRouter
- Chart.js and react-chartjs-2

## Getting started

Requires Node.js 18+ and a PostgreSQL database.

```bash
npm install
```

Create a `.env` file with these variables (set your own values):

- `DATABASE_URL`
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`
- `NEXT_PUBLIC_CLERK_SIGN_IN_URL`
- `NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL`
- `NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL`
- `OPENROUTER_API_KEY` (`OPENAI_API_KEY` is used as a fallback)
- `NEXT_PUBLIC_APP_URL`

Then push the schema and start the dev server:

```bash
npx prisma db push
npm run dev
```

Open http://localhost:3000.

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server. |
| `npm run build` | Run `prisma generate` and create a production build. |
| `npm run start` | Serve the production build. |
| `npm run lint` | Run Next.js linting. |

## Project structure

```text
app/
  page.tsx, about/, contact/     # Pages
  sign-in/, sign-up/             # Clerk auth pages
  actions/                       # Server actions (records, AI insights, category suggestion)
components/                      # UI: charts, stats, record list, insights, navbar
contexts/ThemeContext.tsx        # Light/dark theme
lib/                             # Prisma client, AI client, user sync
prisma/schema.prisma             # Database schema
middleware.ts                    # Clerk middleware
```

## Deployment

Deployed on Vercel. Add the environment variables above in the Vercel project settings; the build script runs `prisma generate` automatically.

## Credits and license

This project is based on the open source [next-expense-tracker-ai](https://github.com/sahandghavidel/next-expense-tracker-ai) by Sahand Ghavidel, which is released under the MIT License.
