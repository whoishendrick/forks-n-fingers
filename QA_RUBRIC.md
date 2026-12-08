## QA Review & Code Audit Rubric

## Purpose
use this rubric to review the forks and fingers website for verifiable issues. the review is limited to this repository; do not assume that a function works because it is present in the markup.

## Severity Definition
- **Critical:** Break core user journey or crashes the webpage. (e.g uncaught JS errors, broken navigation links, non-functional forms or severe layout overflow on mobile)

- **major:** Degrades usabilty, responsiveness or accessibility without blocking the entire page. (e.g overlapping elements at tablet/mobile width, missing form  '<label>' association, broken local paths)

- **minor:** code hygiene  or polish issues that do not affect functionality(e.g unused css selectors, redundant wrapper '<div>' tags, missing 'alt' attributes on decorative images)

State why the selected severity fits. Do not assign severity based on stylistic preference

## Technical review standards and Audit scope
Evaluate all target HTML, CSS, JS files against these four criteria:

### 1. Assest and path integrity
- Confirm all relative paths for images, stylesheet and script math the actual folder structure 
- Treat external CDN and font url seperately from local paths

### 2. Navigation and user flow
- Check that desktop and mobile navigation leads to the intended pages
- Check that visible button and in-page links have valid destination

### 3. Responsive Layout
- Review relevant pages at viewpoint width of 375px, 768px, 1440px.
- Check for uncontained flex and grid items
- Report a layout issue only when it can be reproduced at a name width.

### 4. Semantic HTML, Javascript reliability and accessibility
- verify proper use of landmark tags(<header>, <nav>, <main>, <footer>), logical heading heriachy(<h1>-<h3>)
- Inspect javascript for duplicate loading, console errors and DOM assupmtion that fails on pages without the reference element
- flag DOM Queries(queryselector, getElementbyID) that lacks null/existence checks before attaching event listeners or modifying classes
- check for meaningful image alternative text, correctly associated form label and usable navigation control
- Report only issues supported by the code or a reproducible browser result

## Out of Scope(Do not flag)
- Third party library internals(e.g bootstrap grid, utility classes or external CDN scripts)
- Subjective design choices e.g color pallete, typograpy or marketing copy
- Files explicitly excluded in the prompt instruction


## Required finding format for every reported bug
A finding is only valid if it includes:
1. Severity and short explanation
2. Exact file and line(or page)
3. User impact - one clear sentence explaining how the bug affects a site visitor
4. A proposed fix - a minimal code diff that preserves existing styling and framwork conventions.
5. Any uncertainity or assumption.



If a rubric item cannot be checked, say what evidence or environment is missing.
Do not report an unverified suspicion as a confirmed defect.

