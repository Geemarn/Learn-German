# Project prompt — A1 Learning Platform

Paste the relevant block at the start of every chat. Keep it short.

---

## Session header (always paste this)

```
Project: A1 Learning Platform — 2-week vertical slice.
Sources of truth:
- platform/DECISIONS.md (locked stack and scope)
- platform/STATUS.md (what shipped, what is in flight, what blocks you)
- platform/TWO_WEEK_PLAN.md (the day-by-day plan)
- Downloads/language_learning_product_engineering_blueprint.pdf (the long blueprint)

Working rules for you (the AI):
1. Read STATUS.md first. Pick up where it ends.
2. For anything > 3 steps, create a todo list.
3. Batch independent reads/searches as parallel tool calls.
4. After every edit: run lint, typecheck, and tests. Report failures plainly.
5. Never invent env vars, secrets, provider shapes, or vendor features. Ask.
6. Keep files under 300 lines. Refactor past that.
7. At the end of each task: update STATUS.md with "what changed, what to verify, what's next" and commit + push per the repo rule.
```

---

## Task template (fill in and paste)

```
TASK: <one sentence>
WHY: <blueprint section or user value>
ACCEPTANCE (user-visible or test-verifiable):
  - …
  - …
STAY INSIDE: <paths or modules>
OUT OF SCOPE: <list>
```

---

## Patterns I will follow

- **Scaffolding a module**: generate schemas first (`packages/contracts`), then API module, then web page. Never the other way round.
- **Adding a feature**: write the acceptance list, write failing test, implement, run test, update STATUS.
- **Fixing a bug**: reproduce with a test if cheap, then fix. Note the root cause in the commit message.
- **Content lesson**: produce as a versioned JSON seed in `packages/contracts` fixtures until the admin UI exists; migrate into DB via seed script.
- **Provider integration**: adapter interface in `learning-core` or a dedicated `packages/providers`, then a NestJS adapter module. No provider SDK calls from the web app.

---

## Anti-patterns I will refuse

- Hard-coding lesson content inside React components
- Importing NestJS, Prisma, React, or provider SDKs from `packages/learning-core`
- Trusting a `user_id` supplied by the client
- Adding Redis, a queue, or microservices before there is a measured need
- Writing scripts in files that will only run once
- Mocking data for dev or prod (tests only)
- Overwriting `.env` or committing secrets
