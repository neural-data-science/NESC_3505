# NESC_3505 (course website)

Public course site for NESC 3505 / PSYO 3505, built by GitHub Pages with Jekyll (theme: cayman), at https://neural-data-science.github.io/NESC_3505/. This repo is **public**: never add quizzes, answer keys, or student information. Those belong in the staff repo.

## Layout

- `README.md` — home page: current offering and links to past years.
- `syllabus.md`, `schedule.md`, `rubrics.md` — the **current** year's syllabus, schedule, and rubrics.
- `syllabus_YYYYf.md`, `schedule_YYYYf.md` — archived past years (e.g., `syllabus_2024f.md`). `syllabus_5001*.md` are the graduate-course (NESC 5001) versions.
- `Assignments/` — assignment instructions that are posted on the site.
- `schedules/` — planning spreadsheet. `_layouts/`, `_includes/`, `_sass/`, `assets/` — site theme.
- `syllabus2pdf.sh` — makes `syllabus.pdf` from `syllabus.md`.

## Starting a new year

1. Copy the current `syllabus.md` and `schedule.md` to `syllabus_YYYYf.md` and `schedule_YYYYf.md` for the year that just ended (2025-26 has not been archived yet: it becomes `_2025f`).
2. Add the archived year under "Past Versions" in `README.md`.
3. Update `syllabus.md` and `schedule.md` for the new year, and regenerate `syllabus.pdf`.

Do the same for the `_5001` files if the graduate version runs.

## Conventions

- Lesson links in `schedule.md` point to pages on https://neuraldatascience.io. When the textbook moves or renames a page, update the link here.
- Assessment names and weights must match across `syllabus.md`, `rubrics.md`, `schedule.md`, and the Brightspace gradebook. The 2025-26 materials had mismatches (see the errors list in the redesign proposal).
- Every `.md` file is published as a page, so keep notes for staff out of this repo. `CLAUDE.md` and `CLAUDE.local.md` are excluded in `_config.yml`.
- Work on a branch and open a PR; pushes to `master` go live.

## 2026-27 work (Saisha)

Carry the redesign decisions (staff repo: `redesign/NESC3505_redesign_proposal_2026-27.md`, `decisions.md`) into the syllabus grading table, schedule (lab structure, assessment dates), and rubrics, and fix the errors listed in the proposal.
