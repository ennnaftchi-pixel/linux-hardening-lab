# Day 0 — Repository verification

## What I did
- Confirmed the project folder exists at `/home/ennnaftchi/Projects/linux-hardening-lab`.
- Listed the repo contents and compared with the README layout (section 7.1).
- Confirmed `git status` reports a clean working tree on `main`, up to date with `origin/main`.
- Created the missing top-level folders: `infra/`, `ansible/`, `assessments/`, `attacks/`, `docs/journal/`, `tests/`.
- Added `.gitkeep` placeholder files in the empty folders so Git tracks them.

## What failed and why
- The six required top-level folders from README section 7.1 were not present in the initial clone.
- An empty folder is not tracked by Git, so a placeholder file is needed in each.

## What I fixed
- Ran `mkdir -p infra ansible assessments attacks docs/journal tests`.
- Ran `touch` for a `.gitkeep` file in each of the five leaf folders (`docs/journal` holds the journal file itself, so it needs no placeholder).

## One question I still have
- What is the practical difference between `.gitkeep` and `.gitignore` for keeping an empty folder in a repository?
