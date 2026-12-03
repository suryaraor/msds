# MSDS Notes

My notes, concepts and thoughts from the online **Master of Science in Data Science** at UT Austin (2024–2026).
Live at **https://suryarao.in/msds/**. GitHub Pages builds it with Jekyll; there is nothing to build locally.

| # | Course | URL |
|---|--------|-----|
| 1 | Data Exploration, Visualization, and Foundations of Unsupervised Learning | [/msds/viz](https://suryarao.in/msds/viz/) |
| 2 | Probability and Simulation-Based Inference for Data Science | [/msds/prob](https://suryarao.in/msds/prob/) |
| 3 | Machine Learning | [/msds/ml](https://suryarao.in/msds/ml/) |
| 4 | Foundations of Regression and Predictive Modeling | [/msds/reg](https://suryarao.in/msds/reg/) |
| 5 | Deep Learning | [/msds/dl](https://suryarao.in/msds/dl/) |
| 6 | Principles of Data Science | [/msds/pds](https://suryarao.in/msds/pds/) |
| 7 | Advanced Predictive Models for Complex Data | [/msds/apm](https://suryarao.in/msds/apm/) |
| 8 | AI In Healthcare | [/msds/aih](https://suryarao.in/msds/aih/) |
| 9 | Data Structures and Algorithms | [/msds/ds](https://suryarao.in/msds/ds/) |
| 10 | Advances in Deep Generative Models | [/msds/adgm](https://suryarao.in/msds/adgm/) |

## Adding notes

- **Course notes:** edit `courses/<slug>.md`. It's plain Markdown under three headings (Notes, Thoughts & takeaways, Resources); delete each `Nothing here yet.` line when you fill that section.
- **Key concepts:** each course has 20, one file each in `_concepts/<course>/<concept>.md`, served at `suryarao.in/msds/<course>/<concept>` (e.g. [/msds/adgm/mle](https://suryarao.in/msds/adgm/mle/)). The labels on the course page come from these files, ordered by `n:` in the front matter. To add or rename a concept, copy a file and change `n`, `slug`, `title`, `gist` and `permalink`. `source_label` / `source_url` (optional) add a "Read it in the magazine" button; the ADGM ones open the exact DEEP/GEN page.
Math works with `$inline$` and `$$display$$` (MathJax). Put images next to the notes, e.g. `courses/img/ml-svm.png`.

Course facts (instructor, summary, topics, order) live in `_data/courses.yml`. The order there is the order on the home page and the prev/next links.

Theme: UT Austin brand colors (burnt orange `#bf5700`, charcoal `#333f48`, accents from the UT brand center).
