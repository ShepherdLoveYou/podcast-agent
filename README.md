# 思考者 ThINKer · 播客制作流水线

播客《思考者 ThINKer》的制作流水线：**NotebookLM 生成音频，GitHub Actions 自动整理、开 PR 并发布**。一档拒绝技术神话、用商业逻辑的第一性原理拆解 AI 浪潮与投资本质的节目。

## 收听

- 节目主页：<https://shepherdloveyou.github.io/podcast-agent/>
- RSS feed：<https://shepherdloveyou.github.io/podcast-agent/feed.xml>
- 仓库：<https://github.com/ShepherdLoveYou/podcast-agent>

`show.toml` 里的 `site_url` 是站点地址，feed 里的音频链接和节目链接都由它拼出。

## 工作流怎么跑

整条链路是 **表单 → NotebookLM → PR（人工过目）→ GitHub Pages**，生成和发布分成两条工作流，互不干扰。

### `new-episode.yml` —— 生成一期

手动 `workflow_dispatch` 触发，表单可填：

| 输入 | 含义 |
|---|---|
| `sources` | 来源链接，2–3 个，空格分隔（可留空，配合 `notebook` 重跑） |
| `focus` | 本期着重讲什么（可留空） |
| `format` | `deep-dive`（默认）/ `brief` / `critique` / `debate` |
| `length` | `default`（默认）/ `short` |
| `notebook` | 已有笔记本 ID：不重新生成，只重新下载并写发布信息 |

- `concurrency` 限定同时只跑一期（`cancel-in-progress: false`），避免抢同一份 NotebookLM 配额。
- `generate` 任务跑在 `notebooklm` environment：Python 3.13 + `uv sync --frozen --no-dev`，从 secret `NOTEBOOKLM_MASTER_TOKEN_JSON` 恢复登录；来源链接和 token 都会被登记为公开日志的打码值，表单输入从事件文件读取而不是环境变量。
- `scripts/generate_episode.py` 先查音频配额，建笔记本、加来源，按 `show.toml` 的 `house_style` 生成本期音频，下载到 `out/episode.m4a`；再把成品音频加回笔记本，让 NotebookLM 按**实际成品**写标题、简介、要点、免责声明和质检备注，输出 `out/meta.json`、`out/notes.json`、`out/transcript.txt`。
- 产物作为 `episode-draft` artifact 上传（保留 14 天）。
- `propose` 任务不接触 NotebookLM 凭据：下载 artifact，装 ffmpeg，用 `scripts/package_episode.py` 把 m4a 转成 96 kbps MP3（`-16 LUFS` 响度归一），生成 `episodes/NNN/` 和 PR 正文，然后推 `episode/NNN-<run id>` 分支并开 PR。**合并 PR 才会发布**；合并前可以直接改 `notes.md` 里的标题和简介。

### `publish.yml` —— 发布站点与 feed

`main` 分支上 `episodes/**`、`show.toml`、`cover.jpg`、`console/**`、`web/**`、`scripts/build_site.py` 或该工作流自身变化时触发，也支持手动触发。

- Python 3.13 + Node 22 环境下运行 `scripts/build_site.py`，从 `episodes/` 生成 `feed.xml`、带内嵌播放器的首页、音频目录和封面。
- 策划台（`console/index.html`，Gemini 驱动的选题/生成入口）含 API key，只在设置了 `GEMINI_API_KEY` 时生成，并且**只发布用 `staticrypt` 加密后的版本**；`SITE_PASSWORD` 缺失就不发布策划台，其余照常。发布前会解密自检，确认和原页面逐字节一致。
- 通过 `actions/upload-pages-artifact` + `actions/deploy-pages` 部署到 GitHub Pages。

需要的 secrets：`NOTEBOOKLM_MASTER_TOKEN_JSON`（生成）、`GEMINI_API_KEY`（策划台，可选）、`SITE_PASSWORD`（策划台加密，可选）。

## 节目列表

标题取自各期 `episodes/NNN/notes.md`，发布日期取自 `meta.json`；完整列表与音频以 feed / 节目主页为准。

| 期数 | 标题 | 日期 | 收听 |
|---|---|---|---|
| 001 | 从AI制药到转行写代码，打工人的出路到底在哪？ | 2026-10-10 | [打开](https://shepherdloveyou.github.io/podcast-agent/#001) |
| 002 | 硬核大学与职业生存指南：抛弃理想主义，用现实视角赢在职场 | 2026-10-10 | [打开](https://shepherdloveyou.github.io/podcast-agent/#002) |
| 003 | 当经济不再高速增长：普通人的钱去哪了，又该如何保护资产？ | 2026-10-10 | [打开](https://shepherdloveyou.github.io/podcast-agent/#003) |
| 004 | 当高学历撞上老龄化：为什么蓝领变高薪、盲目鸡娃正在失效？ | 2026-10-11 | [打开](https://shepherdloveyou.github.io/podcast-agent/#004) |
| 005 | 普通人的投资理财指南：避开常见误区与科学资产配置 | 2026-10-12 | [打开](https://shepherdloveyou.github.io/podcast-agent/#005) |
| 006 | 毕业几年觉得自己卡住了：是怎么走到这一步的，现在还来得及吗？ | 2026-10-13 | [打开](https://shepherdloveyou.github.io/podcast-agent/#006) |

## 技术栈

- **Python 3.13** + **uv**（`pyproject.toml` / `uv.lock`），唯一运行时依赖是 `notebooklm-py[headless]`
- **NotebookLM**：建笔记本、加来源、生成音频、写发布信息、自动转写与质检
- **ffmpeg / ffprobe**：m4a → MP3 转码、`-16 LUFS` 响度归一、时长探测
- **GitHub Actions**：两阶段生成 + PR、Pages 构建与部署
- **GitHub Pages**：静态站点 + RSS 2.0 / iTunes 兼容 feed
- **staticrypt**（Node 22 / npx）：策划台口令加密与「记住这台设备 30 天」
- **前端**：原生 HTML/CSS（`web/carbon.css`，Carbon 风格），无前端构建步骤

## 目录结构

```
.
├── .github/workflows/
│   ├── new-episode.yml       # 生成音频 + 整理成一期 + 开 PR
│   └── publish.yml           # 生成 feed/站点 + 加密策划台 + 部署 Pages
├── scripts/
│   ├── generate_episode.py   # NotebookLM 生成、下载、写发布信息
│   ├── package_episode.py    # ffmpeg 转码、写 episodes/NNN、生成 PR 正文
│   └── build_site.py         # 生成 feed.xml、index.html、音频与封面
├── episodes/NNN/             # audio.mp3 / notes.md / meta.json / transcript.txt
├── console/index.html        # 策划台模板（含占位符，构建时注入配置）
├── web/carbon.css            # 站点与策划台共用的样式
├── show.toml                 # 节目元信息、站点地址、节目风格
├── cover.jpg                 # 节目封面
├── pyproject.toml / uv.lock
```

## 本地重建站点

只需要 Python 3.13 和 uv，不需要任何密钥：

```bash
uv sync --frozen --no-dev
python scripts/build_site.py _site
```

生成结果是 `_site/index.html`、`_site/feed.xml`、`_site/cover.jpg` 和 `_site/audio/`。生成新一期需要已登录的 NotebookLM 账号和来源链接，日常请走 `new-episode` 工作流的表单。

## License

MIT，见 [LICENSE](LICENSE)。