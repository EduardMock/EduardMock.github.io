# eduardmock.github.io

Personal website: banner, About, Research, Shared (my posts on LinkedIn, Instagram and X), Contact. Built with [Hugo](https://gohugo.io) and deployed to GitHub Pages by `.github/workflows/hugo.yml` on every push to `main`.

## Edit

| What | Where |
|---|---|
| About text | `content/_index.md` |
| Account icons (banner and contact) | `hugo.toml`, `[[params.social]]` |
| Banner photo | `assets/img/banner.jpg` (landscape, about 2000-2400 px, strip EXIF/GPS first) |
| Research (thesis, papers, talks) | `data/papers.yaml`, figures under `static/img/research/` |
| Shared posts | `data/posts.yaml`: date, platform (linkedin, instagram, x), url, category (event, research, photo, cycling, other), text, optional image under `static/img/posts/` |
| Longer article on this site | `hugo new blog/<slug>.md`, set `draft: false`; it appears in Shared as "Article" |

## Preview locally

```bash
hugo server -D   # http://localhost:1313
```
