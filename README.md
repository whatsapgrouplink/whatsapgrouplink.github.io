# WhatsApp Group Links — GitHub Pages repo (homepage = article)

Single-page site: the complete "whatsapp group link" article IS the
homepage (index.html), in the clean dark-green design. Main keyword:
**whatsapp group link**.

## Files

- `index.html` — the whole site in one file: header, full article
  (intro, latest links, by category / country / city / language,
  trending, interests, how to join, rules, verify, safety, create &
  share, submit, fix problems, FAQ, conclusion), 5 DEMO group cards,
  More Searches cloud (148 keywords), footer.
- `robots.txt`, `sitemap.xml`, `favicon.png`, `favicon.ico`

## The 5 demo group links (change these later)

Only 5 demo groups are on the page. Each card has a comment above it:
`<!-- DEMO GROUP 1 — ... -->`. To change one, edit TWO things in its
card:

1. The group name text: `<h3>...Friendship Club...</h3>`
2. The invite code in the link: `https://chat.whatsapp.com/XXXX`
   (only the part after `chat.whatsapp.com/` — keep the rest as-is)

Example: to replace Friendship Club with a new group, change the name
and replace `IiJwWRVxPIiF77jjdPRT8v` with the new group's code. The
green Join button uses the same link automatically.

Current demo groups: Friendship Club, Global Friends Hub, Friends
Forever, The Strangers, International Friends.

## Notes

- The old index.html (33 groups + wa.me tool + cloud) was discarded;
  the wa.me Link Generator tool was removed (naddem's choice).
- article.html was deleted — index.html IS the article now; keeping
  both would be duplicate content for Google.
- Keywords: 148 GSC queries (>=500 clicks) included naturally.
  Excluded on purpose: xxx, sexy, sex, xxiv, "girl number" queries.
- No AdSense, no tracking, no backend — pure static HTML/CSS.
- `sitemap.xml` and `robots.txt` use `https://username.github.io` as a
  placeholder — replace `username` with your real GitHub username.

## Deploy

1. Create a GitHub repo named `<your-username>.github.io`.
2. Upload all files from this folder to the repo root.
3. Settings > Pages: Source = Deploy from a branch, Branch = main,
   Folder = / (root). Open https://<your-username>.github.io/ to check.
