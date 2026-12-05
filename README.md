# Peter Thiel Archive

A structured **index** of Peter Thiel's public writing, talks and interviews, laid out like [warren-buffett-archive](https://github.com/dmarlin-umich/warren-buffett-archive): numbered collection directories of Markdown files with YAML frontmatter, plus `CATALOG.md` and `CATALOG.json`.

## Read this first: what this repository is and is not

- **Every one of the 49 entries is an index entry** (title, date, source URL, short summary, and a short quote on only two of them). **There are 0 full-text documents.** Nothing here reproduces a document's full text.
- That is deliberate. Everything we found was either copyrighted (books, essays, Cato/Hoover/New Yorker pieces, YouTube videos, Blake Masters' CS183 notes) or had no licence we could confirm. Where a source offers its own transcript (the two *Conversations with Tyler* episodes), the entry links to it.
- Total word count of reproduced text: 0.

## Statistics

| Directory | Description | Span | Entries |
| --- | --- | --- | ---: |
| [`01-stanford-cs183-notes/`](01-stanford-cs183-notes/) | Blake Masters' public notes for Thiel's 2012 Stanford CS183 "Startup": all 19 classes, plus a Dec 2012 legal-technology guest lecture | 2012 | 20 |
| [`02-interviews-and-podcasts/`](02-interviews-and-podcasts/) | Interviews and podcasts | 1996–2025 | 10 |
| [`03-speeches-talks-and-debates/`](03-speeches-talks-and-debates/) | Speeches, lectures, debates (incl. 2016 RNC) | 2010–2024 | 10 |
| [`04-essays-and-op-eds/`](04-essays-and-op-eds/) | Three essays plus the Founders Fund manifesto | 2007–2017 | 4 |
| [`05-founders-fund-and-paypal-documents/`](05-founders-fund-and-paypal-documents/) | PayPal Form S-1 | 2001 | 1 |
| [`06-books/`](06-books/) | *Zero to One*, *The Diversity Myth*, and a third-party list of books attributed to his recommendations | 1995–2020 | 3 |
| [`07-stories-and-profiles/`](07-stories-and-profiles/) | New Yorker profile | 2011 | 1 |
| **Total** | | | **49** |

## Metadata schema

```yaml
---
title: "Document Title"
author: "Peter Thiel"          # lecturer/co-author/compiler where Thiel is not the sole author
date: "YYYY-MM-DD"             # see caveats below
year: YYYY
category: "class-notes-index | interview | podcast | speech | lecture | debate | essay | manifesto | sec-filing | book | recommended-books | profile"
source: "Publisher or channel"
source_url: "https://..."
word_count: 0                  # always 0: no full text is reproduced
access: "index-only"
---
```

## Verification method

- **33 non-YouTube source URLs** were each fetched with `curl` and returned **HTTP 200** (the SEC URL needed a descriptive User-Agent).
- **16 YouTube URLs could not be fetched directly** from the build environment (youtube.com was unreachable). Each video ID was instead confirmed to exist, with its title and channel, via the oEmbed proxy noembed.com. They are not curl-verified HTTP 200 as such. One further candidate (a 2013 SXSW talk) failed that check and was omitted.
- Page content was spot-checked where titles could mislead; one guessed C-SPAN URL returned 200 but was an unrelated page, and was dropped.
- Quotes (two entries) were copied from fetched pages. Summaries are written from page headings, titles and descriptions only.

## Coverage gaps and caveats (honest list)

- **No full texts.** See above.
- **Founders Fund manifesto** is unsigned on its page and its original date is not shown; the date (2017-01) comes from the URL path. Secondary sources credit partner Bruce Gibney. It is not a Thiel-authored essay.
- **Founders Fund and PayPal-era "letters and memos":** no verifiable public letters or internal memos were found. The only entry is the PayPal S-1 filing, which is a corporate document, not a Thiel letter.
- **Op-eds are thin.** Thiel's newspaper op-eds and excerpts (e.g. in *The New York Times*, *The Wall Street Journal*, *National Review*, *Financial Times*) were not included because those sites returned 401/403 to automated fetches and could not be verified. *The Diversity Myth*-era newspaper pieces and Stanford Review writing are not indexed.
- **Interviews are skewed to video/podcast** and to 2010–2025. Print interviews are not covered, nor are many other podcasts and talks.
- **Profiles:** one only (George Packer, *The New Yorker*, 2011).
- **Recommended books** come from a single third-party aggregator and were not traced to Thiel's own statements.
- **Dates:** CS183 dates are when the notes were posted (not class dates). Most YouTube dates are publication dates from a third-party index (`haeretici/peter-thiel-interviews-transcripts`) and were not independently verified; the 1996 and 2010 items in particular. The Y Combinator lecture is from the 2014 course but carries its YouTube upload date.
- **CS183 licensing:** the Tumblr notes carry no licence statement we could find; the notes themselves say they are Masters' essay version of the class ("errors and omissions are my own"), so only an index is provided. Class 3 notes were assembled from classmates' notes because Masters missed it.

## Usage

- Browse [`CATALOG.md`](CATALOG.md) or load [`CATALOG.json`](CATALOG.json):

```python
import json
docs = json.load(open("CATALOG.json"))["documents"]
print([d["title"] for d in docs if d["category"] == "podcast"])
```

This is an unofficial research index and is not affiliated with Peter Thiel or any listed publisher.
