# मेधारोहम् · Medharoham

A free study site for Jharkhand students, ready to host free on GitHub Pages.

- **Class 6 to 10**: notes, practice questions and chapter tests, in Hindi and English.
- **Class 11 to graduation (Arts)**: notes and questions, in Hindi.
- **Jharkhand competitive exams** (Jharkhand GK, JPSC, JSSC, JTET, Jharkhand Police): notes, previous-year questions and tests, in Hindi.

Each chapter has three tabs: Notes, Practice (check each answer with an explanation) and Test (timed, 1 minute per question, score and review). Progress is kept in the browser. There is a हिन्दी / English switch, light and dark themes, and a layout made for phones.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site |
| `data/catalog.json` | Sections, classes or exams, and subjects |
| `data/index.json` | List of chapters (made by the build script) |
| `data/ch/*.json` | One file per chapter: notes and questions |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it online (no git needed)

1. Sign in to GitHub as `Medharoham` and open the repository `Medharoham`.
2. Press **Add file → Upload files**, drag in everything from this folder (keep the `data` folder), and press **Commit changes**. `.nojekyll` may be hidden on your computer: if so, use **Add file → Create new file**, name it `.nojekyll`, leave it empty and commit.
3. Open **Settings → Pages**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, and press **Save**.
4. After a minute or two the site is live at `https://medharoham.github.io/Medharoham/`.

## Add a chapter

Add `site-build/data/ch/<section>-<level>-<subject>-<NN>.json` (for example `school-c9-maths-03.json`) and run `python3 build.py`. The script checks every file (titles, notes, options, answers, explanations in each language the section uses) and rebuilds `site/`.
