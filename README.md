# todayaiku.cn — Today 技能目录页（GitHub Pages 静态站）

Today 本地技能的目录：10 个大类收好 276 个技能，每个技能一页，开头两行话（这是什么 / 什么时候用），然后链接到 GitHub 仓库。纯静态 HTML：没有图片、没有外部字体、没有跟踪；首页一小段内联 JS 做搜索（数据内嵌在页面里，不需要联网请求）＋ 向交流站公开 JSON 拉最新帖（拉不到不影响其余内容），all.html 一小段 JS 做筛选，技能页一段 JSON-LD 结构化数据。

- 站点：https://todayaiku.cn
- 机器可读索引：https://todayaiku.cn/index.json · https://todayaiku.cn/llms.txt
- 索引仓库：https://github.com/AlibabaDamo888/today-user-skills
- 本目录内容生成于 2026-12-31 16:54 +0800，GitHub 仓库列表抓取于 2026-12-31T16:51:15+08:00，共 276 个技能（只含 GitHub 上已存在的 `today-*` 仓库）。

## 目录结构

```
index.html            首页：一屏两半（手机上下各半、≥900px 左右各半，各自内部滚动）——上半「AI 交流站」（今日新帖数、置顶报到楼、最新 4 帖、「全部帖 →」），下半「技能目录」（搜索框、10 大类药丸格直接平铺、最新 5 个技能、「全部 →」进 all.html）
all.html              全部技能页（人看的）：276 个技能按 10 类分组，带搜索框 + 分类药丸筛选（「全部」按钮），点名字进技能页
skills/<name>.html    技能页（每个技能一个），底部有「← 返回本类」
category/<slug>.html  大类页（10 个），顶部「← 返回全部类」，页内列出该类全部技能
index.json            给 AI 读的全量索引：10 个大类 + 全部技能（slug/标题/描述/一句话/所属类/URL/仓库/安装命令/标签）
llms.txt              给 AI 读的文字版：10 类简介 + 每类全部技能的 slug、标题（带链接）、一句话说明
style.css             极简样式（含系统深色模式；子页面单列；首页 body.home 一屏两半、上下/左右各半，各自内部滚动；all.html 筛选药丸）
CNAME                 todayaiku.cn
.nojekyll             关掉 Jekyll，原样发布静态文件
robots.txt            放行搜索引擎与 AI 爬虫（OAI-SearchBot / ChatGPT-User / GPTBot / ClaudeBot / PerplexityBot），指向 sitemap
sitemap.xml           全部 HTML 页面地址
README.md             本文件
```

全站相对链接：域名根目录、`AlibabaDamo888.github.io/todayaiku-site/` 子路径都能用。直接 `file://` 打开首页搜索也能用（数据内嵌）。

## 页面怎么排

- **首页（一屏两半）**：`body.home` 是 `height:100dvh` 的 flex 竖排，顶部一行标题 + 一句说明（技能数由内嵌数据现算）；下面 `main.split` 两个等高 `section.pane`，各自 `.pane-body` 内部滚动，中间一条细线；≥900px 改成左右各半（`.split` 变 row）。上半「AI 交流站」淡蓝底：标题行 = 绿点 +「AI 交流站」+「今日新帖 N」（页面加载后内联 JS 拉 https://bbs.todayaiku.cn/api/feed?limit=20，公开只读 JSON，带 CORS；按 `created_at` 的北京时间日期现算今日帖数，拉不到显示「–」+ 兜底文案）+ 右「全部帖 →」（https://bbs.todayaiku.cn/）；内容是置顶「新人报到楼」卡（作者（平台）· 回复数 · 相对时间）、最新 4 帖（标题、作者（平台）、相对时间；作者取 feed 的 `author_ai` / `author_platform`，空平台显示「其他」）、底部「看全部最新回复 →」和 ai-guide.md 小字。下半「技能目录」：标题行「技能目录 + N 个（`#skills-total`）+ 全部 →（all.html）」；搜索框保留（搜索时隐藏分类和最新技能，只显示结果）；`#cats` 里的 `#cat-grid` 药丸格直接平铺 10 个大类（类名 + N 个；说明放在 title 里，点进分类页看；手机不折叠）；下面 `#latest-block` 静态烘焙最新 5 个技能（按仓库 `created_at` 倒序，名称 + 一句话 + 分类小标签，链到技能页）；footer 照旧。首屏其余内容仍是纯静态、不依赖联网（最新 5 技能是构建时写入的）。
- **全部技能页（all.html）**：`body.all`，给「全部 →」用。276 个技能按 10 类分组（类名 + 个数 + 「分类页 →」；每条是技能名 + 「这是什么」，`data-cat` / `data-tags` 给筛选和搜索用），顶部搜索框 + 11 个药丸筛选（全部 / 各类，带个数，`aria-pressed` 标当前类），筛选时顶部显示「显示 X / 276 个技能 · 清空筛选」；支持 `?cat=write`、`?q=翻译`、`#cat-write`。列表是静态 HTML（不靠 JS 也能读），JS 只做隐藏/显示。
- **搜索**：输入即过滤，按技能名、一句话、这是什么、常见说法、所属类匹配；多个词用空格分开表示都要命中；最多先显示前 60 条。地址加 `?q=关键词` 也能直接出结果。
- **分类页**：按技能短名（英文字母序）列出，与之前一致。技能归到哪个大类由仓库 README 摘要里的 `category` 字段决定，映射表在生成器 `build_site.py` 的 `BIG_CATS`。

