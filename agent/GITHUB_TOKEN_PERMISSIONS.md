# GitHub token permissions for a work chat

**Written 2026-12-19 from Kim's setup of Dana's token.** Use this page when a new token is made or an old one comes due. The goal is one shared set that lets an assistant do the full team job on `AskKim/A3-5`, `AskKim/buffy` and `AskKim/staging`.

## Write access (read this first)

Your connected GitHub auth acts like an admin token for every `AskKim` repo. You read any repo, and you write to every repo yourself: most of them are ordinary, so you commit or merge as usual on the default branch. `AskKim/A3-5` is the one that takes a queue: its `main` is protected, so your commit goes on a `queue-*` branch you make yourself and the Merge Train lands it. That covers `AskKim/buffy`, `AskKim/staging`, `AskKim/offline-pwa-engine`, `AskKim/pwa-cloud-sync` and every other plugin repo too. No work chat is needed for any of it (Kim, 2026-12-31).

Only these stay closed:

- `AskKim/A3-5` main: protected; your write reaches `main` only through the Merge Train queue. You make and push the `queue-*` branch yourself.
- `AskKim/Pedigree`: the live repo, never touched by an assistant.
- `AskKim/A3-6`: AI Studio only, off limits.

Before you send work away, say you cannot build something, or open a work chat, look at the repository list and check that repo's protection. This is shared rule 15 in `agent/WORKING_TOGETHER.md`. (Kim, 2026-12-20)

## Repos covered

The token covers every repo the `AskKim` account can write. That includes, at least:

- `AskKim/A3-5` (protected main; your own `queue-*` branch goes to the Merge Train)
- `AskKim/buffy`
- `AskKim/staging`
- `AskKim/offline-pwa-engine`, `AskKim/offline-pwa-starter` and the plugin repos such as `AskKim/pwa-cloud-sync`
- `AskKim/model-dash-test` (public; pushes straight to main, no train)
- `AskKim/private` (real sample data; never public)
- `AskKim/A3-6` (AI Studio only, off limits to every assistant)
- any repo the merch train lives in, added when it exists

## Where the writes come from

- Assistant shells have no GitHub credentials: `git push` fails from a work chat's terminal. Every write to GitHub goes through the connected GitHub app on the account, not through `git push`.
- A work-chat shell therefore cannot create a claim in `AskKim/staging` from its shell; claims and pushes go through the connected GitHub tools.
- A work chat is optional for repo work. Use one only for a job that needs its terminal, like running the checks, or for work too big for one turn.

## Permissions, in the order GitHub lists them

| Permission | Level | Why |
| --- | --- | --- |
| actions | read and write | read CI runs and logs; start, re-run or cancel a workflow (Pages deploy, merch train) |
| administration | read only | see branch protection and repo settings when checking if the repo is in trouble |
| code scanning alerts | read, or write to dismiss | the CodeQL alerts; CodeQL is the repo's security scan |
| commit statuses | read | commit status results (this replaces Checks, see below) |
| contents | read and write | push a queue branch, write code and docs straight to any repo, make tags and releases |
| dependabot alerts | read | dependency alerts |
| environments | read and write | only if a deploy uses an environment |
| issues | read and write | open, comment on and update issues |
| packages | write | only if the merch chain publishes packages or files on GitHub |
| pages | read | see Pages deploy status |
| pull requests | read and write | open, update and close pull requests |
| secret scanning alerts | read (optional) | the weekly security audit reads the repo itself, so this is optional |
| workflows | write | edit files in `.github/workflows` |

## Keep off the token

- `AskKim/Pedigree` (the live repo). Promotion to live runs on its own workflow secret.
- secrets, org and billing, repo admin (administration stays read only).

## Notes from the UI

- **Checks is gone.** GitHub removed Checks from fine-grained tokens, so it is not in the list. Use `commit statuses: read` plus `actions: read`.
- **Security events is not in the fine-grained list.** That permission belongs to GitHub Apps. The code scan alerts sit under `code scanning alerts` in the C's.
- A classic token would need the `repo` and `workflow` scopes over every repo. A fine-grained token limited to the repos above is the tighter fit.
- main protection on A3-5 already blocks a direct push, so `contents: write` there only reaches branches.
