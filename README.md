# Personal website of Jiaxin Huang

Live at https://huangjiaxin.org. Last updated December 2026.

The site is five pages: `index.html` (home) and one page per research perspective, `spatial.html`,
`reconstruction.html`, `navigation.html` and `safety.html`. `cv.pdf` is the CV it links to (the website copy,
without the phone number). The folders: `figs` (paper figures), `posters` (NeurIPS 2025 posters, PDF plus preview),
`videos` (demo videos with preview frames), `fonts` (the Charter web font; its notice is in
`fonts/LICENSE-Charter.txt`) and `photos`. Nothing else is needed: no build step, no framework, no tracking.

## Hosting

- GitHub Pages, public repository `Habseligkeiten87.github.io`, branch `main`, folder `/ (root)`.
- Custom domain `huangjiaxin.org` (registered at Cloudflare). DNS: four **A** records for `@` pointing to
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, and one **CNAME** record for `www`
  pointing to `habseligkeiten87.github.io`, all set to "DNS only". *Enforce HTTPS* is on in **Settings → Pages**.
- The repository also holds two small files that must stay: `CNAME` (the custom domain) and `.nojekyll`.

## Publishing an update

1. Open the repository on GitHub and choose **Add file → Upload files**.
2. Drag in the files that changed, with the same names and folders as here. Dragging a whole folder such as `figs`
   keeps its structure; files that did not change are simply left as they are.
3. Commit. The site refreshes after a minute or two (a hard reload shows it sooner).

December 2026 update: the five `.html` files, `cv.pdf`, six new files in `figs` (`navttt-*.webp`) and two new
files in `videos` (`xnav-one-take.mp4` and `xnav-one-take-poster.webp`). GitHub's upload page accepts files up to
25 MB each; the film is about 14 MB.

## Editing

- The five pages are the source; there is no separate generator. The home page and the perspective pages repeat
  some content (paper titles, authors, the folded quotations), so ask Claude to update them together when a paper,
  a News item or the research text changes.
- New CV: replace `cv.pdf` (keep the name).
- The item numbers in the publication list (S17, C9, ...) are the ones in the CV's `04_Publication.tex`.

## Adding photos

1. Put the image files in the `photos` folder next to `index.html`
   (JPEG, about 1600 px on the long side keeps the page fast).
2. Open `index.html`, search for `window.PHOTOS = [];` and list the photos, for example:

       window.PHOTOS = [
         { src: "photos/hiking-1.jpg", alt: "Ridge trail above the clouds", caption: "Hiking, 2026" },
         { src: "photos/hyrox-2026.jpg", alt: "Sled push at a HYROX race", caption: "HYROX, 2026" }
       ];

3. The Photos block in the Life section appears as soon as the list has one entry;
   each photo opens in a viewer with Previous / Next.
4. Upload the `photos` folder to the GitHub repository together with `index.html`.

## Paper figures

- Each figure comes in two sizes: `*-1100.webp` is shown on the page, `*-full.webp` opens in the viewer.
- They sit under SURPRISE3D (teaser), MLLM-For3D (framework), GuidedNav (teaser and framework), NavTTT (teaser,
  framework and, on the navigation page, the real-robot figure) and HUGE-Bench (teaser), both on the perspective
  pages and in the publication list, where they stay folded until a visitor opens them.
- X-Nav is shown with its one-take film instead of a figure (see below). To add a figure as well (for example
  Figure 1 of the report), send the image to Claude; it is added the same way.

## Fonts

- Headings and quotations: Charter (in `fonts/`). Running text: Aptos where the visitor has it installed,
  otherwise Lato. Small labels: Lato (from Google Fonts). Chinese: Noto Serif SC and Ma Shan Zheng.
- Aptos is Microsoft's font and cannot be bundled with the site, so most visitors see Lato for running text.

## Posters and videos

- `posters/*-1100.webp` is the preview shown on the page; clicking it opens the PDF in `posters/`.
- `videos/*.mp4` are small H.264 files (about 1 to 4 MB each) that play muted while on screen and pause when
  scrolled away; `*-poster.webp` is the frame shown before playback. To add a demo, send Claude the video and the
  paper it belongs to.
- `videos/xnav-one-take.mp4` is the X-Nav film on the navigation page (1 min 53 s, 1280 × 720, 30 fps, about 14 MB,
  made from the full-quality 1080p 60 fps file). It also starts muted; the controls turn the sound on. It does not
  loop. Keep any replacement under 25 MB so that it can still be uploaded through the GitHub website.
