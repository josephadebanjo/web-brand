# How to Update josephadebanjo.com

_Last updated: July 1, 2026_

## How your site works

Your site is plain HTML hosted on **Hostinger**. The live site is whatever files sit in `public_html/` on Hostinger. This folder on your computer is the master copy; GitHub (`josephadebanjo/web-brand`) is your backup. The blog is separate (WordPress at blog.josephadebanjo.com) and is not covered here.

**Golden rule: edit here first, then upload to Hostinger.** Never edit files directly on Hostinger, or your copies will drift apart.

## Uploading changes (the only workflow you need)

1. Edit the file(s) in this folder (or ask Claude to).
2. Log in to **hpanel.hostinger.com** → Websites → josephadebanjo.com → **File Manager** → open `public_html/`.
3. Upload the changed file(s), overwriting the old ones. Keep the same folder layout (`img/` files go inside `img/`, etc.).
4. Check the live page. If you see the old version, hard-refresh: **Ctrl+Shift+R** (Windows) or **Cmd+Shift+R** (Mac).
5. Back up to GitHub when done (GitHub Desktop: commit, then Push. Terminal: `git add -A && git commit -m "describe change" && git push`).

## Upload these now (from the July 1, 2026 fixes)

- `.htaccess` (new — fixes the https/www problem, see below)
- `about.html`, `projects.html`, `resume.html`, `contact.html` (fixed canonical URLs; About now has structured data)
- `sitemap.xml` (corrected URLs)
- Delete `img/87d58fc8-3ab5-4e73-b3a6-b1c59fd7d680.jpeg` from Hostinger's `img/` folder (unused photo)

Note: `.htaccess` starts with a dot, so it's hidden. In Hostinger File Manager enable "Show hidden files" to confirm it uploaded.

## The https / www problem, explained

Sometimes `https://` or `www.` failed for you. Two causes:

1. **Your SSL certificate was only reissued on June 27, 2026.** Before that it was missing or didn't cover `www.`, so browsers showed errors. It's valid now but expires **September 25, 2026**. In Hostinger go to Websites → Security → SSL and make sure the certificate is **active with auto-renewal on**. This is the single most important setting.
2. **The server never redirected visitors to the right address.** `http://` stayed insecure and `www.` served a duplicate site. The new `.htaccess` fixes this: every variation (http, www) now redirects permanently to `https://josephadebanjo.com`. Once it's uploaded, test all four in a private/incognito window: `http://josephadebanjo.com`, `https://josephadebanjo.com`, `http://www.josephadebanjo.com`, `https://www.josephadebanjo.com`. All four should land on `https://josephadebanjo.com`.

If https ever breaks again, check the SSL page in Hostinger first; it's almost always the certificate.

## Common edits

**Change text on a page.** Open the `.html` file, search for the sentence, change it, save, upload that file.

**Add a project.** In `projects.html`, copy an existing project block (from its opening `<article` or `<div class="project-card"` tag to its closing tag), paste it below, and edit the text.

**Update your resume.** Replace `Joseph_Adebanjo_Resume.pdf` with the new PDF using the exact same filename, then upload it. No code changes needed. Also update the text version in `resume.html` if the content changed.

**Swap your headshot.** Replace the headshot files in `img/` keeping the same filenames (`headshot.jpg`, `headshot-400.jpg`, `headshot-400.webp`, `headshot-800.webp`), upload the `img/` files.

**Add a new page.** Copy an existing page (e.g. `about.html`), rename it, edit the content, add a link to it in the nav and footer of the other pages, and add it to `sitemap.xml`.

**Blog links.** The homepage "Latest articles" list is hand-coded in `index.html`. When you publish a new post, add it there (copy an existing article link block) and remove the oldest.

## File map

| File | What it is |
|---|---|
| `index.html` | Homepage |
| `about.html` | About page |
| `projects.html` | Projects page |
| `resume.html` | Resume page (links the PDF) |
| `contact.html` | Contact page (Formspree form) |
| `404.html` | "Page not found" page |
| `.htaccess` | Server rules: https/www redirects, caching, 404 |
| `css/style.css` | All styling (colors, fonts, layout) |
| `js/main.js` | Menu, scroll effects |
| `img/` | Images |
| `sitemap.xml`, `robots.txt` | For Google |
| `Website_TODO.md` | Outstanding tasks (mostly blog) |

## After any significant change

1. Click through all pages on the live site.
2. Test on your phone.
3. Send the contact form to yourself once in a while to confirm Formspree still delivers.
