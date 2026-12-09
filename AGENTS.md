# AGENTS.md

Static developer site on GitHub Pages: privacy policy, terms of use and `app-ads.txt` for the games of Flox1k.

## Tracking

- Features: `FEATURES.md`, IDs `SITE-n`, never renumbered or reused.
- Changes: `CHANGELOG.md`, one line per change with its ID, edited in the same commit as the page.
- Layout: `ARCHITECTURE.md`.

## Conventions

- The repository is public: every file is published as is. Never commit secrets, drafts or review notes.
- Pages are plain HTML5 with `/style.css`; no JavaScript, no trackers, no external fonts.
- Text is neutral English, no emoji.
- A policy or terms change updates the "Effective" date on that page.
- The facts in the privacy policy must match the game's code (permissions, SDKs, what leaves the phone). Check the game's `android/README.md` before changing them.
- `app-ads.txt` must stay at the site root; its publisher ID is the AdMob account's.

## Commands

- Preview: `uv run python -m http.server 8000`, then open <http://localhost:8000>.
- Publish: push `main`; GitHub Pages serves the branch root.

## Commits

One logical change per commit, subject up to 60 characters, a `Tested:` line in the body.
