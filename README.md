# SC-100 Prep

Personal exam trainer for **Microsoft SC-100: Cybersecurity Architect** (installable web app for iPhone and iPad).

- 100 scenario questions + 2 case studies (15 questions), weighted like the exam and mapped to the skills measured as of October 21, 2026.
- Every option has a reason it is right or wrong; every question links to Microsoft Learn.
- Daily review with spaced repetition (wrong answers come back in 10 minutes, right answers after 1, 3, 7, 16, 35 days).
- Exam simulation with timer, case study first, feedback at the end and score history per domain.
- Flag questions, review what you missed, readiness score per domain.
- Offline after first load. Progress stays on the device, or syncs across devices through a secret gist (same mechanism as Lexi; Lexi's token can be reused).

Questions are original, written from Microsoft Learn documentation. They are not exam content.

Install: open https://shiirko89.github.io/sc100-prep/ in Safari → Share → Add to Home Screen.

## Files
- `questions.json` — the question bank (`questions[]` and `cases[]`). Types: `single`, `multi` (with `pick`), `yesno` (`statements`), `order` (`items`, `answer` = ids in order).
- `index.html` — the app. Bump `BUILD` together with `version.json`, the cache name in `sw.js` and `start_url` in the manifest when releasing.
