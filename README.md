# 月光博客（Hugo 静态站）

基于 Hugo 的六分区静态博客。站点构建只依赖仓库内的 `content/`、`data/`、`layouts/`、`static/` 等文件，不需要数据库。

## 1. 环境要求

- Hugo **Extended** 版本（推荐 `0.165.0`；普通版缺少依赖功能，请勿使用）。
- Git（用于克隆、提交和触发自动部署）。
- 可选：Python 3，仅在需要重新生成词条映射 `data/terms.json` 时使用。

安装后执行 `hugo version`，输出中应包含 `extended`。

## 2. 本地预览与构建

```bash
# 克隆仓库后进入项目目录
git clone <仓库地址>
cd <仓库目录>

# 本地预览（包含草稿），浏览器访问 http://localhost:1313/
hugo server -D

# 正式构建，产物在 public/
hugo --logLevel warn --cleanDestinationDir
```

说明：

- `hugo server` 会监听模板、配置和内容变化并自动刷新；首次构建较慢属正常现象。
- `public/` 是生成产物，不要手工修改，也不要提交。
- Windows 下若 `--cleanDestinationDir` 偶发 `directory is not empty`，删除 `public/` 后重新构建即可：

```powershell
Remove-Item public -Recurse -Force
hugo --logLevel warn --cleanDestinationDir
```

## 3. 部署方法

### 3.1 GitHub Pages（默认）

工作流：`.github/workflows/pages.yml`。推送到 `main` 或手动触发后，自动安装 Hugo Extended、构建并发布。

首次配置：

1. 仓库 **Settings → Pages → Build and deployment**，将 **Source** 设为 **GitHub Actions**。
2. 仓库 **Settings → Secrets and variables → Actions → Variables**，新建仓库变量 `SITE_BASEURL`，值为站点完整地址且**必须以 `/` 结尾**，例如 `https://<域名>/` 或 `https://<用户名>.github.io/<仓库名>/`。
3. 推送到 `main`；或在 **Actions → Deploy to GitHub Pages → Run workflow** 手动触发。
4. 构建成功后，在工作流摘要页查看发布地址。

站点同时支持根路径和项目子路径部署，只要 `SITE_BASEURL` 正确，站内样式、导航、分页和链接会自动适配。

可选：绑定自定义域名。

- 在 `static/CNAME` 中写入域名（只写域名，不带协议和斜杠），构建后会复制到 `public/CNAME`。
- 在仓库 **Settings → Pages → Custom domain** 填入同一域名。
- 按 GitHub Pages 文档为该域名配置 DNS，并在 Pages 设置中启用 HTTPS。

### 3.2 自建服务器

同一个工作流也支持通过 SSH/rsync 发布到自有服务器。

1. 在仓库 **Settings → Secrets and variables → Actions → Secrets** 中配置以下项（名称固定，**值请自行填写，不要写进仓库文件**）：

   | Secret | 含义 |
   | --- | --- |
   | `SSH_HOST` | 服务器地址 |
   | `SSH_USER` | SSH 用户名 |
   | `SSH_PORT` | SSH 端口 |
   | `SSH_KEY` | 私钥内容 |
   | `DEPLOY_PATH` | 站点根目录的绝对路径 |

2. 设置仓库变量 `DEPLOY_TARGET` 为 `server` 或 `both`；也可手动运行工作流，在 `target` 中选择 `server` / `both` / `github`。未配置时默认只发布到 GitHub Pages。
3. 部署使用 `rsync -az --delete`，会删除目标目录中不再存在的文件。请确保部署用户对目录有写权限，并在首次切换前备份原目录。

### 3.3 普通静态托管

不使用 Actions 时，可本地构建后将 `public/` 整个目录上传到任意静态托管服务：

```bash
hugo --logLevel warn --cleanDestinationDir --baseURL "https://<域名>/"
```

`baseURL` 必须与实际访问地址一致；子路径部署时同样要以 `/` 结尾。

## 4. 使用方法

### 4.1 新增文章

文章放在对应分区的 `archives/` 目录下：

| 分区 | 目录 |
| --- | --- |
| 主站 | `content/archives/` |
| 微博 | `content/weibo/archives/` |
| 谷歌 | `content/google/archives/` |
| 影评 | `content/movie/archives/` |
| 运营 | `content/info/archives/` |
| 应用 | `content/apps/archives/` |

文件名即文章 URL 中的编号，建议沿用纯数字且与 front matter 的 `slug` 一致，同一分区内不要重复。示例：

```markdown
---
title: "文章标题"
date: 2026-11-07T10:00:00+08:00
slug: "1000"
draft: false
categories:
  - "分类中文名"
tags:
  - "标签中文名"
---

正文内容……

![配图说明](upload/example.jpg)
```

要点：

- `draft: true` 的文章只在本地 `hugo server -D` 中可见，正式构建不会输出。
- `categories` / `tags` 写**中文词条名**，不要写英文别名。
- 正文图片写相对路径（如 `upload/example.jpg`），构建时会自动转成 `hugo.toml` 中 `params.image_cdn` 指定 CDN 上的地址；图片需先上传到 CDN，否则线上会显示坏图。不要把正文图片放进 `static/` 再引用。
- `google`、`movie`、`apps` 三个分区会在列表显示正文第一张 Markdown 图片和标签；其他分区默认纯文字列表。

### 4.2 新增分类或标签

词条的中英文映射保存在 `data/terms.json`，该文件由 `scripts/generate_terms.py` 根据本地原始资料生成，**不要手工编辑**。

流程：在本地原始资料中登记中文名与英文别名 → 文章中使用该中文名 → 运行 `python scripts/generate_terms.py` → 重新构建。脚本依赖本地 Python 环境与 ODBC 驱动；如果仅做内容维护、没有新增词条，无需运行。只改文章而不重新生成映射，分类/标签会显示为不可点击的文字，也不会生成词条页。

### 4.3 常用配置

| 需求 | 修改位置 |
| --- | --- |
| 站点标题、基础地址、每页文章数、代码高亮、图片 CDN 域名 | `hugo.toml` |
| 分区名称、副标题、导航、列表图片/标签开关 | `data/sections.yaml` |
| 侧栏搜索引擎 | `data/search.yaml` |
| 浏览器在线编辑文章 | 根目录下的 `.pages.yml`（Pages CMS 配置） |

Pages CMS 接入方式：打开 Pages CMS，使用有仓库写权限的 GitHub 账号授权并选择本仓库的 `main` 分支，即可按分区新建/编辑文章。保存会直接提交到 `main` 并触发部署；本地有未提交改动时，先拉取再继续，避免冲突。在线编辑时 `slug` 填该分区下一个未使用的数字，已有文章的 `slug` 不要改动，否则 URL 会变化。

## 5. 注意事项

- 日常维护不要修改 `public/`、`data/terms.json` 以及模板生成页面。
- 改 `SITE_BASEURL` 后必须重新运行工作流或重新构建，站内绝对链接才会同步更新。
- 构建产物中的图片来自外部 CDN，本地预览时也需要网络才能看到图片。
- 更详细的内部维护说明见 `docs/项目说明.md`（该文件未纳入 Git 版本管理）。
