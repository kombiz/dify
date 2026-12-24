# Blockers

Checked on 2026-12-24.

## Outside this repo

| Blocker | Who or what must move | Link | Blocks | How to check it is cleared |
|---|---|---|---|---|
| Archive or keep is not decided | the owner | none yet | #4, #6, #7 and all of V1 | the repository is archived, or `.plan/V1.md` names path B |

No upstream blocker. Release 1.21.0 is published.

## Inside this repo: order of work

| Item | Needs first | Why |
|---|---|---|
| Close #1 | nothing | `web/yarn.lock` is gone and `main` has a newer Mermaid |
| Path A: close #4, #6, #7, then archive | owner picks archive | an archived repository is read only, so close the PRs first |
| Path B: sync to 1.21.0 | owner picks keep | the sync brings most of the updates in #4 and #6, and all of #7 |
| Path B: close #4, #6, #7 | the sync | the bot versions are old by then |
| Path B: turn off bot updates | owner picks keep | it does not need the sync; new bumps would move the copy away from its release |
