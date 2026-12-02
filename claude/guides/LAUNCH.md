# Launch checklist (every project)

How to use it:
- Read it when planning a new project (to choose what it will need) and
  before a release (to check what it has).
- Skip the sections whose "When" doesn't apply.
- Security items live in `SECURITY.md`; this file links to them and never
  repeats them.
- Project rules may rule items out or be stricter (e.g. a project that
  forbids analytics has none); a real conflict goes to the user.
- In the release report, list what was checked, what doesn't apply, and
  what is knowingly left out.

---

## 1. Testing — always

- **Unit tests** for logic: rules, scoring, parsing, money, dates. Keep logic
  in pure functions so it can be tested without screens.
- **A regression test for every fixed bug,** written to fail before the fix.
- **Smoke tests:** the main flows end to end (start, play or buy, finish) and
  every server endpoint answering, run in CI.
- **Content checks:** rules about data (word lists, puzzles, configs) written
  as tests, not hoped for.
- **Devices** (apps, responsive sites):
  - a small and a large phone, an old Android version, a tablet if supported;
  - light and dark mode; the largest text size; landscape if supported
    (and on a 600 dp+ screen even if not: `UI_UX.md` §4, Orientation).
- **Slow and broken networks:**
  - throttled (3G), offline, the connection dropping in the middle of an
    action, the server down;
  - nothing hangs, nothing is lost silently, and the user is told what
    happened.

## 2. Delivery — when there is more than a local prototype

- **CI on every push:** typecheck, lint, tests, the dependency audit and
  secret scan (`SECURITY.md` §4, §10).
- **CI costs:** expensive jobs (macOS/iOS, emulators, release builds) run
  manually or on a schedule, not on every push. They use up the monthly
  minutes, and then every check stops.
- **A job that fails within seconds, with no runner and no log,** is the
  platform or the account (billing, spending limit), not the code. The
  check run's annotations say why. Check the other runs and the billing
  before touching code.
- **While CI can't run,** run its checks locally before every push, and
  say that each push wasn't checked on a clean machine: list what CI does
  that the local run doesn't (secret scan, audit, a clean install, platform
  builds). Once CI runs again, read its first result before calling the
  work done.
- **Each CI job has a local equivalent,** written in the project's
  environment notes as exact commands (the same pinned tool versions and
  checksums as CI), so any session can run them when CI can't.
- **Make it one script** that runs every CI step in order (a clean install
  from the lockfile, the checks, the audit, the secret scan) and prints
  "NOT RUN: <step>" for any step it can't do. Gate the push on its exit
  code. A list of commands gets run partly, or after the push.
- **CD:** deploys come from CI or the platform, never from a laptop.
  Releases are reproducible from a commit.
- **Staging:** once real users exist, a staging environment (or preview
  deploys) with its own data and keys, used before production.
- **Rollback:** see `SECURITY.md` §8. Know the exact command or button
  before you need it: try it once before launch, and write the steps down.
- **Mobile:** a staged rollout on the stores; tester builds before store
  builds; old app versions keep working with the server (version the API
  and messages).
- **Store ids** (Android package name, iOS bundle id) can't change after the
  first store upload. Settle them, and rename any that carry another
  product's name, while only testers exist.
- **Before opening the store accounts,** read the store's own setup guides
  against the project's store notes. They ask for things the notes may lack
  (rating questionnaires, account verification on a real device, a default
  release to other device types).
- **Domain:** a custom domain with SSL (automatic renewal), redirects
  between `www` and the bare domain, HSTS (`SECURITY.md` §7).

## 3. Observability — when there is a server or real users

- **Error tracking** (crashes and exceptions, client and server), with
  releases tagged. Strip personal data before sending.
- **Logging:** structured, with request ids, and a retention period. Never
  log secrets or personal data (`SECURITY.md` §9).
- **Uptime monitoring:** an external check of the main endpoint, which
  alerts someone.
- **Performance monitoring:** response times, slow queries, app start time,
  bundle size; a budget for each that matters.
- **Alerting:** on errors, downtime, spikes in traffic or cost, failed
  backups. Alerts go to a person who will see them; few, and each one
  actionable.
- **Analytics:** only if the project needs and allows it. Decide what
  question it answers; prefer privacy-friendly, cookieless tools; disclose
  it in the privacy policy.

## 4. Data — when anything is stored

- **Backups and restore tests:** `SECURITY.md` §6.
- **Indexes** for the main queries; check query plans before traffic grows.
- **Migrations:** versioned and reversible; saved formats versioned, with old
  data migrated or rejected clearly.
- **Damaged saved data** (on a device or a server): a failed or unreadable
  read never leaves the product loading forever. Start fresh, keep the
  unreadable data aside, and never let a write after a failed read replace
  it. Test every store with damaged data, in one test over all of them.
