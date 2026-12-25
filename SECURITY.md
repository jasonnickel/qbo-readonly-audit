# Threat model - qbo-readonly-audit

For agents working on or reviewing this repo. Line numbers are as of the commit that last changed this file.
Jason's general answers are in his shared review baseline (`~/.claude/references/review-baseline.md`), which goes out with every review. They apply here and are not repeated.

**This repo is public, and so is this page.** Describe kinds of problems here. Send Jason a live weakness privately, never in this file, an issue or a pull request.

**What it is:** four static pages for a private QuickBooks sign-in: a home page, a privacy policy, a license and `callback.html`. Intuit requires the last three (`.github/workflows/pages-check.yml:2`). GitHub Pages serves them from `main` (GitHub setting, checked 2026-12-24), so a merge to `main` publishes. The audit tool itself is not here.

**Worst case:** a changed `callback.html` sends a QuickBooks sign-in code to someone else.

## Not a worry

- **Strangers can read every page and all the code.** The pages exist to be public. They hold no accounting data, key or token.
- **His name and contact email are on the pages.** They are the published contact (`index.html:25`, `privacy.html:56`, `eula.html:51`).
- **The last hop is plain `http`.** `callback.html:15` goes to `localhost`, the same computer, so the code does not cross a network on that hop.
- **A stranger opens `callback.html`.** It sends their browser to their own computer, not to his.
- **A stranger's pull request runs the page check.** It runs on GitHub's machine (`.github/workflows/pages-check.yml:11`), and the only credential is the automatic token GitHub gives each run, which here can only read this public repo (`:8`). No other secret is set (GitHub setting, checked 2026-12-24). This covers the check as it stands, not a change to it.

## What we guard

| Guard against | What enforces it | Known gap |
|---|---|---|
| The sign-in code going anywhere but his computer | The destination is fixed in the page (`callback.html:15`) and nothing in the web address can change it. The page loads no outside script, style or image, and tells the browser not to pass its address on (`:6`) | The page check looks only for missing pages, titles and broken links (`.github/workflows/pages-check.yml:17-26`). It would pass a changed destination, so a reviewer has to catch one |
| The code being kept | The page's only script is the redirect, and it saves nothing (`callback.html:12-16`) | This covers the page, not the web host that serves it |
| An answer to a sign-in he did not start | Nothing here: a static page cannot know. The program that receives the code must check | That program is not in this repo, so a review here cannot confirm it |
| Private records or keys made public | GitHub secret scanning and push protection are on (GitHub setting, checked 2026-12-24) | They look for known key formats, not accounting records or company numbers. A commit here is public at once, and deleting it later does not take it back |
| A public promise in his name that is not true | Nothing automatic. The pages say access is read-only (`index.html:18`, `privacy.html:28`, `eula.html:29`), nothing is shared (`privacy.html:38`) and tokens stay in his secrets manager (`privacy.html:44`) | The tool those promises describe is not here, so a review here cannot confirm them |

## What a reviewer must not report

- Something under "Not a worry", exactly as described there. If a change makes its stated reason untrue, report it.
- That a gap in the table exists. A change that falls into one, such as a new destination the page check would pass, is always a finding.

**Always report**, with the input that triggers it:

- Any change to where `callback.html` sends the browser, or a destination taken from the web address.
- Anything that lets another party see the code: an outside script, style, font, image or analytics on `callback.html`, the code shown, logged or saved, or the no-referrer line removed.
- A key, token, client secret, company number or accounting record in any file, commit message or workflow log.
- A change to what the privacy policy, license or home page promises that Jason did not ask for.
- A workflow given another secret, write access, or a trigger that runs a stranger's code with either; or a new step that prints, saves or sends any token, the automatic one included.

## Open questions

For Jason. Until he answers, nothing here is accepted.

- Should `callback.html` stay published between sign-ins, or come down until the next one?

## Update this file when

A page is added, the callback destination changes, the site moves, or the workflow gets a new trigger, permission or secret.
