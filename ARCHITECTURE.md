# Architecture

GitHub Pages serves the root of `main` as is (`.nojekyll` turns off Jekyll processing).

| Path | Purpose |
|---|---|
| `index.html` | Developer page: games, links to their policies, contact email. |
| `style.css` | The only stylesheet, light and dark themes by `prefers-color-scheme`. |
| `nemuria-dreams/privacy/index.html` | Privacy policy of Nemuria Dreams: Evermaze (SITE-2). |
| `nemuria-dreams/terms/index.html` | Terms of use of Nemuria Dreams: Evermaze (SITE-3). |
| `app-ads.txt` | Authorized ad sellers for AdMob (SITE-4). |

A new game gets its own folder `<game-slug>/privacy/` and `<game-slug>/terms/` and a card on `index.html`.
