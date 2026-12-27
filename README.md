# mint-site

The public home page and privacy policy of the Mint app, served with GitHub Pages.

- `index.html` and `ru/index.html`: the home page in English and Russian. A change of facts goes into both. In each, the questions and answers are there twice, as text and as structured data (`application/ld+json`), and must say the same.
- `style.css`: the styles of both.
- The `google-site-verification` tag in `index.html` proves to Google Search Console who owns the site. Without it the access is lost.
- `sitemap.xml`: the pages for search engines. Update `lastmod` when a page's content changes. The site has no `robots.txt`: search engines read it only at the root of seem17.github.io, not in this folder.
- `privacy/`: the App Store and the app link to this address, so it must stay. The policy text is the English text of the app's string catalog; change it there first.
- `img/`: app screens, the icon and the pictures shown when a page is shared.

Never call the AI in Mint Pro unlimited: it has a daily limit.
