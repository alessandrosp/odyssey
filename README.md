# The Odyssey — A Companion

A simple, single-page bilingual (English / Italian) companion to Homer's *Odyssey*.

- **24 collapsible chapters**, one per book of the poem
- Each with a short, plain-language **summary plus the context** needed to follow it
- A **gallery of matching artworks** for every book — a large feature image plus a
  thumbnail grid; click any image for a **lightbox** (arrow keys / swipe to browse)
- Artworks span paintings, old-master engravings, and **ancient Greek vases, Roman
  mosaics and frescoes**, so readers can picture unfamiliar scenes and settings
- **Cinzel** display type (Roman inscriptional capitals) for headings
- **Light / dark theme** (follows your system by default; toggle in the top bar)
- **English / Italian** toggle

Content and translations are embedded in a single `index.html`; the ~90 images live
in `images/art/` (paintings and ancient works) and `images/vt/` (the van Thulden
engraving cycle). Headings load the Cinzel and EB Garamond web fonts from Google
Fonts; everything else is self-contained. No build step, no dependencies.

## View locally

Just open `index.html` in a browser, or serve the folder, e.g.:

```bash
python -m http.server 8000
```

then visit <http://localhost:8000>.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `odyssey`) and push this folder to it:

   ```bash
   git init
   git add .
   git commit -m "The Odyssey companion site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/odyssey.git
   git push -u origin main
   ```

2. On GitHub, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch **main** and folder **/ (root)**, and save.
3. The site will be published at `https://<your-username>.github.io/odyssey/`.

## Image credits

All artworks are in the **public domain**, retrieved via Wikimedia Commons and the
Rijksmuseum. Three kinds of source are mixed:

- **Paintings** — Böcklin, Brueghel, Leighton, Lastman, Hayez, Turner, Jordaens,
  Waterhouse, Fuseli, Allori, Draper, Pinturicchio, Corinth, Degeorge, Primaticcio
  and Tischbein.
- The complete engraving cycle **_The Works of Odysseus_ (*Les Travaux d'Ulysse*)**
  after **Theodoor van Thulden** (17th c.), plus two Rijksmuseum engravings for the
  Telemachus books.
- **Ancient art** that depicts the actual episodes — the Eleusis amphora (blinding
  of Polyphemus), the Siren Vase, the Chiusi "Penelope Painter" skyphoi (the scar
  recognition and the slaughter), the Bardo mosaic, and a Roman fresco from Pompeii.

Each image's title and source are shown in its caption. Files live in
`images/art/<name>.jpg` and `images/vt/<plate-number>.jpg`; each book's image list
(with English/Italian captions) is the `images` array in that book's entry in
`index.html`, so images are easy to add, remove or reorder.

The summaries were written for this companion.
