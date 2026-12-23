# yaroslavvorobyov.com — notes for Claude

## Keep the "Recent updates" feed current
The hero section of `index.html` has a short feed (`<ul class="hero-recent">`).
Whenever a change to the site adds or updates an achievement (a paper or abstract
submitted/accepted, a poster, a new role, a VIR Decoded session, etc.), update this
feed in the same commit:
- Newest first, format `Mon YYYY` + one short line.
- Keep at most 4 items; drop the oldest.
- Only list things the owner has told you happened; never guess dates.

## Keep the CV and site in sync
The site is the most up-to-date source. When content changes on the site, make the
matching edit in the owner's Word CV (full version with phone + web version without
phone). The owner exports the web version to PDF; that file replaces `cv.pdf`.
