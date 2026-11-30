# Briefs and mockups (every project)

How to use it:
- Read it when writing a brief, and before drawing a mockup of a new or
  changed screen.
- When to ask, what to ask and when to build stay in `CLAUDE.md` ("Ask
  before deciding"): they apply to every request, fixes included.
- Prototype mode: skip mockups unless the user asks (`CLAUDE.md`).

---

## 1. The brief — for every new app, feature or game rule

- Write the result as a brief file in the repo (the project's template if
  it has one): goal, what "done" is, behaviour or scoring, edge and abuse
  cases, a worked example with real values, and each decision marked "user"
  or "agent default".
- If the work needs a change to a shared contract or library (an SDK, an
  API, a message format), the brief names it, so it is agreed before
  building.
- Every change of mind updates, in the same commit, the brief's behaviour
  text, its decisions row (who decided, when) and the mockup.

## 2. Mockups — when the work has a screen

- Anything with a screen: show it before writing app code. Use a mockup
  image or rendered page of each new or changed screen, with real-looking
  content and the worst case (`UI_UX.md` §15). Get the user's OK on the
  look along with the brief.
- Every brief item that changes a screen is drawn, or the report says it
  isn't.
- A restyle across many existing screens (a type or card change everywhere):
  mock up one representative screen for the decision, then show real
  renders of every changed screen before anything reaches the main line.
  Say so in the brief.
- After every change to a mockup: render it again, look at it, send the new
  image and say it replaces the old one (users often look at the first one
  sent).
- When the user points at something you can't find, describe what is in
  that spot and ask. Don't redraw on a guess.
