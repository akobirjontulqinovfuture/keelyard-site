# keelyard.site

Marketing landing page for [keelyard](https://github.com/akobirjontulqinovfuture/keelyard).

Live: https://akobirjontulqinovfuture.github.io/keelyard-site/

Facts on the page come from the keelyard README and docs. Star counts are fetched live from the GitHub API and omitted if the request fails.

Pages:

- `index.html` — landing page
- `faq.html` — questions and answers (with FAQPage JSON-LD)
- `compare.html` — keelyard vs doing nothing, built-in undo, and other tools
- `guides.html` — hub of how-to and comparison pages
- `how-to/` — make Claude Code run tests before done, roll back Codex without a commit, undo agent edits, reduce token usage (HowTo JSON-LD)
- `compare/` — vs Claude Code `/rewind`, vs Codex undo, vs rtk
- `llms.txt` / `llms-full.txt` — short and full maps for language-model readers
- `robots.txt` / `sitemap.xml` — crawlers welcome, including common AI bots

To drop in Montajyor’s promo: put the file at `assets/video/hero.mp4` and set `data-video="assets/video/hero.mp4"` on the `.reel` element in `index.html`.