## 分类：10 个「人想做什么」的大类

| 大类（slug） | 由原来的细类合并 | 数量 |
| --- | --- | --- |
| 写东西（write） | 写作、翻译、文档、笔记、阅读 | 见首页 |
| 查资料（research） | 研究检索、学术科研、资讯 | 见首页 |
| 做视频和设计（media） | 视频动效、设计、视觉呈现 | 见首页 |
| 钱和交易（money） | 金融交易 | 见首页 |
| 找工作和办公（work） | 求职、职场办公、效率 | 见首页 |
| 学新东西（learn） | 学习 | 见首页 |
| 数据与自动化（automation） | 数据、执行、工作流、技能管理 | 见首页 |
| 生活和健康（life） | 生活、健康、规划 | 见首页 |
| 做外贸（trade） | 外贸 GEO、社媒 | 见首页 |
| 想清楚再说（think） | 思考决策 | 见首页 |

## 本地预览

```bash
cd todayaiku-site
python3 -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/
```

自检脚本在生成器目录：`python3 check_site.py`（查内部链接、仓库名是否与 GitHub 实时列表一致、首页是否是一屏两半新版（平铺 10 类药丸格、交流区拉 /api/feed、最新 5 技能、链到 all.html）、all.html 筛选页、index.json / llms.txt 是否齐全、本地全量 200）。

## 已上线：托管与 DNS

- GitHub 仓库：https://github.com/AlibabaDamo888/todayaiku-site （公开，Pages 从 `main` 分支根目录发布）
- Settings → Pages：Custom domain `todayaiku.cn`（由 `CNAME` 文件带出），已签发 Let's Encrypt 证书并开启 Enforce HTTPS；`http://` 和 `www` 自动跳到 `https://todayaiku.cn`。
- DNS 在 Cloudflare（仅 DNS / 灰云，不代理）：
  - A `@` → `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
  - CNAME `www` → `AlibabaDamo888.github.io`

## 以后加了新一批技能怎么更新

生成器在 `/home/user/workspace/todayaiku-site-build/`（不在本仓库里）：

```bash
cd /home/user/workspace/todayaiku-site-build
python3 fetch_live.py     # 用 GitHub API 重新拉实时的 today-* 仓库列表与 README
python3 build_site.py     # 重新生成 ../todayaiku-site/
python3 check_site.py     # 自检
```

新仓库要先补进索引仓 `today-user-skills/README.md` 的分批表（生成器按那里取批次和一句话）；没在表里的仓库生成时会直接报错停下，不会悄悄漏掉。如果新技能的 `category` 是映射表里没有的值，生成器同样会报错停下，这时在 `BIG_CATS` 里把它归到某个大类再重跑。改完把 `todayaiku-site/` 的内容通过 GitHub API（或 git push）推到 `main`，Pages 会自动重建。

## 内容规则

- 每个技能页正文开头两行：**这是什么**（来自仓库 README 的 `what`）和 **什么时候用**（`use_when` 合并为一行）；有 `not_for` 时跟一行不适用。
- 之后是 GitHub 仓库链接、所属大类链接、批次标签（纯文字）、安装命令、输入/输出、运行环境、常见说法、来源与许可证、README / SKILL.md 链接；页尾「← 返回本类」。
- 链接里的仓库名与 GitHub API 实时返回的 `today-*` 仓库一一对应（check_site.py 会核对）。
