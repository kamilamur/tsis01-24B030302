# Agent instructions

## Scope
Maintain a static, responsive personal portfolio in Kazakh, Russian and English. Website source lives in `src/`; requirements, tests, design and evidence in `docs/`; AI exchanges in `ai/`; submission artifacts in `submission/`. No authentication, backend or paid dependencies are required.

## Commands
- Open `src/index.html` in a browser, or run `python -m http.server 8000 --directory src` from the repository root and visit `http://localhost:8000` for local development only.
- Optionally run `node --check src/script.js` if Node.js is installed. This is a syntax check, not a browser test.
- Execute manual checks in `docs/tests.csv`; record actual results and evidence. No automated browser suite is established.
- Deploy the three source files to InfinityFree `htdocs`; verify the public HTTPS site.

## Conventions
Use UTF-8, semantic HTML, responsive CSS, native controls and safe textContent rendering. Keep translation dictionaries consistent; use kk, ru and en internally. Preserve required test IDs and section markers. Keep meaningful commits and update documentation when behavior changes. Do not invent test results or AI transcripts. Never commit secrets, private photos or personal records. All public URLs and assets must use HTTPS.

## Acceptance criteria
- All three languages switch correctly and update HTML lang; preserve lang-kk, lang-ru and lang-en test IDs.
- Preserve intro, education, subjects, activities, projects, plans, contact and privacy data-section markers.
- UTF-8, viewport and meaningful title; alt text for any images; no horizontal overflow at 375 px.
- Keyboard navigation, language persistence and Back to Top work; essential links work over HTTPS.
- Keep requirements and tests traceable; record actual manual, independent and deployment checks, and disclose limitations.
- Keep source, documentation and final artifacts consistent before tagging v1.0.
