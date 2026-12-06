# kadaliao.github.io

个人主页，中英双语（默认英语）。手写的 HTML / CSS / JS，没有框架，没有构建步骤，push 到 `main` 就由 GitHub Actions 直接发布。

```
index.html            主页（hero、Agent 工具、应用、小游戏、插件、最近发布、关于），中英两份文字都在里面
404.html              没有页面时
assets/style.css      全站样式（极光、网格、卡片高光）
assets/app.js         中英切换、逐块浮现、光标光斑、⌘K 面板、GitHub 星标、点击复制
assets/img/           应用截图（从各项目仓库的 docs 里取，压成 WebP）
assets/favicon.svg    图标
```

个人介绍和 GitHub 主页（[kadaliao/kadaliao](https://github.com/kadaliao/kadaliao)）的 About Me 保持一致，改的时候两边一起改。

## 本地预览

```sh
python3 -m http.server 8080
# http://127.0.0.1:8080
```

直接双击 `index.html` 也能看，只是相对路径的 favicon 会失效。

## 中英双语

- 每段给人看的文字都写两份，紧挨着：`<span lang="en">…</span><span lang="zh">…</span>`。`style.css` 按 `<html data-lang>` 只显示其中一份，改文案时两边一起改。
- 默认英语。`<head>` 里的小脚本在渲染前定语言：地址里的 `?lang=zh` > 上次在右上角切换时存的（localStorage `kada:lang`）> 英语。切换后地址栏跟着变，复制出去的链接打开就是同一种语言。
- 属性没法写两份：`aria-label`、`placeholder` 写英文，中文放在 `data-zh-label`、`data-zh-placeholder`，`app.js` 切换时替换。复制按钮里的 `.copy-state` 留空，由 `app.js` 填。
- 截图里有文字、两种语言各有一张的（金融），写两个 `<img lang="en">` / `<img lang="zh">`。
- `app.js` 里自己拼的文字（「3 days ago」、⌘K 面板、复制提示）用 `t('English', '中文')`。⌘K 面板按两种语言的介绍一起搜。
- 个人介绍和 GitHub 主页的 About Me 对应：英文照抄那边，中文是它的译文。

## 改内容

- 文案、卡片都在 `index.html` 里。应用卡片是 `<a class="card app">`：上面 `.shot` 放截图，下面 `.app-body` 放文字；插件卡片是 `<a class="card c-plugin">`。游戏卡片链到能玩的网址，不链仓库。
- 卡片里还要放别的链接时（开心果的三个平台、dsh-plugins 里的几个插件），卡片改用 `<div class="card">`，标题写成 `<a class="card-link">`，它会铺满整张卡；子链接放在 `.plats` 或 `.sub-list` 里，会浮在上面，⌘K 面板也会收进去。
- 卡片右上角的星标和「最近更新」由 `assets/app.js` 从 GitHub API 取，取不到就不显示，不会报错。`data-repo` 可以写多个仓库，星标加起来。新仓库记得加进 `#last-push` 的 `data-repos`。
- 栅格是 12 栏，卡片用 `w-7`、`w-6`、`w-5`、`w-4` 定宽，一行拼满 12（7 + 5、6 + 6、4 × 3）；响应式已经统一处理。再给卡片一个 `.c-*` 类，在 `style.css` 的「各自的底色」里配 `--tint`，截图位置不合适也在那附近调。
- 没有截图的（Chezmate、ocu）用 HTML 画，窗口用 `.mock-win`。一行只放一张的大卡（ocu、Chezmate、金融）加 `w-12 wide`，左图右文。
- 换截图：放进 `assets/img/`，`cwebp -q 80 -resize 1200 0 in.png -o out.webp`，`<img>` 写上实际的宽高。只有 GIF 或动图的项目（岛民、Notchfax、Open Agent Docs）是从动图里抽一帧做的：`magick in.gif -coalesce f-%03d.png`；Exit 是从 `docs/images/effects.jpg` 里裁了六格拼的。
- hero 终端里的 `.term-tags` 是 tap 里其他软件的名字，点一下复制完整安装命令；tap 加了新软件记得补上（cask 带 `--cask`，formula 不带）。
- 「最近发布」是手写的，发了新版本记得改。

## 部署

`.github/workflows/deploy.yml`：推 `main` → 上传仓库根目录 → GitHub Pages。
