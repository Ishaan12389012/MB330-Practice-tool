# MB-330 Field Kit

A one-file study app for MB-330 (Dynamics 365 Supply Chain Management Functional Consultant).

- `index.html` is the whole app. Open it in a browser, or host it anywhere.
- When opened from its Claude artifact link while signed in, progress syncs across devices through the person's Claude account (private per person).
- Hosted anywhere else (e.g. GitHub Pages), progress is saved in each person's browser (localStorage). Use Progress > Backup to move it.

## Put it on GitHub Pages
1. Create a new public repository on GitHub, e.g. `mb330-field-kit`.
2. Upload `index.html` to the root (Add file > Upload files > Commit).
3. Settings > Pages > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` > Save.
4. After a minute the site is at `https://<your-username>.github.io/mb330-field-kit/`.

## Edit the content
All content is in the `<script>` block: `DOMAINS`, `CARDS`, `QUESTIONS`, `LABS`.
Topics follow Microsoft's MB-330 skills outline (Oct 21, 2026). Explanations and questions were written by Claude from general knowledge, not copied from Microsoft or real exams. Cards marked "check this" should be verified on Microsoft Learn first.

## Exam topic checklist
`docs/mb330-study-topics.md` is the full MB-330 topic list (Microsoft's skills outline as of Oct 21, 2026, broken into study points). The ops console shows the same list at `ops-console/index.html#topics` ("Exam topics" in the sidebar), with a tick box per topic saved alongside the rest of your progress. The list data lives in the `TOPICS` constant in `ops-console/index.html`.

## Practice by exam topic
The Exam topics page has a column with the five exam areas. Each one opens its own question practice (`#topics/1` to `#topics/5`). The `QAREA` map in `ops-console/index.html` decides which area a question belongs to, by course, module, unit or single question. Questions mapped to 0, and the ones in the `OFFQ` list below it, stray from the exam outline and are hidden everywhere. Their data stays in the file because saved answers go by question position.
