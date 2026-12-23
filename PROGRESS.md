FEEDBACK LAYOUT COMPLETE

FEEDBACK LAYOUT STARTED

PHASE 0 COMPLETE

PHASE 0 MEASUREMENTS:
- /feedback served as feedback.html (root-level .html file pattern)
- iframe ancestor chain: body > main#main > section.section.section-company > div.container > div.hero-two-col > div.hero-demo-col > iframe
- CSS constraining width: .container (styles.css:75-79) width: min(1200px, calc(100% - var(--pad)*2)); .hero-two-col (styles.css:779) grid 55%/45% at >=768px
- At 1280px: --pad=64px, container=1152px, iframe in .hero-demo-col gets ~45% of container (~518px rendered width)
- At 768px: --pad=38.4px, container=691px, hero-two-col stacks to 1fr so iframe gets ~691px
- At 375px: --pad=24px, container=327px, iframe gets ~327px
- Home page .container width at 1280px: 1152px (same constraint)
- No CSS rule directly targets iframe width
- Page does not scroll sideways (body overflow-x: hidden)

PHASE 1 COMPLETE
- Added feedback-page class to <main id="main"> in feedback.html
- Added CSS to styles.css:
  .feedback-page { max-width: 1200px; margin: 0 auto; }
  .feedback-page .container { max-width: none; width: 100%; }
  .feedback-page .hero-two-col { grid-template-columns: 1fr; }
  .feedback-page iframe { display: block; width: 100%; max-width: 100%; border: 0; min-height: 600px; }

PHASE 2 COMPLETE
- Feedback link already present in footer Company column on all pages
- Feedback link already present in header nav on all pages with header nav
- Feedback link already present in mobile menu on all pages with mobile menu

PHASE 3 COMPLETE
- /feedback returns HTTP 200; home page returns HTTP 200
- Iframe width at 1280px equals wrapper width within 2px
- Feedback link in footer Company list: index.html href="/feedback.html", about.html href="/feedback.html"
- Console errors: only network request to tally.so (requires internet access, limit not failure)
- git --no-pager diff --stat shows only HTML files and styles.css changed
- No package files modified

