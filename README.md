# DevFlow

DevFlow is a full-stack Q&A platform for developers. Search and filter questions, post answers, vote on useful responses, and save threads to revisit. The platform also supports reputation and AI-generated answers.

[Browse the live question feed](https://devflow-kappa-jet.vercel.app/) · [Open the sign-in screen](https://devflow-kappa-jet.vercel.app/signin) · [Run locally](#run-locally)

## Application preview

![DevFlow’s live question feed with community posts, search, filters, and tags](devflow-question-feed.jpg)

The feed and sign-in image below were captured from the deployed app.

<details>
<summary>View the sign-in screen</summary>

![DevFlow’s real sign-in screen with email and password, GitHub, and Google options](devflow-sign-in.jpg)

</details>

### Try the question-to-answer workflow

1. Search for a topic such as React state and filter or page through the results.
2. Open a question to read its answers, or sign in and post a question of your own.
3. Add an answer, vote on a helpful response, or save the question for later.
4. With an OpenAI key configured, try generating an answer from a question.

```mermaid
flowchart LR
    B["Question feed"] --> Q["Question thread"]
    Q --> A["Answers and voting"]
    Q --> S["Saved questions"]
    Q --> G["Optional AI-generated answer"]
    A --> R["Reputation activity"]
```

## Stack

| Area | Tools |
| --- | --- |
| UI and routing | React, Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui |
| Server | Server Components, Server Actions, Node.js |
| Data and identity | MongoDB, Mongoose, NextAuth |
| AI and testing | OpenAI, Vercel AI SDK, Jest |

## Run locally

```bash
git clone https://github.com/t3ngho00/devflow.git
cd devflow
npm ci
```

Create `.env.local` and set `MONGODB_URI` to a development database and `AUTH_SECRET` to a generated NextAuth secret.

| Optional configuration | Environment variables |
| --- | --- |
| API client on a custom host or port | `NEXT_PUBLIC_API_BASE_URL` (defaults to `http://localhost:3000/api`) |
| GitHub sign-in | `AUTH_GITHUB_ID`, `AUTH_GITHUB_SECRET` |
| Google sign-in | `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` |
| AI answer generation | `OPENAI_API_KEY` |

```bash
npm run dev
```

Open [localhost:3000](http://localhost:3000).

| Command | Purpose |
| --- | --- |
| `npm test` | Run Jest |
| `npm run lint` | Run ESLint |
| `npm run build` | Create the production build |

## Code map

- [`app/`](https://github.com/t3ngho00/devflow/tree/master/app) contains pages and API routes.
- [`components/`](https://github.com/t3ngho00/devflow/tree/master/components) contains the UI.
- [`database/`](https://github.com/t3ngho00/devflow/tree/master/database) contains Mongoose models.
- [`lib/mongoose.ts`](https://github.com/t3ngho00/devflow/blob/master/lib/mongoose.ts) sets up the database connection.
- [`auth.ts`](https://github.com/t3ngho00/devflow/blob/master/auth.ts) configures sign-in and session behavior.
