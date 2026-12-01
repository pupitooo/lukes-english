# Luke’s English

Petr’s library of lessons with Luke, interactive HTML tests, listening practice and personal topics.

**[Open the study space](https://pupitooo.github.io/lukes-english/)**

## Adding materials

- Lessons: `content/lessons/YYYY-MM-DD/`
- Personal topics: `content/topics/topic-name/`

Upload related HTML, MP3 and other attachments into one folder. Preserve filenames and relative links. Import Anki packages directly in Anki. Optional `meta.json` provides a title, description, date, lesson number, tags and file labels; use the existing lesson as an example. New files are discovered even without metadata. For a quiz without “test” or “quiz” in its filename, set `"kind": "test"`.

Every push to `main` builds the catalog, checks local links and publishes `_site` through GitHub Actions. Pages uses GitHub Actions as its source. The site interface and metadata are English; tests, answer explanations and related review controls may use Czech.

See the [upload guide](https://pupitooo.github.io/lukes-english/help.html). Web uploads support files up to 25 MiB; use Git for larger files up to 100 MiB. Do not use Git LFS for Pages assets.

## My stories

Petr’s own texts live in `content/stories/<slug>.json`. The build renders each file into a page of the **My stories** topic card in the library (searchable, with done markers). Every story has a corrected version with the changes marked, the original wording hidden behind a toggle, the same story retold in other tenses and a Czech translation for each version. See `AGENTS.md` for the file format and the workflow.

## Anki review

The build adds shared review tools to the eleven current quizzes. Each graded question gets a checkbox; incorrect answers are selected by default and correct answers can be included manually. Conditional questions are reviewed only after both halves are graded. Baseline questions become available after submission. Graded radio choices stay locked; the baseline now has an explicit **New attempt** button, just like the personal tests. Retaking clears answers, feedback and review selections together.

The Anki panel and Copy action are visible before grading, with instructions and disabled actions until questions are selected. Copy can generate and copy the current prompt in one click. Builds use content-derived version parameters on library links, quiz pages, scripts, styles and catalog requests so cached files from an older release are not mixed with a new release.

The generated prompt contains only selected graded questions, answer choices, the user’s answers, the answer key, available explanations and a stable attempt/question identifier. It requests complete Czech sentences to translate into complete sentences in natural American English, with brief Czech context in parentheses only when needed to clarify grammar, time, meaning or formality. English gap fills are converted into sentence translation cards. It also requests deduplication and the existing local Anki workflow. No results are uploaded, and the site does not directly change Anki.

Copy uses the Clipboard API with a manual selection fallback. Native sharing is shown where available. A documented `codex://threads/new?prompt=...` link pre-fills the desktop composer; it is hidden on mobile, where copying/pasting or the system share sheet is available. No message is automatically submitted.

Review supports the supplied classic `Q`-array quiz formats with `#questions` or `#quiz`. Other uploaded HTML still opens normally; it does not acquire a new grading engine automatically.

The lesson 1 translation exercise has an individual answer reveal for each of its 50 sentences and three listening questions. Each item can also be selected for the shared Anki prompt, including while its answer is hidden. These exports contain the selected prompts, language targets and original solutions; they are manual requests for practice, with no recorded user answer or inferred mistake. Select all and clear selection are available in the Anki panel. Exercise pages opt into this mode with `data-anki-exercise` and the shared review assets.

## Local preview

Python 3.9 or newer is sufficient; no external packages are required:

```sh
python3 scripts/build.py
python3 -m http.server 8000 --directory _site
```

Open `http://localhost:8000`. All paths also work under the GitHub Pages `/lukes-english/` prefix. JavaScript is required. Done markers stay in the current browser; test results are not synchronized.

## Browser regression checks

Development checks use Playwright; production still builds with Python only:

```sh
npm ci
npx playwright install chromium webkit
npm test
```

The checks run every quiz with mobile touch interaction in Chromium and WebKit. They cover adjacent repeated answers (including the two `(nothing)` choices), independent radio groups, locked grading, reset, checkbox visibility and selection, prompt contents, copying and iframe navigation. To use an installed Chrome executable, set `TEST_CHROME_PATH`. Set `TEST_BASE_URL` to verify a deployed build instead of starting a local preview.

## Current lessons

Seven lessons are available, dated November 2 through December 1, 2026. Lesson 6 includes class notes, a listening recording and an interactive exercise with 35 graded questions plus a personal story task. Lesson 7 includes class notes, a listening recording and an interactive exercise with 35 graded questions plus a status update task.

## Initial content

- Lesson 1, November 2, 2026: 4 HTML materials and 2 MP3 files.
- Conditionals: 5 personal tests of 20 sentences, with two answers per sentence, plus one sentence-translation practice with all relevant conditional variants.
- Countable & uncountable: 5 personal tests of 20 questions.

Materials come from the supplied local lesson files and personal tests. This repository grants no additional license to their content.
