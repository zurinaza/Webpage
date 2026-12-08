# Prof. Ts. Dr. Zurina Zainal Abidin — academic website

Live at **https://zurinaza.github.io/Webpage/**

Professor of Chemical and Environmental Engineering, Faculty of Engineering,
Universiti Putra Malaysia. The site covers research lines, publications,
projects, patents, teaching, outreach and contact details.

## What is in this repository

```
index.html     the entire site — markup, styles, scripts
images/        photographs, referenced by relative path
README.md      this file
```

GitHub Pages serves `index.html` automatically, so the address needs no
filename on the end.

## Editing

Open `index.html` in any plain-text editor. It is organised as:

- `<style>` in the head — the whole visual system, grouped by component
- the navigation — one button per tab, each carrying a `data-go` target
- one `<section>` per tab, plus the cover
- `<script>` at the foot — the publication list and the behaviour for tab
  switching, search, the matchmaker, the quiz and the gallery lightbox

**Adding a publication.** Find `const PUBS=[` and add a row in the same shape
as the others. The paper count, the filter chips and the year histogram all
recalculate on their own — nothing else needs touching.

**Adding a photograph.** Put the file in `images/`, then copy an existing
`<figure class="g-item">` block in the gallery and change the `src`, the `alt`
and the caption. Every image carries `onerror="this.remove()"`, so a missing
file falls back to its coloured label rather than showing a broken icon.

## Figures that go stale

These are written into the page and do not update themselves:

| Figure | Where it appears | Source |
|---|---|---|
| Scopus citations | hero band, publications text | Scopus |
| Scopus h-index | hero band, ID chip, news card | Scopus |
| Scopus documents | ID chip, news card | Scopus |
| Google Scholar citations | ID chip, news card | Google Scholar |
| ResearchGate items | ID chip | ResearchGate |

Each one appears in more than one place, so a refresh has to change all of
them or the page contradicts itself.

Counts for students supervised, patents, funded projects and outreach
programmes come from personal records and are updated by hand. The journal
paper count is the exception: it is computed from the `PUBS` list at page
load, so it follows the list automatically.
