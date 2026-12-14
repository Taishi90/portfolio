# Instructions for Claude

- Reply to the user in Vietnamese (all project content and code stay in English).
- **Before starting:** read `memories.md` (project structure, settled decisions, past bugs) so nothing has to be figured out from scratch.
- The portfolio owner's skills live in `skill.md` (the game reads this file directly) — edit skills there.
- Work in small steps, test it (`npm run dev`), and commit once it works.

## Team: Opus orchestrates, Sonnet and Haiku do the work (set 2026-12-14)

- The main session (Opus) plans, splits the work, writes the briefs, checks the results and makes the decisions. It does not do the bulk of the work itself.
- Delegate each piece with the Agent tool, choosing the model by difficulty:
  - **Haiku** (`model: "haiku"`): simple, mechanical work — searching/reading files, renaming, small text or data edits, running a build and reporting.
  - **Sonnet** (`model: "sonnet"`): normal work — implementing a feature, CSS/layout, debugging a clear bug, writing or updating docs.
  - **Opus itself**: only what needs judgment — planning, hard bugs that a subagent could not fix, design decisions, final review.
- Each brief says: which files, what to change, what "done" looks like, and how to test it. Two subagents never edit the same files at the same time.
- A subagent's report is not proof: Opus checks the diff and the result (build, browser) before committing or telling the user.

## Autonomy (set 2026-12-14)

- When a feature is done, test it yourself (build, browser preview at 375 / 1440 px, day and night, console errors) without asking.
- Then carry on with the next feature without asking. You may **commit and push** to `main` (pushing deploys the live site via GitHub Actions; check the run and the live site afterwards).
- Stop and ask only for important decisions: a big design or scope change, deleting the user's files or content, a new package, anything needing an account/login/payment, or a test still failing after 3 fixes.
- Never commit `AGENTS.md` or `PORTFOLIO_RESTYLE.md` (the user's private notes; the repo is public), secrets or `dist/`. Never force-push.

## Memories

- After every feature or notable fix, append an entry to the end of `memories.md` (template in that file): what was done, decisions, gotchas, what was not verified.
- Keep the "Current state — read first" section at the top of `memories.md` up to date, so a later session can pick up the work quickly.
