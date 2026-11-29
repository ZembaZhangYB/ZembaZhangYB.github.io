# ZembaZhangYB.github.io

个人站点，Hugo + PaperMod 构建，GitHub Actions 自动部署。

## 本地预览

```bash
hugo server -D
```

打开 http://localhost:1313

## 写新文章

```bash
hugo new content posts/my-new-post.md
```

然后把 `draft: true` 改成 `false`，push 到 main 即自动发布。

## 首次部署需要做的事（只需一次）

1. 推送到 GitHub：
   ```bash
   git init
   git add .
   git commit -m "init hugo site"
   git branch -M main
   git remote add origin git@github.com:ZembaZhangYB/ZembaZhangYB.github.io.git
   git push -u origin main
   ```

2. 到仓库 **Settings → Pages**，把 **Source** 设为 **GitHub Actions**（不是 "Deploy from a branch"）。

3. 等 Actions 跑完，访问 https://zembazhangyb.github.io/

## 目录结构

```
content/
├── _index.md          首页（个人简介 + 动态）
├── about.md           关于
├── posts/             博客文章
├── publications/      论文
├── projects/          项目
└── search.md          搜索页
static/
├── avatar.svg         头像（换成你的照片：放 avatar.jpg 再改 hugo.yaml）
└── favicon.svg
hugo.yaml              站点配置
```

## 常见修改

- **换头像**：把自己的照片放到 `static/me.jpg`，改 `hugo.yaml` 里 `imageUrl: "/me.jpg"`
- **改邮箱**：`hugo.yaml` 里 `socialIcons` 的 email，以及 `content/about.md`
- **加导航项**：`hugo.yaml` 的 `menu.main`
- **换主题色**：`assets/css/extended/custom.css`（新建这个文件）
