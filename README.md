# Kang-Jack.github.io

Personal site of Kang (Jack Kang), hosted on GitHub Pages at
https://kang-jack.github.io

A Jekyll site with a clean sidebar-and-cards layout, recreated in
2026 from the old unfinished fork: all unrelated theme content was
removed, the one original post was kept and updated, and each pinned
GitHub project got its own Markdown page.

## Structure

- `index.md` — home page: About, Pinned Projects, Posts
- `projects/*.md` — one page per pinned project
- `_posts/` — blog posts
- `_layouts/` — `default` (sidebar layout) and `post`
- `assets/css/style.css` — styling
- `_config.yml` — site settings

## Deploy

Push to the default branch; GitHub Pages builds the Jekyll site
automatically. Local preview (optional, needs Ruby):

```
bundle install
bundle exec jekyll serve
```
