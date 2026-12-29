# marioarranz.com

Personal portfolio site for Mario Arranz, built with Next.js and Tailwind CSS.

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Configuration

Copy `.env.example` to `.env` and fill in your values:

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_GITHUB_URL` | Full GitHub profile URL |
| `NEXT_PUBLIC_LINKEDIN_URL` | Full LinkedIn profile URL |
| `NEXT_PUBLIC_AVATAR_URL` | Avatar image path or URL |

## Content

- **Hero** - `components/hero.tsx`
- **Experience, projects, stack** - `lib/data.ts`
- **Page layout** - `app/page.tsx`
- **Trading bot case study** - `app/projects/trading-bot/page.tsx`

## Deployment

Self-hosted with [Coolify](https://coolify.io) behind Cloudflare. Pushing to `master` triggers a new build and deploy.
