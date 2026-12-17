# SSC PYQ Dashboard

An offline-capable dashboard for **SSC previous-year questions (2019–2026)** with detailed solutions. Browse every question by subject, topic, sub-topic, exam, tier and year, see which questions repeat across papers, save the ones you want to revisit, and export any filtered set to PDF.

**Live site:** https://ashish7836.github.io/ssc-pyq-dashboard/
*(Turn on GitHub Pages first: Settings → Pages → Deploy from a branch → `main` / `(root)`.)*

---

## At a glance

| | |
|---|---|
| Questions | 144,941 |
| Papers (exam sittings / shifts) | 1,397 |
| Exams | 7 – CGL, CHSL, CPO, GD Constable, MTS, Selection Post, Stenographer |
| Years | 2019 – 2026 |
| Subjects | 5 – English, Quantitative Aptitude, General Intelligence & Reasoning, General Awareness, Computer Knowledge |
| Syllabus map | 89 topics and 455 sub-topics |
| Repeated questions | 1,125 repeat groups (same question asked in different papers) |
| Detailed solutions | 144,927 questions |

### Questions per exam

| Exam | Tier / paper | Questions |
|---|---|---|
| CGL | Tier 1 – 24,200 · Tier 2 – 1,200 | 25,400 |
| CHSL | Tier 1 – 29,899 · Tier 2 – 539 | 30,438 |
| CPO | Paper I – 12,000 · Paper II – 1,000 | 13,000 |
| GD Constable | – | 27,379 |
| MTS | – | 27,750 |
| Selection Post | – | 11,975 |
| Stenographer | – | 8,999 |

### Questions per subject

| Subject | Questions |
|---|---|
| English | 39,733 |
| Quantitative Aptitude | 33,251 |
| General Intelligence & Reasoning | 35,529 |
| General Awareness | 36,209 |
| Computer Knowledge | 219 |

---

## Repository contents

| File | What it is |
|---|---|
| `index.html` | The whole dashboard in one file (HTML, CSS, JavaScript and the compressed question data). About 12 MB. |
| `solutions_part1.js`, `solutions_part2.js`, `solutions_part3.js` | The detailed solutions for all questions, compressed in chunks. About 47 MB in total. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

> **Important:** keep the three `solutions_part*.js` files in the same folder as `index.html` and do not rename them. Without them the dashboard still opens, but no solutions are shown.

---

## Using it

### Online
Open the live site above. The first visit downloads about 59 MB (the data and solutions); after that your browser caches it.

### Offline / on your computer
Download all four files (`index.html` and the three `solutions_part*.js` files) into one folder and open `index.html` in a current version of Chrome, Edge, Firefox or Safari. Question and solution **images** are loaded from the original dataset's image server, so they need an internet connection.

---

## Features

### Pages
- **Overview** – totals, a subject breakdown, an exam-by-year bubble chart (click a bubble to read those questions) and the most-asked topics with a per-year sparkline.
- **Syllabus map** – pick a subject, then open any topic to see a sub-topic × year heat-map. Everything is clickable: a sub-topic opens that sub-topic's questions, a year heading opens that topic for that year, a cell opens that sub-topic in that year, and "Read all…" opens the whole topic. A "Jump to a topic" menu and an exam filter are included.
- **Question bank** – the main reading view, 20 questions per page.
- **Repeated** – questions that appeared in more than one paper, with the minimum number of repeats and subject/topic filters.
- **Saved** – every question you bookmarked, with search, a subject filter, PDF export and Clear all.

### Filters (Question bank)
- Subject → Topic → Sub-topic (cascading)
- **Exam** (multi-select)
- **Tier / paper** (multi-select): Tier 1, Tier 2 (CGL, CHSL) and Paper I, Paper II (CPO)
- **Year** (multi-select)
- Repeated only
- Free-text search across question and options
- Sort: newest first, oldest first, or by topic
- The filter card scrolls with the page and can be hidden or shown; a one-line summary of the active filters stays visible.

### Questions and solutions
- Each question shows the exam, tier, year, date and shift, its topic and sub-topic, a question number, and its four options.
- **The correct option is ticked in green by default.**
- **Show solution / Hide solution** on each question reveals the detailed solution only. A global **Expand all solutions** switch opens every solution on the page.
- Repeated questions show "Asked N×" and list every paper they appeared in.
- A **Save** button on each question bookmarks it; the saved icon in the top bar shows the count.

### Themes
- **Light and Dark** mode.
- **10 colour themes**, chosen from a preview-card menu in the top bar: Violet, Ocean, Forest, Sunset, Graphite, Rose, Teal, Amber, Neon and Contrast. Each works in light and dark. Your choice is remembered.

### Export to PDF
The Export PDF button turns the **current filtered list** into a designed PDF (cover page with the filters applied, sections by subject, topic and sub-topic, colour-coded exam labels). Options: show answers, show repeat years, and include detailed solutions. The export is capped at 1,500 questions at a time; narrow the filters for larger sets. It uses the browser's print dialog, so choose "Save as PDF".

### Links and navigation
- Every page and filter state has a shareable URL, for example `#/bank?s=0&e=0&tr=0&y=3` (English, CGL, Tier 1, one year). The browser's back button works.
- A floating **back-to-top** button appears after you scroll down.

### Other
- Saved questions and theme choices are stored in your browser's local storage, so they stay on that browser and device.
- Layout adapts to phones and tablets.

---

## Where the data comes from

Question text, options, answer keys and solutions come from the public dataset
[`akarohitmishra/repeatermock-subjectwise-db`](https://github.com/akarohitmishra/repeatermock-subjectwise-db) (one JSON record per question, grouped by exam, paper type and subject).

How this dashboard was built from it:

1. **Classification.** Each question is assigned a subject, topic and sub-topic using a rule-based classifier built on the SSC syllabus structure (the dataset's chapter labels plus text rules). It is automatic, so a small number of questions may sit in a neighbouring topic.
2. **Repeat detection.** Questions are normalised (lower-cased, punctuation and image tags removed) and matched on question text plus options, and on question text plus the answer. Matches are merged into groups and kept only when they come from different papers.
3. **Solutions.** Each solution was matched to its question by exam, paper date, shift, and normalised question and options. 144,927 of the dataset's 144,944 records matched. Repeated banner images were removed and the text was packed into chunks, which are decompressed in your browser only for the questions on screen.
4. **Single-file app.** The question data is compressed and embedded in `index.html`; the app is plain JavaScript with no framework and no server.

### Checks done
- For about 17,850 solutions that state their answer as "correct answer is Option N", the stated option agrees with the dashboard's answer key in all but 182 cases (about 99%).
- Counts for the Tier filter were checked against the data (for example CGL Tier 2 = 1,200 and CPO Paper II = 1,000).

---

## Known limitations

- A few solutions are missing: 17 questions did not match a solution record, and the dataset itself has some empty solution fields.
- Topic and sub-topic labels come from an automatic classifier and are not hand-verified.
- Question and solution images need internet access.
- The first load is large (about 59 MB) because everything is bundled for offline use.
- Saved questions live in one browser's local storage; clearing site data or switching browsers removes them.
- PDF export is capped at 1,500 questions per file.
- Computer Knowledge has only 219 questions because that is all the source dataset has for the subject.

---

## Credits and licence

Question content belongs to the original examination authority (Staff Selection Commission) and the dataset it was collected into; this repository only provides a viewer for it. Please check the source dataset's terms before reusing the question content.
