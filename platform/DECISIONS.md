# Decisions log — A1 Learning Platform (2-week vertical slice)

Locked on Day 0. Do not reopen unless a decision blocks delivery. New questions go in `STATUS.md` under "Blocked on you".

| Area | Decision | Notes |
| :--- | :--- | :--- |
| Working name | `platform/` for now; brand name deferred | Nothing in code may bake in a brand string |
| Repo | New GitHub repo, pnpm monorepo, private | Name: TBD on Day 1 |
| Package manager | pnpm 9 + Turborepo | Workspaces: `apps/*`, `packages/*` |
| Node runtime | Node 22 LTS | Blueprint mentions 26; 22 is the current Active LTS at time of planning. Confirm before Day 1. |
| Web | Next.js 15 App Router + React + TypeScript | Server components for shells, client only where interaction is required |
| UI | Material UI v6 + Emotion + token layer | No brand strings in tokens |
| Client data | TanStack Query v5 | No duplicated learning logic in the web app |
| API | NestJS 10 modular monolith, REST under `/api/v1` | OpenAPI generated from decorators |
| ORM | Prisma (latest stable major) | Pin exact version in CI |
| Validation | Zod shared schemas in `packages/contracts` | Runtime validation at every boundary |
| Database | Neon (managed Postgres 16/17) | Branching per env; dev branch for local |
| Auth | Clerk | Sessions + roles; MFA on admin |
| Object storage | Cloudflare R2 | CDN in front; audio and transcripts only in week 2 |
| TTS | ElevenLabs (German voices) | Fallback OpenAI TTS; verify commercial rights before any paid use |
| STT | Deferred | Not in the 2-week slice |
| AI feedback | OpenAI (gpt-4-class for bounded writing feedback) | Behind `AiFeedbackProvider` adapter; off by default |
| Hosting (web) | Vercel | Preview deploys per PR |
| Hosting (api) | Railway | Single service, autoscale off |
| Monitoring | Sentry (web + api) | Error + performance; product analytics deferred |
| CI | GitHub Actions | lint, typecheck, test, prisma migrate check, build |
| Design tokens | `packages/ui` | Colours, typography, spacing, focus, radii, breakpoints |
| Content storage | Postgres (versioned rows); media binaries in R2 | No lesson JSON committed to the repo after Day 4 |
| Feature flags | Simple env-based flags for v0.1 | No LaunchDarkly |
| Payments | Deferred | Not in 2-week scope |
| Beta cohort | Deferred | Not in 2-week scope |
| Legal review | Deferred to post-slice | Draft Impressum, privacy, AI disclosure stubs only |

## Out of scope for these 2 weeks (hard list)

- All 12 units and 48 lessons (we ship 1 pilot + 2 drafts)
- Animated dialogue scenes
- Billing, consumer terms, Impressum publication
- Public launch and public domain
- Pronunciation scoring
- Open-ended AI conversation tutor
- Native mobile apps
- Real beta cohort

## Scope cut order if we slip

1. Lesson 3 draft
2. Progress dashboard polish
3. Vocabulary flashcard MVP (keep review queue data model)
4. AI feedback stub (keep provider adapter interface)
5. Mobile layout polish (keep desktop + tablet)

Never cut: original curriculum review flagging, answer-key correctness, attempt persistence, auth ownership checks, accessibility of the lesson player, staging deploy.

## Decisions still owned by human (please confirm before Day 1)

- [ ] GitHub repo name and visibility
- [ ] Clerk project created, publishable + secret keys in `.env.local`
- [ ] Neon project created, `DATABASE_URL` in `.env.local`
- [ ] Cloudflare R2 bucket + API token
- [ ] ElevenLabs account + API key (and confirmed commercial use for the chosen voices)
- [ ] OpenAI account + API key (for optional AI feedback adapter)
- [ ] Vercel + Railway accounts linked to GitHub
- [ ] Sentry project (web + api)
- [ ] Node 22 LTS vs 26 LTS — pick one
