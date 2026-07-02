# Website To-Do (from audit)

_Last updated: June 27, 2026_

## Already done
- [x] Main site live on josephadebanjo.com with SSL
- [x] SAP removed from the entire main site
- [x] Materials-first positioning + credentialed name in hero
- [x] Optimized images, og/twitter meta, theme-color, app icon
- [x] Old projectpecision.com 301-redirects to the new blog
- [x] Blog migrated to blog.josephadebanjo.com with SSL
- [x] Blog homepage: intro added, resume removed, broken "Welcome" section removed, dark hero so menu is readable
- [x] "Portfolio" link added to blog menu (→ josephadebanjo.com)
- [x] Contact form (main site) connected to Formspree and delivering
- [x] Corrected sitemap.xml prepared

## High priority — blog (do in WordPress)
- [ ] About page: confirm SAP bullet list ("Enterprise finance systems", "Cloud & data architecture / AWS") is deleted
- [ ] About page: delete the "Who I Work With" section (SAP / ERP / finance)
- [ ] Purge the blog cache so visitors get the updated pages
- [ ] Fix name typo "Joseph Adedebanjo" → "Joseph Adebanjo" (post byline / author box)
- [ ] Standardize credentials everywhere to: Joseph Adebanjo, Ph.D., PMP, PMI-ACP (replace "PhD Candidate")
- [ ] Remove/replace links to projectprecision.com inside blog posts (that domain isn't yours; it 502s)
- [ ] Fix duplicate header / search blocks (theme header + Elementor header both active)
- [ ] Fix blog pagination ("No posts found"; pages 2-3 loop back) — Reading settings, permalinks resave, Elementor loop, then purge cache
- [ ] Fix or remove the blog contact form (shows errors before submit)
- [ ] Remove public phone number from blog contact page (email + LinkedIn is enough)

## Medium priority — blog content
- [ ] Re-categorize posts (e.g., Materials Characterization, Photophysics, Pharma R&D, Compliance & GxP, Project Management, Career Notes)
- [ ] Replace mismatched images/alt text (the "red potion" image on the GMP post; SAP-labeled image on the green chemistry post)
- [ ] Add a short "Sources / Further Reading" section to technical and pharma posts
- [ ] Decide whether to unpublish the SAP S/4HANA blog post (brand consistency)

## Main site — small code tweaks (Claude edits, you re-upload once)
- [x] Add Person / ProfilePage structured data to the About page (done — July 1, 2026)
- [ ] Optional: tighten contact-page roles to a clear order (Primary: Senior Scientist – Materials Characterization/R&D; Secondary: Scientific Project Manager; Tertiary: Patent/IP)

## SEO finish
- [ ] Upload to Hostinger: corrected sitemap.xml, new .htaccess, updated about/projects/resume/contact.html (one upload covers everything)
- [ ] Submit sitemaps in Google Search Console: josephadebanjo.com/sitemap.xml and blog.josephadebanjo.com/sitemap_index.xml
- [ ] Confirm blog canonicals are blog.josephadebanjo.com (not projectprecision/pecision)

## Loose ends
- [ ] Send Claude the LLCT paper's volume, pages, and year to finish that citation
- [x] Tidy www vs non-www canonical on the main site (done — .htaccess 301s www→non-www and http→https; canonicals now point to real .html pages)
- [x] Remove the unused party photo from the repo img folder (done — also delete it from Hostinger public_html/img/)

## Notes
- The "duplicated" scrolling ticker on the homepage is intentional (it loops); not a bug.
- projectprecision.com (502) is someone else's domain. You own projectpecision.com (the typo), which correctly redirects. Just stop linking to projectprecision.com.
