# Deployment and launch

## Hosting platforms (all must use HTTPS)
InfinityFree free hosting serves the static HTML, CSS and JavaScript website. GitHub stores the source code and project documentation. ChatGPT (GPT-6.2) was used for AI-assisted development.

## Public URL
- Website: https://kamila-portfolio.rf.gd
- Repository: https://github.com/kamilamur/tsis01-24B030302

## Release tag
Planned: `v1.0`. Create the tag after final documentation and submission files are committed.

## Launch date
6 December 2026 (Almaty local time).

## Screenshots
- [English](evidence/deployment_en.png)
- [Russian](evidence/deployment_ru.png)
- [Kazakh](evidence/deployment_kk.png)
- [Mobile](evidence/deployment_mobile.jpg)
- [Hosting setup](evidence/hosting_setup.png)

## Deployment procedure
1. Create a free InfinityFree hosting account and select the subdomain.
2. Open File Manager and enter `htdocs`.
3. Upload `index.html`, `style.css` and `script.js` from iteration 2 directly into `htdocs`.
4. Remove the redundant default `index2.html` page.
5. Open the public website and perform smoke tests.

## Checks on hosted site
| Check | Reported result |
|---|---|
| HTTPS access | PASS |
| English language | PASS |
| Russian language | PASS |
| Kazakh language | PASS |
| Styles and pink design | PASS |
| Telegram link | PASS |
| Mobile access | PASS |

The student reported all seven checks as successful. A friend independently tried the published website, reported no problems and gave positive feedback about its appearance. No detailed independent test log was supplied.

## Hosting limitations
Free hosting may have resource limits and domain activation delays. The website does not require authentication or a database. Full cross-browser, accessibility and security audits have not been established by the reported smoke tests. Keep credentials private and retain the source in GitHub for future deployment.
