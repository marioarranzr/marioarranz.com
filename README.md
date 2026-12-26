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
| `NEXT_PUBLIC_BASE_URL` | Site URL (e.g. `https://marioarranz.com`) |
| `NEXT_PUBLIC_GITHUB_USERNAME` | GitHub username |
| `NEXT_PUBLIC_GITHUB_URL` | Full GitHub profile URL |
| `NEXT_PUBLIC_LINKEDIN_URL` | Full LinkedIn profile URL |
| `NEXT_PUBLIC_AVATAR_URL` | Avatar image path or URL |
| `NEXT_PUBLIC_PORTFOLIO_URL` | Portfolio domain |
| `NEXT_PUBLIC_AVAILABLE_FOR_FREELANCE` | `true` or `false` |
| `CONTACT_EMAIL` / `NEXT_PUBLIC_CONTACT_EMAIL` | Email used in the contact form |

## Content

- **Hero** — `components/hero.tsx`
- **Experience, projects, stack** — `lib/data.ts`
- **Page layout** — `app/page.tsx`
- **GitHub stars** — `app/api/fetch-github-stars/`
- **Project posts** — `app/api/fetch-project-posts/`

## Deployment

Hosted on a home NAS via [Coolify](https://coolify.io) (Next.js, port 3000), served through a Cloudflare tunnel (`coolify-nas`). `www` is also routed through the same tunnel.

To deploy: push to `master`. Coolify picks it up and rebuilds automatically.
