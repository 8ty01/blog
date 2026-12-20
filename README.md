# 8ty.in

Source for [8ty.in](https://8ty.in). Built with [Hugo](https://gohugo.io) and deployed to GitHub Pages on every push to `main`.

## Local preview

```sh
hugo server --buildDrafts
```

Then open http://localhost:1313.

## New post

```sh
hugo new content posts/my-post.md
```

Set `draft: false` when it's ready, then commit and push.

## Layout

```
content/posts/   posts (Markdown)
static/          images and files served as-is
layouts/         templates
assets/css/      styles
hugo.toml        site settings
```
