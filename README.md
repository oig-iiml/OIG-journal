# OIG Journal

Operations and general-management news from the Operations Interest Group (OIG), IIM Lucknow.
Each story says what happened, why it matters, the management lesson and a possible interview question,
with a link to its source and a freely licensed photo from Wikimedia Commons.

## How the site is built

- `index.html` – the whole page (design and code)
- `stories.json` – all stories, one per line, newest first
- `img/` – story photos (credits are stored with each story in `stories.json`)
- `.nojekyll` – tells GitHub Pages to publish the files exactly as they are

## Adding a story

Add an entry to `stories.json` with the same fields as the others (`id`, `title`, `date`, `region`, `sectors`,
`short`, `summary`, `why`, `learn`, `question`, `angle`, `sourceName`, `sourceUrl`, and optionally `img`,
`imageCredit`, `imageAlt`, `imageSourceUrl`). Keep `short` to 60 words or fewer and use only photos you
have the right to use, with a credit.