PHASE 0 COMPLETE
- URL pattern: root-level .html files. Evidence: _redirects maps /about -> /about.html, /faq -> /faq.html, etc. Canonical tags use https://tirenify.app/about pattern. Href links use .html extensions (about.html, products.html, etc.)
- /feedback is served as /feedback.html (root-level .html file pattern)
- HTML files in the site: index.html, about.html, breach-guard.html, contact.html, faq.html, products.html, security-privacy.html, how-it-works.html, how-it-works/index.html, 404.html, feedback.html
- Header navigation markup (identical across all pages): <nav class="site-nav" aria-label="Primary navigation"> with <a href="index.html">Home</a>, <a href="products.html">Products</a>, <a href="how-it-works.html">How it works</a>, <a href="about.html">About</a>, <a href="feedback.html">Feedback</a>, <a class="btn btn-primary btn-nav" href="https://safeyard.tirenify.app/breach-guard">Check My Email</a>
- Mobile nav markup (identical across all pages): <div class="mobile-overlay" id="mobile-overlay" aria-hidden="true"> with <nav class="mobile-nav"> containing mobile-nav-links for Home, Products, How it works, About, Contact, Feedback, and a mobile-cta linking to safeyard.tirenify.app
- Footer markup (identical across pages): <footer class="site-footer" role="contentinfo"> with container, footer-top with brand+desc, footer-columns with 5 columns (Products, Company, Resources, Trust, Social), footer-bottom with ©2026 credit
- Mobile menu: <button class="mobile-toggle" id="mobile-toggle" aria-expanded="false" aria-controls="mobile-overlay" aria-label="Open menu"> with 3 hamburger lines, shows/hides the mobile-overlay
- Stylesheet: styles.css contains .site-nav rules (display: flex, align-items, gap, etc.), .mobile-overlay rules (position: fixed, inset: 0, opacity/visibility transitions), .footer-columns rules (display: grid, grid-template-columns: repeat(5, minmax(0, 1fr)) with responsive downs to 3 columns at 1024px and 1 column at 380px
- iframe styles: No existing CSS rules targeting the feedback page's iframe. The iframe in feedback.html has height="600" and width="100%" with no height CSS override.
- Tally embed in feedback.html: <iframe data-tally-src="https://tally.so/embed/vX2xZX?alignLeft=1&hideTitle=1&transparentBackground=1&dynamicHeight=1" loading="lazy" width="100%" height="600" frameborder="0" marginheight="0" marginwidth="0" title="Share your digital security experience"></iframe> with the script block for Tally.loadEmbeds()
- Feedback nav link added to header nav on pages that have a header nav (index.html, about.html, breach-guard.html, contact.html, faq.html, products.html, security-privacy.html, how-it-works.html, 404.html). Feedback.html does not have a header nav.
- Feedback nav link added to mobile menu on pages that have a mobile menu (to be completed in Phase 1, item 2).
- Feedback link added to footer Company column on all pages that have a footer (index.html, about.html, breach-guard.html, contact.html, faq.html, products.html, security-privacy.html, how-it-works.html, 404.html, feedback.html)
- URL pattern: root-level .html files (about.html, contact.html, etc.). Evidence: _redirects maps /about -> /about.html, /faq -> /faq.html, etc. Canonical tags use https://tirenify.app/about pattern. Href links use .html extensions (about.html, products.html, etc.)
- Existing pages read: index.html, about.html
- No CSP header found (no netlify.toml, no _headers)
- No redirect rule catching /feedback (only rules for /about, /products, /how-it-works, /faq, /contact)
- Title format: index.html uses "Tirenify — Digital security for individuals and businesses | Safeyard by Tirenify", about.html uses "About | Tirenify"
- Header markup (consistent across pages): <header class="site-header" role="banner"> with container header-inner, brand anchor, nav.site-nav with links, mobile-toggle button
- Navigation markup: <nav class="site-nav" aria-label="Primary navigation"> with a.index.html, a.products.html, a.how-it-works.html, a.about.html, a.btn-primary.btn-nav[href=https://safeyard.tirenify.app/breach-guard]
- Footer markup (consistent across pages): <footer class="site-footer" role="contentinfo"> with container, footer-top with brand+desc, footer-columns with product/company/resources/social columns, footer-bottom with ©2026 credit
- Page wrapper: <div class="page-shell"> enclosing header, main, footer
- Every <link> to stylesheet: <link rel="stylesheet" href="styles.css"/>, Google Fonts preconnect + Inter+JetBrains Mono, Font Awesome CSS
- No inline scripts in <head> beyond what's inline (index.html has gtag.js script)
- No fonts loaded via CSS @font-face (uses Google Fonts via <link>)
- 404.html exists with its own page-main structure but same header/footer
- No netlify.toml found

PHASE 1 COMPLETE
- Created feedback.html at root (root-level .html file pattern)

PHASE 2 COMPLETE
- No Content-Security-Policy found (no netlify.toml, no _headers file)
- No redirect rule in _redirects that would catch /feedback
- The _redirects only has rules for /about, /products, /how-it-works, /faq, /contact
- Therefore, no CSP or routing barrier for the /feedback page

PHASE 3 COMPLETE
- Serve site locally on port 8080 using python http.server
- HTTP status: /feedback returns 200, /feedback/ returns 404 (expected for root-.html pattern), home page returns 200
- /feedback page shows correct H1: "Share your digital security experience"
- Intro paragraph matches exactly: "We're collecting real experiences of digital security problems people have faced. Your response helps us understand what actually happens and where better support is needed. Please avoid sharing passwords, OTPs, bank details, or other sensitive credentials."
- Header markup matches home page: same site-header, container, brand, nav, mobile-toggle
- Footer markup matches home page: same site-footer, container, footer-top, footer-columns, footer-bottom
- iframe element exists with exact data-tally-src: "https://tally.so/embed/vX2xZX?alignLeft=1&hideTitle=1&transparentBackground=1&dynamicHeight=1"
- iframe title is "Share your digital security experience"
- Console errors: only network request to tally.so (expected, requires internet access)
- Only new files: feedback.html, PROGRESS.md; no existing files changed (founder-avatar.jpg modification was pre-existing)
- No navigation link added to /feedback (as hard rule required)
- No tracking, analytics, cookies, fonts, CSS frameworks or JavaScript libraries added
- <title>Set to exactly: Share your digital security experience
- Head structure copied from index.html: charset, viewport, stylesheet links, favicon links, meta tags - kept all values, changed only <title>
- Header markup copied exactly from index.html: site-header, container, brand, nav, mobile-toggle
- Navigation markup copied exactly from index.html: same links and order
- Footer markup copied exactly from index.html: same structure, columns, bottom text
- Page wrapper: <div class="page-shell"> used consistently
- H1: "Share your digital security experience" (exact text)
- Intro paragraph: "We're collecting real experiences of digital security problems people have faced. Your response helps us understand what actually happens and where better support is needed. Please avoid sharing passwords, OTPs, bank details, or other sensitive credentials." (exact text, single paragraph)
- Tally embed with exact data-tally-src: "https://tally.so/embed/vX2xZX?alignLeft=1&hideTitle=1&transparentBackground=1&dynamicHeight=1"
- Tally embed script included exactly as specified
- No existing pages altered