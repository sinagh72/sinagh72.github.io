# sinagh72.github.io

Personal site of **Sina Gholami**: computer vision for ophthalmic imaging.

**Live:** https://sinagh72.github.io

Plain HTML, CSS and a little JavaScript in a single file. No build step and nothing to install.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `og-image.jpg` | 1200×630 preview shown when the link is shared on LinkedIn, Slack or email |
| `cv.pdf` | CV as a PDF. The CV buttons stay hidden until this file exists |
| `photo.jpg` | Optional square headshot (about 600×600). Appears under About once uploaded |

## Updating

Edit `index.html` on GitHub (pencil icon) and commit; the site republishes within a few minutes.

- **New paper:** copy an `<li class="pub">` block into the right group (journal, conference, preprint, abstract). For first-author papers, add `data-first` to the `<li>` and `<span class="first">First author</span>` to the venue line. Filter counts update on their own.
- **New project:** copy an `<article class="work">` block in Selected work.
- **New role:** copy an `<li>` in the Experience timeline.
- **Footer:** update "Updated December 2026".

## The scan at the top

The OCT B-scan in the header is synthetic. It is generated in the browser from a layered model of the retina (no patient data). Move the pointer across it, or focus it and use the arrow keys, to read the A-scan at any point.
