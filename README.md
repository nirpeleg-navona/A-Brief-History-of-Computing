# A Brief History of Computing — site package

- `a-brief-history-of-computing.html`: the essay. Self-contained apart from Google Fonts (Barlow). Light and dark follow the reader's system setting. Same design as `hold-this-until-i-ask.html`.
- `blocks/`: interactive simulations, embedded in the essay as iframes with `?embed`. This essay has none yet; the folder is kept so every essay in the series has the same layout.
- `img/`: essay images as JPEG. They are about 880 px wide, the size Google Docs exported; replace them with 1600 px versions when the originals are at hand. `hero.jpg` is the title image and the Open Graph image.
- `media/`: GIFs and feed videos for posts. None yet.

Keep the folder structure; paths are relative. The Open Graph image tag points at `img/hero.jpg` relative to the page; make it absolute once the page has its URL.
