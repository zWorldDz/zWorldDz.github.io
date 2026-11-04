# zWorldDz.github.io

Source for [zWorldDz's Blog](https://zworlddz.github.io/), built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme.

## Add a post

```bash
git clone --recurse-submodules https://github.com/zWorldDz/zWorldDz.github.io.git
hugo new content posts/xxx.md   # set draft: false when ready
hugo server -D                  # local preview
```

## Deploy

Pushing to `main` triggers GitHub Actions, which builds the site and deploys it to GitHub Pages at https://zworlddz.github.io/.
