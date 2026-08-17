# The Odyssey — A Companion

A simple, single-page bilingual (English / Italian) companion to Homer's *Odyssey*.

- **24 collapsible chapters**, one per book of the poem
- Each with a short, plain-language **summary plus the context** needed to follow it
- A **classical painting or engraving** of the scene for every book
- **Light / dark theme** (follows your system by default; toggle in the top bar)
- **English / Italian** toggle

Everything lives in a single self-contained `index.html` (content and translations are embedded as data); the paintings are in `images/`. No build step, no dependencies.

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
Rijksmuseum. Two visual sources are used:

- **Famous paintings** at the iconic moments — Arnold Böcklin, Frederic Leighton,
  Francesco Hayez, J. M. W. Turner, John William Waterhouse, Henry Fuseli,
  Pinturicchio, Lovis Corinth, and J. H. W. Tischbein.
- The engraving cycle **_The Works of Odysseus_ (*Les Travaux d'Ulysse*)** after
  **Theodoor van Thulden** (17th c.) for the connecting chapters, plus two
  Rijksmuseum engravings for the Telemachus books.

Each image's title and artist are shown in its caption on the page. Files are
named `images/01.jpg` … `images/24.jpg`, matching the book numbers, so any image
is easy to swap for a different one.

The summaries were written for this companion.
