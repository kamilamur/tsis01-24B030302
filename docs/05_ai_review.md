# AI workflow and agentic review

## Context given to the agent
ChatGPT reviewed the iteration 2 archive (HTML, CSS and JavaScript portfolio), course requirements and author-reported manual checks. The live repository and hosted site were not independently verified.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Persist selected language | accepted | Improves repeat visits; storage exceptions are caught | src/script.js; T-14 |
| R-02 | Support keyboard navigation | accepted | Native links and buttons and skip link improve access | src/index.html; T-16 |
| R-03 | Add back-to-top link | accepted | Easier navigation on long page | src/index.html; T-15 |
| R-04 | Rename visible KK label to KZ / КЗ | corrected | Preserve required lang-kk marker and kk language metadata | src/script.js; T-13 |
| R-05 | Add a personal portrait | rejected | Optional; author and assistant discussed privacy; current design uses a monogram instead | src/index.html; privacy discussion |

## Verification and limitations
The author reported five passing manual checks on 2026-12-05. Static inspection confirms the language markers, eight content sections, UTF-8, viewport, textContent rendering and HTTPS Telegram link. On 6 December the author reported seven passing hosted smoke checks and positive feedback from a friend who tried the site. See 06_deployment.md. Browser automation, comprehensive accessibility and security audits, and full repository secret review remain pending. The single-file render function could be split in a future iteration for maintainability. The submitted design retains the monogram rather than a personal portrait. Automated static checks: 13 PASS (docs/evidence/automated_checks.txt). Manual test records: docs/tests.csv. Deployment evidence: docs/evidence/deployment_en.png, docs/evidence/deployment_ru.png, docs/evidence/deployment_kk.png and docs/evidence/deployment_mobile.jpg. The final commit is identified by tag v1.0 and the SHA supplied in the submission form.
