# Fix: Blog Pagination + "No posts found"

_For blog.josephadebanjo.com (WordPress + Elementor). Last checked: June 27, 2026._

## What's broken (confirmed live)

1. **Pagination loops.** Pages `/blog/2/` and `/blog/3/` serve the exact same 5 posts as page 1, and `/blog/2/` redirects back to `/blog/`. No second page of posts is ever shown.
2. **"No posts found" prints on every page**, including page 1, at the bottom of the post list. This is a second, empty Elementor loop/query firing under the real one.

Root cause: the page is built with an **Elementor Posts / Loop Grid widget on a static "Blog" page**, not WordPress's native blog index. Elementor pagination on a static page only works if the widget's query is set to read the page number from the URL. Right now it isn't, so every page re-runs the same query, and a stray empty widget prints "No posts found."

---

## Do these in order

### Step 1 — Confirm the front/posts page setup
Settings → Reading.
- If "Your homepage displays" is set to **A static page**, note which page is set as **Posts page**. If a page is assigned as Posts page AND you also have an Elementor "Blog" page, you have two competing blog listings. Pick one (the Elementor one) and leave Posts page **unset** (— Select —), or vice versa. Don't run both.
- Set **"Blog pages show at most"** to the number you want per page (e.g. 6). Save.

### Step 2 — Resave permalinks (clears rewrite cache)
Settings → Permalinks → don't change anything → click **Save Changes**. This flushes WordPress rewrite rules, which is the usual cause of `/blog/2/` redirecting to `/blog/`.

### Step 3 — Fix the Elementor loop query
Edit the Blog page with Elementor. Click the **Posts / Loop Grid** widget that lists the articles.
- In the widget's **Query** tab, make sure the source is **Posts** and there is **no manual "Include/Exclude" or fixed Post Count** that caps it at 5.
- Open the **Pagination** section of that same widget. Set **Pagination → Numbers** (or Numbers + Prev/Next). This is what makes the widget honor the `?page`/`/2/` URL. If pagination is set to **None**, the URL number is ignored and you get the loop.
- Save.

### Step 4 — Delete the stray "No posts found" widget
Still in Elementor, look for a **second** Posts/Loop widget (often empty, sometimes leftover from the theme demo) sitting below the main one. That empty query is what prints "No posts found." Select it and delete it. If there's only one widget, then "No posts found" is its own fallback text showing because of a query/pagination misconfig — fixing Step 3 removes it.
- Update.

### Step 5 — Purge all caches
Two layers to clear:
- **Elementor:** Elementor → Tools → **Regenerate CSS & Data**, then **Sync Library**.
- **Site/host cache:** Hostinger cache (hPanel → your site → Performance/Cache → **Purge**) and any caching plugin (WP Rocket / LiteSpeed → Purge All).

### Step 6 — Verify
Open in a private/incognito window:
- `https://blog.josephadebanjo.com/blog/` → page 1 posts, **no** "No posts found".
- `https://blog.josephadebanjo.com/blog/2/` → **different** posts, loads without redirecting to /blog.
- Pagination numbers at the bottom should jump correctly.

---

## If it still loops after all that

It's almost always one of these:
- **Pagination still set to "None"** on the widget (re-check Step 3 — most common).
- A **second Posts page is still assigned** in Settings → Reading, competing with the Elementor page (Step 1).
- Cache not actually cleared at the host level (Step 5) — test in incognito to rule out browser cache.
- The theme is using **AJAX/infinite-scroll pagination**; switch the widget pagination type to **Numbers** instead.

## Side note (separate, quick SEO fix)
The blog's meta description still shows leftover demo text: _"How to Travel Like a Local: 5 Best Tips..."_ Update it in your SEO plugin (Rank Math / Yoast → the Blog page's snippet) so search and social previews show your real content.
