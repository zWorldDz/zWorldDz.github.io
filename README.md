# zWorldDz.github.io

使用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主題的部落格。

## 新增文章
```bash
git clone --recurse-submodules https://github.com/zWorldDz/zWorldDz.github.io.git
hugo new content posts/xxx.md   # 寫完把 draft 改成 false
hugo server -D                  # 本機預覽
```

## 部署
推送到 `main` 分支後，GitHub Actions 會自動建置並部署到 https://zWorldDz.github.io/ 。
