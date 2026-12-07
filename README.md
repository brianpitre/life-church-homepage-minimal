# The Life Church — Homepage Concept 4: Gallery

A working concept for a new thelifechurch.com homepage. It is a design study, not the live site.

Everything concept 2 ("One church, many locations") says and does, in a clean, minimal setting that puts the
church's photographs first: three photographs for each location at the top of the page, one typeface, white by
day and dark at night, red only when something is live, and a photograph for every day of the week. The "Time"
button at the bottom left is a demo control for stepping through days and hours; it is not part of the design.

```
index.html   the page: one file, CSS and JS inlined
photos/      photographs from the church's Instagram accounts (sources.json lists the post each one came from)
media/       copies of photos and video on the church's websites (sources.json lists where each one lives)
robots.txt   the same file as the other share pages
```

The globe's coastlines load from jsDelivr (world-atlas), fonts from Google, and the message plays from YouTube.
Everything else is in this folder.

This folder is a copy. The source is `homepage-concept-minimal/` in the working project: edit the source, run
`python3 -I tools/build_pages.py pages minimal`, then commit and push.

Photography, video and copy belong to The Life Church.
