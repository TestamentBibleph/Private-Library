# Latin Catholic Theological Online Library (public site)

A static website: no server, no build step. It holds **only what may be public**: your English translations, the Refined Logos Graded Triad section, and the public-domain Latin editions listed below.

## What is on the site
- Three groups: **Logos Theology**, **Juridical Theology**, **Latin Neoplatonic Theology**, with authors, volumes and works. Works that are not yet available appear as **empty placeholders**; works whose English is still pending are marked.
- **The Refined Logos Graded Triad** (*Peri Archōn Diōrthōmenon*): reading view with clickable cross-references, a **proposition graph** (arrows show which propositions build on which), a **concept map** of the whole system, and the comparison tables.
- **Public-domain Latin editions** (34 works of Marius Victorinus, Ambrose, Augustine and Boethius) with their edition credit.
- Search over the English text (this volume, this group, or everything), paragraph highlighting (stored only in the reader’s browser), day/night mode, text size.

## Upload to GitHub
1. Create a new public repository. 2. Upload the contents of this folder (index.html, README.md, LICENSES.md, the `data` and `fonts` folders). GitHub’s drag-and-drop takes up to 100 files at a time and this folder has about 95, so if it complains, upload the `data/vol` folder first and then the rest. 3. Settings → Pages → Deploy from a branch → main → / (root).
**Never upload the `library-private` folder.** It is a separate folder on purpose.

## The private original-language texts
The Latin and Greek of your own compilations are in the separate `library-private` folder and are never part of this site. To read them beside the English on your own computer, put `run-local.py` in the folder that contains both `library-site` and `library-private`, run `python3 run-local.py` (Python 3 must be installed), and open http://localhost:8000. A button “Original: off/on” then appears in the header. On GitHub that button does not exist and a direct request for a private file returns “not found”.

## Layout of the data
`data/catalog.json` (groups, authors, works, statuses), `data/vol/<id>.json` (English text and outline of each volume), `data/triad.json` (the treatise, its cross-reference graph and the concept map), `data/latin/*.json` and `data/latin-index.json` (public-domain Latin). To add a work later, add its English to the volume file or create a new one and add it to the catalog.

## Known limits
- Paragraph formatting (italics, footnotes) was not carried over from the Word files; text is plain.
- Original and English are aligned approximately (by section and position), not paragraph by paragraph, because the volumes mix the two languages differently.
- The Patrologia Latina texts are machine-corrected scans and contain errors.
