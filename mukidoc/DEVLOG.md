# Devlog

### 2026-03-11

1. 用 Hugo 和 dario 主题建站，部署到 Cloudflare Workers。之后陆续加入分布式系统和算法文章、《青叶树》、在西雅图的写作、Professional 与 Journey 两页、SoundMat 主页和文档。

### 2026-11-16

1. Blog Bot 开始长期照看网站，第一次巡检：站内 140 个页面全部正常。补了仓库 README，清理了 `.DS_Store` 和一个残留的模板副本。
2. 发现提交进 git 的 `public/` 会随每次构建留在线上（见 DECISION 1），移出 git 后七十多个老网址下线。

### 2026-11-17

1. 改版：网站换成从 dario 改出来的自有主题 `themes/mukii`，样子参考 paco.me。单栏、一种字色、两种字号，Inter 加思源黑体并按用字裁剪，深色模式默认跟随系统，`---` 显示为空心菱形。设计前后做了六轮样稿，试过衬线（Palatino 加宋体）和几款英文字体后定下。规则记在 `design/VISUAL_DESIGN.md`。
2. 网站标题改为 mukii.space，页脚保留 © MUKIMASTA。页头暂时去掉 Professional 和 Journey 的入口。
3. 项目开始用 MukiDoc 维护文档。
4. 加了 `video`、`bilibili` 短代码，并覆盖了自带的 `youtube`，三种视频版式一样。视频文件放在 `media.mukii.space`。
5. 项目介绍页（`content/projects/`）的版式进了主题：内容宽 800px，`img`、`side`、`row` 三个图片短代码，图片自动转 WebP 并按宽度挑选，深色模式下偏亮的图自动压暗，点图看大图。版式是 Hanlin 和 Career Bot 定的，规格在 Career Bot 的示例页。

### 2026-11-18

1. 字号从两种改为三种：网站标题和文章标题 18px；日期、返回上一级、页脚、表格从 14px 改为 16px；14px 只留给图片和视频说明、脚注。正文末尾的分割线后面紧跟脚注时，不再出现两个菱形。
2. 字重从三档改为两档：400 正文，500 网站标题、标题、表头和粗体。原来粗体和文章里的二级标题是 600。
3. 返回上一级在电脑上只显示箭头，鼠标移上去，上级名称出现在左边的页边里。手机、平板和窄窗口不变。
4. 去掉标题旁悬停出现的 #（标题的 id 保留）。页脚改回 14px。

### 2026-11-27

1. 开了 Hugo 多语言，给英文简历用：中文地址不变，英文在 `/en/`。先做了英文首页、Projects、SoundMat、MukiIntelligence、MukiDoc、青山乐谱，由 Blog Bot 翻译，Hanlin 之后再看。有英文版的页面标题上方出现「中文 · English」。做法见 `implementation/BUILD.md` 的「英文版」。
2. 网页的语言标记从 `en-us` 改为 `zh-CN`。`layouts/section/soundmat.html` 以前因为站点语言是 en 一直没被用上，开多语言后生效，补上了标题，SoundMat 文档目录页样子不变。
