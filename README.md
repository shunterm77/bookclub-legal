# BookClub — Legal

Public hosting for the [BookClub](https://github.com/shunterm77/BookClubApp) app's Privacy Policy and Terms of Use, served via GitHub Pages. This repo is intentionally public; the app's source stays private.

- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Use
- `index.html` — landing page linking to both
- `style.css` — shared styling

## Editing

The canonical editable copies live as Claude Docs (linked in the comments of the source Markdown in the app repo at `docs/legal/`). When those change, update the HTML here and push.

**Before linking from the app:** set the effective date (currently flagged `[to be set on publish]`) in both `privacy.html` and `terms.html`.

## URLs

Once GitHub Pages is enabled (Settings → Pages → Deploy from branch `main`, folder `/`):

- https://shunterm77.github.io/bookclub-legal/privacy.html
- https://shunterm77.github.io/bookclub-legal/terms.html

Put these in the app's `src/constants/Legal.ts`.
