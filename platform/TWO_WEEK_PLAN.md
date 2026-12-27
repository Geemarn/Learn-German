# Two-week plan — A1 Learning Platform vertical slice

Compressed from the blueprint's 22-week roadmap. Scope is limited to Section 16's "first 10 working days" vertical slice **plus** 1 polished pilot lesson and 2 drafts.

See `DECISIONS.md` for locked stack. See `PROJECT_PROMPT.md` for how to brief each task.

## End-of-fortnight bar

A stranger can:
1. Register with email, pick German as target language.
2. Open Lesson 1 from the dashboard.
3. Read the intro, hear original audio with transcript, answer MC and gap-fill exercises.
4. See feedback and a saved attempt.
5. Refresh the page and resume with progress retained.
6. See due vocabulary in a review queue.

Deployed to staging behind Clerk auth. Not public.

---

## Week 1 — foundation and lesson runtime

| Day | Deliverable | Acceptance |
| :--- | :--- | :--- |
| 1 | pnpm monorepo; `apps/web`, `apps/api`; `packages/contracts`, `learning-core`, `ui`, `config`; GitHub Actions running lint, typecheck, test, build | CI green on empty scaffolds |
| 2 | Neon connected; Prisma schema: `User`, `UserProfile`, `Language`, `LearningPreference`, `Course`, `Unit`, `Lesson`, `LessonBlock`, `Exercise`, `ExerciseAttempt`, `Lexeme`, `VocabularyProgress`; first migration applied | `prisma migrate` runs clean on local and staging dev branch |
| 3 | Clerk integrated; `/login`, `/register`, protected `/app/dashboard`; `GET /api/v1/me`; ownership guard on every protected route | Can sign in and hit a protected API route; unsigned request is 401 |
| 4 | Content contract schemas in `packages/contracts` (block types, exercise schemas); seed script publishes Lesson 1 v1 as immutable versioned rows | `GET /lessons/<id>` returns a versioned payload; a second seed run creates v2, not overwrites v1 |
| 5 | Lesson page shell at `/app/lessons/[lessonId]`; typed block renderer for intro, vocabulary, grammar, audio stub, exercise group | Lesson 1 renders from DB with no hard-coded strings in React |
| 6 | Exercise runtime for multiple-choice and gap-fill; `POST /exercises/:id/attempts`; deterministic grader lives in `packages/learning-core` with unit tests | A correct answer returns `outcome: "correct"`; wrong returns `incorrect` with the right feedback; attempts persist |
| 7 | Feedback panel; lesson progress save; refresh-safe resume; one Playwright E2E smoke test: register → open lesson → answer → see feedback → refresh → see progress | E2E passes in CI |

**Week 1 push**: open a draft PR on Day 1, keep pushing daily. Stop and ask if `main` would need a non-fast-forward.

---

## Week 2 — content, audio, learner model, staging

| Day | Deliverable | Acceptance |
| :--- | :--- | :--- |
| 8 | Mistake capture: `Mistake` table, write on every wrong attempt, rules-based classifier (start with 4 categories: article/gender, verb form, word order, vocabulary choice); `GET /me/mistakes` | A wrong answer creates a row with a category; low-confidence cases get category `uncategorised` not a guess |
| 9 | Vocabulary flashcard MVP + review queue: SM-2-lite in `learning-core` as a pure versioned function; `GET /vocabulary/review-queue` | Due items appear after their interval; marking "got it" / "forgot" updates `due_at` |
| 10 | TTS pipeline: generate German audio per sentence for Lesson 1 via ElevenLabs; store in R2 with transcript, duration, checksum; audio player with sentence replay and slower playback | Lesson 1 plays end-to-end with transcript; audio-only mode works |
| 11 | Draft Lesson 2 and Lesson 3 as seed JSON (original content, marked `draft`); content validation: missing objective, missing answer key, invalid block type blocks publication | `pnpm content:validate` fails loudly on a bad seed; passes on good seeds |
| 12 | Progress dashboard: course map, unit cards, lesson states (locked/available/completed), due reviews count, recent mistakes; rules-based recommendation card | Dashboard renders for a seeded user with real data; `why this is recommended` text is visible |
| 13 | Accessibility pass on lesson player (keyboard, focus, labels, captions), mobile layout, loading/empty/error states, Sentry wired front and back, staging deployed | Lighthouse accessibility ≥ 95 on the lesson page; staging URL loads and auth works |
| 14 | Buffer + fix list; tag `v0.1-slice`; write `operations/HANDOFF.md` describing what is left to reach public launch | Tag exists; handoff lists the gap to the blueprint's Week 22 bar |

---

## Daily working rhythm (for AI-driven sessions)

1. Paste the session header from `PROJECT_PROMPT.md`.
2. I read `STATUS.md`, pick up the top task.
3. I state acceptance criteria in 3 bullets and make a todo list if > 3 steps.
4. I implement. Lint, typecheck, test after every substantive change.
5. I commit with a focused message and push.
6. I update `STATUS.md` with what shipped, what to verify, what is next.
7. You spot-check staging / the PR before closing the session.

## Hard rules for the fortnight

- No new vendors beyond `DECISIONS.md` without updating it first
- No library upgrades mid-slice unless security-driven
- No feature outside the acceptance list of the current day — park it in `STATUS.md` "Backlog"
- Reviewer sign-off on content is deferred to post-slice; all published lessons are `status: draft` except Lesson 1 which is `status: pilot` (not `published`)

## After the fortnight

Public launch still needs: full 12-unit content with qualified reviewer sign-off, legal review (GDPR DPIA, AI Act disclosures, Impressum, consumer terms), voice-actor or confirmed commercial TTS rights, billing, beta cohort evidence, and the full QA + runbook baseline from blueprint Sections 12–14 and 18. Plan for Weeks 3–10 of a longer runway, not another fortnight.
