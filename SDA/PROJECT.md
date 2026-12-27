# Project

**on-tap** is a static, browser-based Vietnamese exam-practice application. It lets users browse an exam library hosted in this GitHub repository, open the question PDF, answer questions in the browser, submit an attempt, and review the result.

## Application structure

- `index.html` is the exam-library entry point. `js/app.js` loads the repository tree and renders folders and exams.
- `js/github.js` reads the GitHub repository tree, recognizes an exam folder only when it contains exactly the two direct files `questions.pdf` and `answers.json`, and builds raw-content URLs.
- `exam.html` and `js/exam.js` implement the exam-taking page, answer parsing, progress, scoring, review, and PDF display.
- `js/store.js` stores downloaded exam assets in the Cache API and answer progress in local storage.
- PDF rendering uses the locally bundled PDF.js files under `pdfjs/`.

## Exam data contract

Each exam directory contains `questions.pdf` and `answers.json` directly. The accepted answer-key schema and question types are documented in [ANSWERS_FORMAT.md](../ANSWERS_FORMAT.md). Keep question order and displayed numbering aligned with the PDF.

## Repository conventions

- Exam discovery is derived from the GitHub tree on the configured branch in `js/github.js`; a third direct file or nested directory prevents a directory from being classified as an exam.
- Keep exam-specific content inside its corresponding directory under `exam/`.
- This repository currently has no checked-in package manifest or test runner; validate changes with focused data/schema checks and the browser workflow when available.
