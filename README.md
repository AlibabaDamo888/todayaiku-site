# todayaiku.cn — Today 技能目录页（GitHub Pages 静态站）

Today 本地技能的纯文字目录：10 个大类收好，每个技能一页，开头两行话（这是什么 / 什么时候用），然后链接到 GitHub 仓库。纯静态 HTML，无图片、无 JS（只有一段 JSON-LD 结构化数据），无外部字体，无跟踪。

- 站点：https://todayaiku.cn
- 索引仓库：https://github.com/AlibabaDamo888/today-user-skills
- 本目录内容生成于 2026-12-30 13:13 +0800，GitHub 仓库列表抓取于 2026-12-30T13:11:40+08:00，共 161 个技能（只含 GitHub 上已存在的 `today-*` 仓库）。

## 目录结构

```
index.html            首页：站点名、一句说明、10 个大类入口（带数量）、全部技能列表
skills/<name>.html    技能页（每个技能一个）
category/<slug>.html  大类页（10 个，见下表）
style.css             极简样式（含系统深色模式）
CNAME                 todayaiku.cn
.nojekyll             关掉 Jekyll，原样发布静态文件
robots.txt            放行搜索引擎与 AI 爬虫（OAI-SearchBot / ChatGPT-User / ClaudeBot / PerplexityBot），指向 sitemap
sitemap.xml           全部页面地址
llms.txt              给 AI 读的一句话介绍 + 入口 + 全部技能清单
README.md             本文件
```

全站相对链接：域名根目录、`AlibabaDamo888.github.io/todayaiku-site/` 子路径、本地 `file://` 打开都能用。

## 分类：10 个「人想做什么」的大类

首页把类别放最前面当主入口；批次（第一到第五批 / 自研 GEO）只作为技能页上的一行标签「标签：…」，不做导航，也不再单独出批次页。每个大类由原来的细类合并而来（原来的 26 个细类页已删除）：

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

大类页里按技能短名（英文字母序）列出，与之前细类页的排法一致。技能归到哪个大类由仓库 README 摘要里的 `category` 字段决定，映射表在生成器 `build_site.py` 的 `BIG_CATS`。

## 本地预览

```bash
cd todayaiku-site
python3 -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/
```

或者直接双击 `index.html`（相对链接，离线可看）。自检脚本在生成器目录：`python3 check_site.py`（查内部链接、仓库名是否与 GitHub 实时列表一致、有没有图片/JS、页数是否等于实时仓库数）。

## 发布步骤（等 yeye 核准后再做）

1. 在 GitHub 建公开仓库 `AlibabaDamo888/todayaiku-site`（Initialize 选项都不要勾）。
2. 在本目录 `git init -b main`，`git add -A`，`git commit`，`git remote add origin https://github.com/AlibabaDamo888/todayaiku-site.git`，`git push -u origin main`。
3. 仓库 **Settings → Pages → Build and deployment**：Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，Save。
4. 等 1–2 分钟，Pages 页面会显示 `Your site is live at https://todayaiku.cn/`（CNAME 文件会被自动读取为 Custom domain）。
5. **Settings → Pages → Custom domain** 里确认是 `todayaiku.cn`，DNS 检查通过后勾上 **Enforce HTTPS**（GitHub 自动签发证书，可能要几分钟到几小时）。

## 阿里云 DNS 怎么填（云解析 DNS → 域名 todayaiku.cn → 添加记录）

| 记录类型 | 主机记录 | 解析请求来源 | 记录值 | TTL |
| --- | --- | --- | --- | --- |
| A | `@` | 默认 | `185.199.108.153` | 600 秒（10 分钟） |
| A | `@` | 默认 | `185.199.109.153` | 600 秒 |
| A | `@` | 默认 | `185.199.110.153` | 600 秒 |
| A | `@` | 默认 | `185.199.111.153` | 600 秒 |
| CNAME | `www` | 默认 | `AlibabaDamo888.github.io` | 600 秒 |

- 根域（`@`）用 **A 记录**指向上面四个 IP（GitHub Pages 官方地址），四条都要加，不要只加一条；根域**不能**用 CNAME（会和其他记录冲突，阿里云也不让）。
- `www` 用 **CNAME** 指向 `AlibabaDamo888.github.io`（末尾没有 `/`，不加 `todayaiku-site`，也不带 `www`）。
- 如果之前有旧的 A / CNAME / AAAA 记录指向别处（如停放页），先删掉；不要加 AAAA 记录。
- 生效后可用 `dig todayaiku.cn +short` 看到那四个 IP，`dig www.todayaiku.cn +short` 看到 `AlibabaDamo888.github.io.`。
- 域名实名认证通过之前，解析不会生效，这是阿里云侧的规则。

## 以后加了新一批技能怎么更新

生成器在 `/home/user/workspace/todayaiku-site-build/`（不在本仓库里）：

```bash
cd /home/user/workspace/todayaiku-site-build
python3 fetch_live.py     # 用 GitHub API 重新拉实时的 today-* 仓库列表与 README
python3 build_site.py     # 重新生成 ../todayaiku-site/
python3 check_site.py     # 自检：内部链接、仓库名核对、无图无 JS
```

第六批推送上线后，还需要把新仓库补进索引仓 `today-user-skills/README.md` 的分批表（生成器按那里取批次和一句话）；没在表里的仓库生成时会直接报错停下，不会悄悄漏掉。如果新技能的 `category` 是映射表里没有的值，生成器同样会报错停下，这时在 `BIG_CATS` 里把它归到某个大类再重跑。若只是仓库的 `what` / `use_when` 变了，重跑上面两句就会同步。

## 内容规则

- 每个技能页正文开头两行：**这是什么**（来自仓库 README 的 `what`）和 **什么时候用**（`use_when` 合并为一行）；有 `not_for` 时跟一行不适用。
- 之后是 GitHub 仓库链接、所属大类链接、批次标签（纯文字）、安装命令、输入/输出、运行环境、常见说法、来源与许可证、README / SKILL.md 链接。
- 链接里的仓库名与 GitHub API 实时返回的 `today-*` 仓库一一对应（check_site.py 会核对）。
