 # QA Audit — Run 1

Findings are limited to the requested HTML pages, `app.js`, and `style.css`. Local references were checked against files in the repository. No image contents or third-party vendor internals were audited.

## Finding 1

1. **Severity and short explanation:** **Major** — The local stylesheet path is broken on all five pages; broken local paths degrade the site's presentation across the pages.
2. **Exact file and line:** [about.html:24](about.html#L24), [cafe.html:24](cafe.html#L24), [catering.html:24](catering.html#L24), [contact.html:24](contact.html#L24), [index.html:24](index.html#L24).
3. **User impact:** Visitors see these pages without the repository's styles because `css/style.css` does not exist.
4. **Proposed fix:**
   ```diff
   - <link rel="stylesheet" href="css/style.css">
   + <link rel="stylesheet" href="style.css">
   ```
   Apply the same path correction in each listed page.
5. **Uncertainty or assumption:** None; `style.css` exists at the repository root.

## Finding 2

1. **Severity and short explanation:** **Major** — CSS background image URLs point to a nonexistent local `img/` directory.
2. **Exact file and line:** [style.css:146–147](style.css#L146), [style.css:296–297](style.css#L296), [style.css:449](style.css#L449), [style.css:498](style.css#L498), [style.css:512](style.css#L512).
3. **User impact:** The affected background images do not load.
4. **Proposed fix:**
   ```diff
   - background-image: url("img/<asset>");
   + background-image: url("<asset>");
   ```
   Update each URL to the matching existing root-level asset.
5. **Uncertainty or assumption:** None; the referenced assets are present at the repository root.

## Finding 3

1. **Severity and short explanation:** **Major** — HTML image sources reference files under a nonexistent `img/` directory.
2. **Exact file and line:** [index.html:34](index.html#L34), [index.html:133–331](index.html#L133), [about.html:96–302](about.html#L96), [catering.html:87–735](catering.html#L87).
3. **User impact:** The affected logos and page images do not render.
4. **Proposed fix:**
   ```diff
   - <img src="img/<asset>" ...>
   + <img src="<asset>" ...>
   ```
   Use the matching existing root-level asset for each source.
5. **Uncertainty or assumption:** None; the repository has no `img/` directory.

## Finding 4

1. **Severity and short explanation:** **Major** — Local script paths point to a nonexistent `js/` directory.
2. **Exact file and line:** [about.html:375](about.html#L375), [cafe.html:430](cafe.html#L430), [catering.html:963](catering.html#L963), [contact.html:192](contact.html#L192), [index.html:388–398](index.html#L388).
3. **User impact:** The referenced `app.js` and Waypoints scripts do not load, so their page behavior is unavailable.
4. **Proposed fix:**
   ```diff
   - <script src="js/app.js"></script>
   + <script src="app.js"></script>
   ```
   Correct the Waypoints script similarly to `jquery.waypoints.min.js` and apply the `app.js` correction on each listed page.
5. **Uncertainty or assumption:** None; both script files exist at the repository root.

## Finding 5

1. **Severity and short explanation:** **Minor** — `app.js` is included twice on the index page, creating redundant script execution.
2. **Exact file and line:** [index.html:389](index.html#L389) and [index.html:398](index.html#L398).
3. **User impact:** The same script executes twice after its path is corrected, doing unnecessary work.
4. **Proposed fix:**
   ```diff
   - <script src="js/app.js"></script>
   ```
   Remove either duplicate include.
5. **Uncertainty or assumption:** None; both script tags are present in the page.

## Finding 6

1. **Severity and short explanation:** **Critical** — The desktop Contact navigation link has an empty destination, breaking navigation to the contact page.
2. **Exact file and line:** [index.html:44](index.html#L44), [cafe.html:46](cafe.html#L46), [catering.html:46](catering.html#L46), [contact.html:46](contact.html#L46).
3. **User impact:** Visitors using these links remain on or reload the current page instead of reaching Contact.
4. **Proposed fix:**
   ```diff
   - <a href="">Contact</a>
   + <a href="contact.html">Contact</a>
   ```
   Apply to each listed desktop navigation link.
5. **Uncertainty or assumption:** None.

## Finding 7

1. **Severity and short explanation:** **Major** — Visible social and email links have empty or invalid destinations.
2. **Exact file and line:** [index.html:360–370](index.html#L360), [about.html:339–349](about.html#L339), [cafe.html:394–404](cafe.html#L394), [catering.html:927–937](catering.html#L927), [contact.html:156–166](contact.html#L156).
3. **User impact:** Visitors who use these controls may be sent to the current page or to an unintended relative path instead of the intended destination.
4. **Proposed fix:**
   ```diff
   - <a href="">...</a>
   + <a href="<verified-destination>">...</a>
   ```
   Supply verified destinations for the controls, or remove controls without a destination.
5. **Uncertainty or assumption:** The intended Instagram and email destinations are not specified; `pinterest.com` is a relative URL as written.

## Finding 8

1. **Severity and short explanation:** **Critical** — The contact form has no configured submission destination or processing handler in the scoped files.
2. **Exact file and line:** [contact.html:80–129](contact.html#L80).
3. **User impact:** Visitors cannot reliably submit a message for delivery through the site.
4. **Proposed fix:**
   ```diff
   - <form action="" method="post">
   + <form action="<verified-form-endpoint>" method="post">
   ```
   Configure a verified endpoint that processes the existing fields.
5. **Uncertainty or assumption:** No form-processing implementation is present in the scoped files; an external service or backend outside the scope was not verified.

## Finding 9

1. **Severity and short explanation:** **Major** — Primary page content lacks a `<main>` landmark, reducing semantic navigation accessibility.
2. **Exact file and line:** [index.html:59–293](index.html#L59), [about.html:62–309](about.html#L62), [cafe.html:62–368](cafe.html#L62), [catering.html:62–903](catering.html#L62).
3. **User impact:** Screen-reader users do not have a main landmark to jump to the primary content on these pages.
4. **Proposed fix:**
   ```diff
   + <main>
     <!-- existing primary page content -->
   + </main>
   ```
   Keep the header and footer outside the landmark.
5. **Uncertainty or assumption:** None; these pages do not contain a `<main>` element.

## Finding 10

1. **Severity and short explanation:** **Major** — Key pages lack an H1, weakening the heading hierarchy and page identification.
2. **Exact file and line:** [about.html:62–309](about.html#L62), [cafe.html:62–368](cafe.html#L62), [catering.html:62–903](catering.html#L62), [contact.html:65–129](contact.html#L65).
3. **User impact:** Visitors using heading-based navigation, including screen-reader users, lack a clear primary page heading.
4. **Proposed fix:**
   ```diff
   + <h1><!-- existing page title --></h1>
   ```
   Add one descriptive H1 to each listed page.
5. **Uncertainty or assumption:** None; the listed pages have no H1.

## Finding 11

1. **Severity and short explanation:** **Minor** — Founder portraits have empty alternative text, omitting a useful image description.
2. **Exact file and line:** [about.html:96–98](about.html#L96).
3. **User impact:** Screen-reader users do not receive identifying information for the founder portraits.
4. **Proposed fix:**
   ```diff
   - alt=""
   + alt="Rebecca Adams, founder"
   ```
5. **Uncertainty or assumption:** The surrounding page content identifies the founder.
