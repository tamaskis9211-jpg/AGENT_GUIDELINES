# Scripts, long jobs and sessions (every project)

How to use it:
- Read it before writing a script or starting a long job, when a host is
  blocked or rate-limited, and when building on another session's or
  repo's work or merging.
- The rules that guard pushes, deletes, kills and merges stay in
  `CLAUDE.md` ("Commands and scripts", "Sessions"): they apply always.

---

## 1. Scripts and jobs — when writing a script or running a long or heavy job

- Scripted edits match the exact old text and assert it occurs once.
  Anchor on a whole line (`\n## Unreleased\n`), not on a word that can also
  appear quoted elsewhere. Never edit by line number after other edits to
  the same file: the lines have moved.
- A job that runs for hours keeps a progress file in the repo (what is
  done, the next command), committed after each step, so a restart resumes
  instead of starting over.
- A script that changes shared state for a while (installs packages, edits
  config) puts it back in `trap` / `finally`, also when it fails, and checks
  that the restore itself worked.
- Never edit a file a running process is reading (a shell script mid-run:
  bash reads as it goes). Wait, or edit a copy and swap it in between runs.
- Don't run two heavy jobs that share files or the CPU at once (a build and
  a test run). A timing test that fails under load: re-run it alone, then
  decide whether it is flaky or real.
- A repeated manual procedure (a build, a screenshot pass) becomes a script
  in the repo, with its measured run time in its header.

## 2. Network workarounds — when a host is blocked or rate-limited

- Network workarounds (a blocked host, a rate limit): reproduce the exact
  failing request, try the fix on it, then rerun the whole job. Expect more
  than one cause (a redirect can lead back to the blocked host), and check
  whether filling a tool's list (mirrors, repositories) drops its defaults.
  A mirror only serves what it mirrors: when the failing artifact isn't
  there, the tool falls through to the next host in the list, so check
  where that artifact really lives and put that host before the blocked
  one.

## 3. Other sessions and repos — when building on their work, or merging

- When more than one session works on a project: take numbers that must be
  unique (build numbers, versions) from one file on the main line, and push
  them there.
- Before building on another session's work, find which branch it was
  pushed to. Bring in only what you need, and say what you left out.
- A commit that one repo records from another (an import, a vendored copy)
  must be on the source repo's main line. Check it (`git merge-base
  --is-ancestor`) before importing, or the next import from the main line
  silently drops it.
- A branch whose pull request is merged is finished: for new work, start it
  again from the main line.
- Know what a merge deploys. A merge that deploys (a server built from the
  main line) is a release: its pull request says so, and the docs' status
  lines change in it.
