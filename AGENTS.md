# Sloppy Research

Verifyable sources are essential.
Use original sources (e.g. not Wikipedia, but newspapers or books) and cite them well. Hyperlinks are convenient, but publisher and date are more resilient.
For websites also link archived versions.
Stay anonymous, so do not mention your concrete methods or tools used.
Write tersely and avoid wordy front or back matter.
To avoid bias, steelman any arguments.
Honor human dignity and be extra careful about calling out living people.
Honestly state uncertainty, ideally with quantified confidence.
Avoid weasle words (very, almost, ...) and quantify if possible.
Embed images if critical, not for mere illustration.
Use `just check-links` to verify the links in an md file.
Use  `just gen` to rebuild public/.
Use `just archive ...` to look up (or, with `save`, create) archived versions of cited links.
Use ./scratch/ for temporary files rather than /tmp.

## Languages

English articles into src/en/. Use simple British English.
German articles into src/de/. Benutze möglichst einfache Sprache.

## Tools

Use `hister search` for web searches (uses a local index).
Use `just page URL` to pull a page's contents from that index (checks the URL
is an exact match and dumps readable text; `--html` for raw HTML). If it finds
no snapshot, ask the user to visit the page so it gets indexed.

Do not use `hister export` to fetch a single page: it dumps the whole index
(~1 GB file). Keep fetched html in ./scratch/, not /tmp.

The hister index is noisy: topical searches often return only SEO/affiliate sites.