- **Spending caps and billing alerts:** `SECURITY.md` §5.

## 5. States and UX — always, for anything with a screen

- **Every screen has its states designed:** loading, empty, error, offline,
  and success. No blank screens and no endless spinners.
- **Web:** real 404 and 500 pages, with a way back.
- **Errors say what happened and what to do next,** in the user's language.
- **Accessibility and look-and-feel:** follow `UI_UX.md`.

## 6. Web — when there is a public website

- **SEO:**
  - unique titles and meta descriptions;
  - a `sitemap.xml`, and a `robots.txt` that doesn't block what should be
    found;
  - canonical URLs;
  - structured data (JSON-LD) for the content type;
  - correct `lang`.
- **AEO** (answer engines, AI search): clear headings, direct answers near
  the top, structured data, crawlable content without JS-only rendering,
  and an `llms.txt` if it helps.
- **Sharing:** OG and Twitter card tags and images (1200×630), a favicon and
  app icons, a web manifest.
- **Images:** modern formats (WebP/AVIF), correct sizes, lazy loading,
  dimensions set (no layout shift).
- **Caching:** long cache for fingerprinted assets, short or none for HTML
  and API data; a CDN for static files.
- **Core Web Vitals** checked (Lighthouse or PageSpeed) on a mid-range phone.

## 7. Email — when the product sends email

- **SPF, DKIM and DMARC** on the sending domain (start DMARC at `p=none`,
  then tighten). Without them, mail lands in spam, and the domain can be
  spoofed.
- **Password reset and email verification actually arrive** and work end to
  end, from a fresh account, with mail from a real provider (security rules:
  `SECURITY.md` §2).
- **Unsubscribe** for anything that isn't transactional.

## 8. AI features — when the product calls an LLM

- **Evals:** a fixed set of real inputs with expected outputs or grading
  rules, run on every prompt or model change. Track the score.
- **Prompt injection:** test with hostile inputs; the rules are in
  `SECURITY.md` §3.
- **Fallback when the model API is down or slow:**
  - timeouts, retries with backoff;
  - a clear message or a degraded mode;
  - never a hang.
- **Token limits:** count or estimate tokens; trim, summarise or chunk long
  inputs; handle "context too long" and cut-off output on purpose.
- **Cost:** a cap per user and per day (`SECURITY.md` §5); the cheaper model
  for simple steps.
- **Summaries of users' text** (feedback, messages):
  - remove contact details (emails, phone numbers) before sending;
  - no tools for the model; validate its answer against a schema;
  - check every quote against the source text, and drop one that isn't
    there;
  - one input the model refuses or that breaks the call is retried alone,
    so it can't keep the whole batch out;
  - the provider's terms and the user's consent: `LEGAL.md` §2.

## 9. Legal and privacy — when there are users

- Follow `LEGAL.md`: published documents (privacy policy, terms, refunds,
  business details), consent and children, other products' names and
  looks, third-party assets and data, honest listings, and its release
  checklist.

## 10. Docs — always

- **A README:** what it is, how to run it, test it and deploy it. Agents get
  the project's `AGENTS.md` and docs folder (decisions, open items,
  environment, release).
- Keep them current in the same commit as the change.

## 11. Generated and numbered content — when content is built from lists

- **IDs, puzzle numbers and daily picks** that players can share or save
  are append-only. A rebuild never renumbers them; the build script refuses
  to, unless told explicitly.
- **Freeze anything derived from a list's size** (a daily pool, a cycle
  length), so adding content later doesn't change past or future days.
  Numbered days read frozen data (a checked-in list in its order, or the
  puzzles themselves), never the live list.
- **Pin it in a test:** a few days (the first, today, one years away) with
  their expected content, and the frozen file's size and hash.
- **Content picked by code** from a large dataset (hints, neighbours, words
  of the day) is filtered against a blocklist the user approves. Check the
  whole pool by script, not a sample.
- Invariant tests for the generated data: §1 "Content checks".

## 12. Real-time and multiplayer — when devices talk to each other

- **Replays and duplicates do no harm:** send the full current state of a
  thing, not a toggle or a delta, and number moves so old ones are ignored.
- **Timers and deadlines live on one side** (the host or the server).
  Clients get "time left" and compute a local deadline; a countdown counts
  from when the deadline was set, not from when the screen opened. Disarm a
  timer when its phase ends.
- **A rule that waits for every player** needs an answer for the one who
  never comes (a timer, removal, or an override). Ask the user which one.
- **Never ignore a send's result:** queue it, resend on reconnect, confirm
  it arrived, and undo it with a notice if it didn't (§1 "Slow and broken
  networks").
