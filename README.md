# pr-assets

Images embedded in pull request descriptions and comments, mostly screenshots from agent-made PRs.

Upload with [`pr-img`](pr-img), which commits each file through the GitHub contents API and prints Markdown to paste:

```
$ pr-img screenshot.png
![screenshot](https://raw.githubusercontent.com/corneliusroemer-agent/pr-assets/main/2026/12/20261205-101500-1a2b3c4d-screenshot.png)
$ pr-img --html 600 screenshot.png   # <img> tag with a fixed width
```

Files land under `YYYY/MM/` with a timestamp and content hash in the name, so uploads never collide. This repo is public: nothing private, embargoed or personal goes in here.
