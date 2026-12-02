# Yidong Song — Personal Academic Website

Bilingual (English / 中文) academic homepage for **Yidong Song**, Nankai University.
Built from the `github-pages-nankai-black` template and prepared as a static
GitHub Pages site.

## Pages

| URL | Content |
| --- | --- |
| `/` (`index.html`) | Home, Publications, Group, Join Us, News (single page) |
| `/chinese.html` | Redirects to the Chinese home |
| `/publications.html`, `/group.html`, `/join-us.html`, `/news.html` | Legacy redirects |

Language is remembered in `localStorage` and can also be forced with
`?lang=en` or `?lang=zh`. Navigation preserves the current section when
switching languages.

## Deploying to GitHub Pages

The site is plain static HTML — no build step, no Jekyll (`.nojekyll` is included).

```bash
# replace the contents of the existing repository
git clone https://github.com/yidongsong/YidongSong.git
cd YidongSong
# remove old files, then copy this folder's contents (including .nojekyll)
git add -A
git commit -m "Redesign personal homepage"
git push origin main
```

Then check **Settings → Pages** (source: `Deploy from a branch`, branch `main`, folder `/`).
The site is published at <https://yidongsong.github.io/YidongSong/>.

## Files

```
index.html              # the whole site (both languages)
assets/profile.jpg      # portrait (640×800)
assets/profile-320.jpg  # smaller portrait for narrow screens
assets/og-cover.jpg     # social sharing card (1200×630)
assets/favicon*         # favicon / apple-touch-icon
*.html                  # legacy redirects
```

Portrait source: the high-resolution photo in the previous repository
(`images/yidongsong.pic.jpg`).
