# ZembaZhangYB.github.io

个人站点，Hugo + PaperMod 构建，GitHub Actions 自动部署。

线上地址：https://zembazhangyb.github.io/

## 本地预览

```bash
hugo server -D
```

需要 Hugo extended（v0.140+）。打开 http://localhost:1313

## 写文章

站内「编辑」页输入密码后可以直接跳转 GitHub 在线编辑器新建或修改文章；
也可以在本地：

```bash
hugo new content posts/my-new-post.md
```

front matter 里加分类：

```yaml
categories: ["技术"]   # 技术 / 生活 / 足球 / 音乐
tags: ["调度", "架构"]
```

push 到 main 后自动构建，约一分钟上线。

## 目录结构

```
content/
├── _index.md                 首页（profile + 座右铭 + 访客计数）
├── about.md                  你好（个人经历）
├── posts/                    博客文章
├── publications/             成果（论文 / 专利 / 其他）
├── projects/                 项目经历
├── guestbook.md              留言板
├── editor.md                 文章编辑入口
└── search.md                 全站搜索

layouts/
├── _default/guestbook.html   留言板（读 GitHub Issues 渲染成卡片）
├── _default/editor.html      编辑页（密码 → GitHub 在线编辑器）
├── posts/list.html           博客列表（分类筛选 + 页内搜索）
└── _partials/                首页 profile、社交图标

assets/css/extended/custom.css  自定义样式
hugo.yaml                       站点配置
static/                         头像、favicon
```

## 说明

- **留言板**：数据存在本仓库的 Issue 里，页面用 GitHub 公开 API 读取渲染。访客留言需要 GitHub 账号。
- **编辑页**：密码只用来隐藏入口，真正的写权限由 GitHub 登录状态决定。
- **访客计数**：使用不蒜子，加载失败时自动隐藏。
- **分类**：`hugo.yaml` 的 `params.blogCategories` 决定博客页的筛选按钮。
- **头像**：`static/me.jpg`，路径在 `hugo.yaml` 的 `profileMode.imageUrl`。
