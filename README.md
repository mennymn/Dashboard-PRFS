# PRFS Lesson Lab

Interactive lessons for the PRFS course (EC). Every definition and every problem from the notes has its own animation, with hints, an answer checker and real-life EC applications.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The course dashboard: one card per module, with each student's progress |
| `module-1.html` | Module 1 · Discrete Probability Distributions (7 sessions, 72 problems) |
| `module-2.html` | Module 2 · Continuous Probability Distributions (8 sessions, 80 problems) |
| `offline/` | The same lessons with the maths renderer built in, for use without internet |

Keep the folder structure as it is: the dashboard links to `module-1.html`, `module-2.html` and `offline/…`, and every lesson has a "← PRFS course" link back to `index.html`.

## Put it on GitHub Pages

1. Create a new repository and upload everything in this folder (including the `offline` folder).
2. In the repository, open **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and save.
3. After a minute or two the site is live at `https://<your-user-name>.github.io/<repository-name>/`.

## Add the next module

1. Put the new lesson next to `index.html` as `module-3.html` (and, if you have one, its offline copy as `offline/module-3-offline.html`).
2. Open `index.html`, find `const MODULES = [`, copy one entry and change its fields: `n`, `title`, `file`, `offline`, `blurb`, `sessions`, `problems`, `animations`, and `key`. The `key` must be `'lesson:'` followed by the new lesson page's `<title>` (for example `'lesson:Random Processes Lab'`), so the progress bar can find the saved answers.
3. `SOON` sets how many "coming soon" cards appear after the last module.
4. In the new lesson, keep a link back to the dashboard: `<a class="back-link" href="index.html">← PRFS course</a>`.

## Notes

- Progress (problems solved, stars) is stored in each student's own browser on that device. Nothing is uploaded, and clearing browser data resets it.
- The pages open in a dark theme; the Light/Dark button is remembered across the dashboard and all lessons.
- The online lessons load fonts and the maths renderer from the internet; the offline copies only need the fonts (they fall back to system fonts without internet).
