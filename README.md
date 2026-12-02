# Regex Extractor Bench

**Open it: https://krtools.github.io/regex-extractor-bench/**

A single-page tool for building regex extractors against real data. Paste or drop CSV, NDJSON or plain lines, write one or more regexes, and see what they match, what they extract, and what is still unmatched. Then export the regexes as JavaScript.

Everything runs in the browser. Data never leaves the tab.

## Features

- **Load data** by pasting anywhere (Ctrl+V), dropping a file, or the "Load data…" dialog. CSV, NDJSON and plain lines are detected; match against the whole line or one CSV column / JSON field.
- **Extractor list**: each extractor has a name, pattern, flags, and an output of whole match, group N, named group, or a `$1 $2` template.
- **Post-processing**: find/replace steps, strip punctuation, lowercase / uppercase.
- **Highlighted lines**, paginated and filterable: all, unmatched, matched, by extractor, overlap, or a text / `/regex/` filter.
- **Value counts** per extractor, or all extractors in one list. Click a value to see the lines that produced it.
- **Unmatched shapes**: unmatched lines grouped by shape, to find the next pattern to write.
- **Export** as regex literals, one function per extractor, a single `extract(line)` / `classify(line)`, or JSON to save and reload the list.
- A pattern that runs longer than 5 seconds is stopped rather than freezing the tab.

## Run locally

Open `index.html` in a browser. There is no build step and no dependencies (fonts load from Google Fonts and fall back to system fonts offline).

## Publish on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository: Settings → Pages → Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The page is served at `https://<user>.github.io/<repo>/`.
