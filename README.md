# Pennridge Wellness Center — review preview

A **static freeze** of the in-progress build, for client review only. Not the live site.

- Every page is `noindex, nofollow` and `robots.txt` disallows all.
- Forms **render but do not submit** — there is no backend on a static page. They go live at launch.
- Rebuild: `python3 tools/bd-generator/tools/static-preview.py http://localhost:8087 OUT <paths>`,
  then replace `PLACEHOLDER_DOMAIN`, drop `locations.kml`, and push over a fresh clone of this repo.
