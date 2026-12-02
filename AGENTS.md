# Research publications

- Keep one post per paper in `_posts/`. Use `layout: research_post` and the existing `research` (Selected Works) or `other_works` (Other Works) category.
- Set the front matter `date` in `YYYY-MM-DD` format. Both Research lists sort by the full date, newest first. Show the month and year only in the lists, for example July 2026. Omit the date label on paper detail pages.
- Before formal publication, use the first submission date from the arXiv v1 submission history, including for an accepted paper awaiting publication.
- For a formally published paper, use the journal's first publication date for the version of record. Check the publisher page or bibliographic metadata supplied by the publisher. Use the issue date when it is the only verified date for the version of record.
- On formal publication, update the existing post's `date`, `status`, and `online_web`, and retain its arXiv link. Preserve the existing public URL by setting it explicitly as `permalink` before changing a date that appears in the URL.
- Copy the abstract verbatim from the linked source. Keep the wording, punctuation, and math, and check the rendered paper page.
- Run `bundle exec jekyll build --trace` and check the rendered date, placement, and links under `research/`.
