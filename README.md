# Cortical Bytes

Personal blog. Plain Markdown in, static site out.

**Live at:** https://www.kailashganesh.com/

## Writing a post

Every post is just a Markdown file in `content/posts/`, so you can open that
folder in SoloMD and write. A post needs a small header at the top:

```yaml
---
title: "What I learned this week"
date: 2026-11-29
draft: false
---
```

- `draft: true` keeps it off the live site. Flip it to `false` when it's ready.
- The `date` can be omitted if the filename starts with one
  (`2026-11-29-what-i-learned.md`).
- Raw HTML and tables work inside posts.

### Images

Drop images in `static/images/` and reference them as:

```markdown
![description](/images/my-image.jpg)
```

They'll be available at `https://www.kailashganesh.com/images/my-image.jpg`.

## Publishing

`source` is the default branch and the single source of truth. Pull, write,
push — that's the whole workflow. GitHub Actions builds the site and deploys it
to GitHub Pages automatically. No commit message tricks, no manual build step.

```bash
git pull --rebase        # only needed if you've edited from another device
# write in SoloMD...
git add content/posts/my-new-post.md
git commit -m "new post: my new post"
git push
```

If you use SoloMD's built-in GitHub sync instead, point it at the `source`
branch. A pushed post with `draft: false` goes live in about 30 seconds.

## Previewing locally

```bash
hugo server -D   # -D includes drafts
```

Then open http://localhost:1313/.

## Repo layout

| Path | What it is |
| --- | --- |
| `content/posts/` | Your posts — the only folder you normally touch |
| `content/about/`, `content/contact.md` | Static pages |
| `static/images/` | Images used by posts |
| `hugo.toml` | Site config (domain, title, etc.) |
| `themes/ananke/` | Theme, checked into this repo — no submodules to update |
| `.github/workflows/hugo.yaml` | Build + deploy to GitHub Pages |

## Notes

- The theme (`ananke`) is vendored directly in this repo. It has a few small
  local patches so it works with current Hugo. You should never need to touch it.
- `source` is the default branch. The old `master` branch (built HTML from
  2023) has been retired, with a tag `archive/master-2023` preserving it.
- Do not commit the generated `public/` or `resources/` folders — they're
  ignored.
