# White Coat Path

A NEET study planner for Classes 11 and 12. Track lectures, notes and previous years’ questions, schedule four revision rounds, and plan study sessions.

[Open White Coat Path](https://mohsinkhooshru-cpu.github.io/white-coat-path/) in your browser. Tap the white coat to set a personal goal. On iPad, use Safari’s Share menu to add the planner to your Home Screen.

## Lecture counts

The tracker shows total, completed and remaining lectures for the chapters in view. Choose a class or subject to see its totals. Tap **Edit counts → Missing only** to enter several counts at once. Enter 1 for a one-shot, and leave any unknown counts blank.

The initial Physics total covers 127 lectures for Class 11 and 76 for Class 12. The remaining 56 chapters across the syllabus have no assigned lecture count. They only contribute to the total when you set a count or log a lecture.

## Your study data

Each browser keeps its own progress. To move from a preview, another device or another address, use **Settings → Backup** to export a JSON file from the original planner, then import it on the new site. Store that file privately. Never commit a backup to this repository.

## Syllabus and planning

The initial list covers the [NEET UG 2026 syllabus](https://neet.nta.nic.in/document/syllabus-for-neet-ug-2026-examination/) in 88 study entries. NEET 2027 is the default target. Check [NTA notices](https://neet.nta.nic.in/) for updates.

The Physics schedule uses Saleem Sir’s [Yakeen NEET 2.0 2027 lecture plan](https://static.pw.live/5eb393ee95fab7468a79d189/ADMIN/47ade971-c7cc-4583-b5c9-76683a8f7442.pdf). The 203 entries are planned sessions. You can adjust counts as the course progresses.

## Deployment

The self-contained release is `index.html`. It includes the app, illustration, fonts, icons and third-party notices. GitHub Pages serves it from the root of the `gh-pages` branch. The same build is also committed to `main`. Future releases should replace the HTML file at the same address to preserve access to saved progress.
