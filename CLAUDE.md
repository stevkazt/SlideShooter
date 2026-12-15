# SlideShooter

## Pull requests (always)
- Never push to `master` and never merge anything yourself. Work on your own branch and open a pull request into `master`.
- The user (Johann) reviews and merges every PR by hand from the GitHub app.
- Write the PR title and description in plain, non-technical English that he can read and approve quickly. Keep it short and cover:
  - What changed and why, in a few sentences.
  - How to check it (what to open, tap or try).
  - Anything risky or that needs his action, such as a deploy, a setting or a data change. Write "Nothing" if there is none.

## Model choice
Pick the model for the task so tokens last the week.
- Default to Sonnet for everyday work: small fixes, UI tweaks, copy changes, PR conflicts, checks, docs.
- Opus only for big jobs: architecture, data model or migration design, hard multi-file debugging, large redesigns. If a task looks like that, say so at the start so I can switch with `/model`.
- Use Haiku subagents for searching and reading files; don't reread the whole repo when a targeted search will do.
- Long sessions cost more per turn, so:
  - Same job, soon after: continue that session.
  - New job, or an hour later: start a fresh session, or `/clear` in the same one.
  - Session getting long: `/compact`, or start fresh with a short note of where it stands.
