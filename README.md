# HM e-Portfolio (GitHub Pages)

## Files
- `index.html`: HTML, CSS, JavaScript, charts, menus and editable data in one file.
- `images/hm-hero.png`: supplied HM illustration converted to PNG.

## Publish on gh-pages
1. Upload `index.html` and the `images/` folder to the repository's `gh-pages` branch root.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Choose branch `gh-pages` and folder `/ (root)`, then Save.

## Updating content
- Swim meet cards and individual swim times: edit `swimData` in the JavaScript near the bottom of `index.html`.
- Graphs: edit `chartGroups` to add/remove stroke-distance charts. The graphs use only same-stroke, same-distance individual event times. Relay and medley-relay results are deliberately excluded.
- Articles: edit the article cards in the `JOURNALISM` section. Current links are the two URLs listed in the supplied Word document.
- Profile, leadership, piano and other activities: edit the corresponding HTML sections.
- Hero image: replace `images/hm-hero.png` with another PNG using the same filename, or change the `src` path.

## Data handling notes
- Times in the swim data are numeric seconds for plotting, while the original time string is retained for the meet record cards.
- Relay results are included in the meet history but not in individual progress charts.
- Rankings absent from the Word table are labeled `등위 미기재`.
- The Word file lists the English article titles and URLs, but not full article text. The site therefore links to the original publisher rather than reproducing article text.
