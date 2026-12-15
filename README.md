# Movie Glacier

macOS / Windows 本地影视库：扫描电影与剧集，以动态海报卡片浏览收藏，查看中英文资料和评分，并使用本机播放器播放原文件。

A macOS and Windows desktop library for local movies and series. Browse animated poster cards, explore bilingual metadata and ratings, and play original files with your preferred player.

[下载 / Download](https://github.com/Glacier95/movie-glacier/releases/latest) · [问题反馈 / Issues](https://github.com/Glacier95/movie-glacier/issues) · [MIT License](LICENSE)

## 主要功能 · Features

- **影视整理 / Library management**：多目录扫描、电影与剧集识别、蓝光目录及同片多版本。Scan multiple folders, recognize movies and episodes, and manage Blu-ray folders and alternate versions.
- **海报浏览 / Poster browsing**：搜索、筛选、排序、收藏和资料手动修正。Search, filter, sort, save favorites, and correct metadata.
- **资料与评分 / Metadata and ratings**：支持 TMDB、OMDb、豆瓣资料及 IMDb／豆瓣评分。Supports metadata from TMDB, OMDb, and Douban, with IMDb and Douban ratings.
- **双榜单 / Top 250 charts**：豆瓣与 IMDb Top 250 独立筛选、详情排名及片库统计；更新库时每七天刷新，刷新全部资料可强制更新，访问失败保留完整缓存。Filter by Douban and IMDb Top 250, view ranks and collection counts. Charts refresh weekly during library updates or on a full metadata refresh; failed requests preserve the last complete chart.
- **片库概览 / Collection overview**：交互图表展示类型、年代、地区、评分与演职员统计。Explore genres, years, regions, ratings, and director/cast statistics through interactive charts.
- **界面与播放 / Appearance and playback**：海报连续展开、轻微倾斜与按压回弹，支持系统减少动态效果；中英文界面及可调毛玻璃，面板默认模糊 3px、不透明度 30%，保留已有设置。Shared poster transitions, subtle tilt and press feedback, system reduced-motion support, bilingual UI and adjustable glass surfaces. New libraries use a 3px panel blur and 30% panel opacity; existing saved appearance settings are preserved.
- **Mac 适配 / macOS support**：原生窗口按钮及菜单、Dock 重开、⌘F 搜索、⌘, 设置、⌘1/2/3 切换视图；自动识别 IINA / VLC，可选其他 `.app` 或系统默认播放器。Native window controls and menus, Dock reopening, standard shortcuts, and IINA / VLC / default-player support.

## 界面预览 · Screenshots

**海报片库 / Poster library** — 浏览、搜索和收藏本地影视。Browse, search, and favorite your local collection.

![海报片库 / Poster library](pictures/1.png)

**片库概览 / Collection overview** — 通过交互图表查看片库统计。Explore collection statistics through interactive charts.

![片库概览 / Collection overview](pictures/2.png)

## 快速开始 · Quick start

1. Windows 可从 [Releases](https://github.com/Glacier95/movie-glacier/releases/latest) 安装现有版本，并另行安装 PotPlayer。Mac 版本可按下方命令本地构建，打开 `release/` 中的 DMG 并拖入 Applications。Windows: install the existing release and PotPlayer. macOS: build locally using the commands below, open the DMG in `release/`, and drag the app to Applications.
2. 首次启动时选择媒体目录、确认播放器路径，填写自己的 OMDb API Key 或 TMDB 读取令牌。Choose media folders, confirm the player path, and enter your own OMDb API key or TMDB read access token.
3. 完成初次扫描后即可浏览；添加新文件后点击“更新库”。界面语言可在设置中切换。Browse after the initial scan; click “Update library” when new files arrive. Change the interface language in Settings.

凭据申请：[TMDB](https://www.themoviedb.org/settings/api) · [OMDb](https://www.omdbapi.com/apikey.aspx)。豆瓣遇到验证时，可在应用内打开官方网页完成验证并重试。

Get credentials from TMDB or OMDb using the links above. If Douban requests verification, complete it on the official page opened within the app, then retry.

## 版本更新 · Version history

根据开发记录整理，每个版本仅概括主要变化。早期版本为本地迭代记录。

Summarized from development records, with the main changes for each version. Earlier entries describe local development builds.

| 版本 / Version | 更新概括 | Summary |
| --- | --- | --- |
| **1.0.7** | 电影中文名优先使用豆瓣标注的大陆译名，其次使用豆瓣条目主标题；升级后更新库会补查已有电影，并保留手动片名。 | Prefer the mainland Chinese title listed by Douban, then the Douban subject title. Library updates recheck existing movies after upgrading and preserve manual titles. |
| **1.0.6** | 修复《浪潮》（2008）继续抓取失败：实际搜索原文别名 Die Welle，并按已核实的 IMDb 身份获取资料；更新库修复已有自动条目，保留手动编辑；增加搜索缺失及打包应用回归。 | Fix continued recognition failures for The Wave (2008): search original-title aliases such as Die Welle and retrieve metadata through verified IMDb identities. Repair existing automatic entries on library updates, preserve manual edits, and cover missing search results in unit and packaged-app tests. |
| **1.0.5** | 抓取失败及待处理日志可直接忽略资源，使用统一毛玻璃确认框；默认优先 OMDb，失败后回退 TMDB；修复电影版本词、别名、错误年份及《鸟人》《困在时间里的父亲》识别，更新库时修正自动条目；面板默认 3px／30%。 | Ignore failed or pending titles from scrape logs with an in-app glass confirmation; prefer OMDb with TMDB fallback; repair edition tags, movie aliases, release-year errors, Birdman and The Father, including existing automatic entries on library updates; default panels to 3px blur and 30% opacity. |
| **1.0.4** | 保存单条资料时取消全库扫描。数据库写入先刷盘，定期保留本地备份，启动时可从完整副本恢复并留存损坏文件。 | Saving one edit no longer scans the library. Flush database writes to disk, keep local snapshots, and recover from a valid copy while preserving the damaged file. |
| **1.0.3** | 通用修复系列电影中文简称重复：按 IMDb 编号查询、缓存独立中文片名，缺少本地区译名时使用已核实的分部编号区分；完整副标题与手动中文名保留，已有电影升级后排队补全，覆盖《碟中谍》等系列。 | Resolve franchise abbreviations through exact IMDb-linked Chinese titles, using verified series ordinals when a regional translation is missing. Cache translations, retain full subtitles and manual titles, and queue existing movies for enrichment, with Mission: Impossible regression coverage. |
| **1.0.2** | 区分《指环王》三部曲的完整中文片名，修复系列标题提取与已有重复简称；默认优先使用 OMDb 海报，更新已有海报时保留下载失败的缓存。 | Distinguish the Lord of the Rings trilogy's full Chinese titles, preserve localized sequel names and repair existing franchise abbreviations; prefer OMDb posters and retain cached artwork when downloads fail. |
| **1.0.1** | 修复同一片名字段中拼接的简繁重复名称；离线清理已有片库并在新抓取、保存时去重，保留不同译名和英文名。 | Remove concatenated Simplified/Traditional duplicates within a title; clean existing libraries offline and normalize newly fetched or saved titles while retaining distinct aliases and English names. |
| **1.0.0** | 正式迈入 1.0：避免简繁中文片名重复显示；通过中文别名、连写季名和分季校验补抓后续季评分，更新库时重试缺失的分季评分。 | First 1.0 release: avoid duplicate Chinese titles across script variants; discover localized season aliases, validate season pages and retry missing season ratings on library updates. |
| **0.7.3** | 修复重复年份导致的剧集片名识别；将《请回答1988》20 集正片与 SP 特别篇归入同一剧集，并修复已有错误条目。 | Fix episode titles containing repeated release years; group all 20 Reply 1988 episodes and its SP special under one series and repair existing misclassified entries. |
| **0.7.2** | 剧集详情按季展示评分；恢复经典导航并精简页标题；修复《请回答1988》导演剪辑版目录识别。 | Show per-season ratings, restore classic navigation and simplify page headings, and recognize bilingual Reply 1988 director's-cut folders. |
| **0.7.1** | 自动修复并归并旧剧集条目，完善英文剧名的豆瓣分季匹配、历史失败重试和 OMDb 配额提示。 | Repair and merge legacy series entries, improve localized season matching and historical retries, and pause OMDb when its quota is exhausted. |
| **0.7.0（本地开发版）** | 新增 Mac 构建与原生操作，完善卡片连续动效；修复资料源故障互相阻断、相邻年份抢先匹配、Finder 隐藏文件入库及海报缓存丢失。 | Local development build: macOS packaging and native interactions, shared card transitions, isolated provider failures, safer year matching, Finder sidecar filtering and preserved artwork. |
| **0.6.9** | 修复 AKA 与中英文片名匹配，豆瓣可回填 IMDb 编号并自动重试英文资料。 | Fix AKA and bilingual title matching; recover IMDb IDs from Douban and retry English metadata automatically. |
| **0.6.8** | 新增 IMDb Top 250 筛选、排名与统计，更新默认玻璃及海报效果。 | Add IMDb Top 250 filters, ranks and statistics; refresh default glass and poster effects. |
| **0.6.7** | 演职员榜单改为 Top 10，修复明细展开收起导致页面变长。 | Top 10 director/cast rankings; fix layout growth when toggling details. |
| **0.6.6** | 返回片库恢复浏览位置，增加细分评分区间与统计摘要。 | Restore browsing position; add finer rating bins and summary statistics. |
| **0.6.5** | 修复数字片名、季集与年份匹配，完善重扫纠错和 NFO 读取。 | Improve numeric titles, episode/year matching, rescan repairs, and NFO handling. |
| **0.6.4** | 增加类型弦图、地区关系气泡图与演员排行，完善统计布局。 | Add genre chords, region relationship bubbles, and cast rankings; refine chart layout. |
| **0.6.3** | 扩展面板与海报背景外观设置，增加导演排行。 | Expand panel/background appearance controls and add director rankings. |
| **0.6.2** | 海报墙支持模糊、不透明度、速度和饱和度调节。 | Add poster-wall blur, opacity, speed, and saturation controls. |
| **0.6.1** | 调整统计图表和毛玻璃效果，修复海报墙滚动闪烁。 | Refine charts and glass styling; fix poster-wall scrolling flicker. |
| **0.6.0** | 新增交互式 Overview 与动态海报墙，调整操作入口和版本显示。 | Introduce interactive Overview and an animated poster wall; reorganize controls and show the version. |
| **0.5.0** | 数据迁至安装目录，完善升级与卸载，增加中英文切换。 | Move app data beside the installation, improve upgrades/uninstall, and add language switching. |
| **0.4.2** | 详情显示源名称与大小，增加背景模糊设置，完善蓝光目录大小统计。 | Show source names/sizes, add background blur control, and improve Blu-ray folder sizing. |
| **0.4.1** | 修复后台窗口退出，启动直接恢复片库，减少持续动画。 | Fix exit behavior with background windows, restore the library on startup, and reduce continuous animation. |
| **0.4.0** | 增加 IMDb 到豆瓣的编号匹配，精简抓取日志，加入海报色彩背景。 | Add IMDb-to-Douban ID matching, simplify scrape logs, and introduce poster-based backgrounds. |
| **0.3.6** | 补充并保存中文资料，调整双语展示，增加字幕搜索入口。 | Store Chinese metadata, refine bilingual presentation, and add subtitle search. |
| **0.3.5** | 改进豆瓣搜索与评分匹配，增加请求间隔和失败重试。 | Improve Douban lookup/rating matching, request pacing, and retries. |
| **0.3.4** | 更新提示支持关闭，排序改为支持键盘操作的深色菜单。 | Make update notices dismissible and add a keyboard-accessible dark sorting menu. |
| **0.3.3** | 增加搜索清空、资源定位及单片重抓，优化标题和详情展示。 | Add search clearing, file location, and per-title refresh; refine titles and details. |
| **0.3.2** | 增加 OMDb 自动回退，改善影片匹配、海报下载及错误提示。 | Add automatic OMDb fallback and improve matching, artwork downloads, and errors. |
| **0.3.1** | 增加凭据状态、代理设置、连接测试和逐条抓取日志。 | Add credential status, proxy settings, connection checks, and per-title scrape logs. |
| **0.3.0** | 支持多目录与收藏，完善界面过渡和减少动态效果。 | Add multiple folders and favorites; refine transitions and reduced-motion support. |
| **0.2.0** | 精简安装包，增加首次配置、资料编辑、演职员搜索与全屏。 | Reduce installer size; add onboarding, metadata editing, people search, and fullscreen. |
| **0.1.0** | 首版：本地扫描、海报浏览、电影／剧集详情、评分筛选和播放器调用。 | Initial build: local scanning, poster browsing, movie/series details, rating filters, and player integration. |

## 数据与构建 · Data and build

媒体目录只读。Mac 安装版的数据保存在 `~/Library/Application Support/Movie Glacier`，不写入 `.app` 包；Windows 安装版和开发模式仍使用安装目录或项目目录下的 `user-data`。更新保留数据，备份前先退出应用。

Media folders are read-only. Packaged macOS builds store data in `~/Library/Application Support/Movie Glacier`, outside the app bundle. Windows and development builds retain `user-data` beside the installation or in the project. Updates preserve data. Quit before making a backup.

构建环境 / Build requirements：macOS 或 Windows、Node.js 24、pnpm 11。

Mac 构建默认使用当前机器架构，另提供 Intel 构建命令。Mac 包使用 ad-hoc 签名，未做 Apple 公证。

Mac builds default to the host architecture; an explicit Intel build is also available. Packaging runs in a temporary local folder to avoid iCloud/Finder attributes interfering with signing, then copies the DMG, ZIP and SHA256SUMS.txt into `release/`. Mac builds use ad-hoc signing and are not Apple-notarized.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm start

# Unit tests and isolated native-app checks
pnpm test
pnpm test:smoke
pnpm test:desktop
pnpm test:metadata

# Build on macOS (Apple Silicon or Intel host)
pnpm dist:mac
# Cross-build an Intel Mac installer on macOS
pnpm dist:mac:intel
# Build the Windows installer on Windows
pnpm dist
```

`test:desktop` uses 80 synthetic entries and locally generated fictional artwork. It checks shared poster transitions, scroll and focus restoration, keyboard shortcuts, modal focus, narrow layouts, reduced motion and macOS window reopening. `test:metadata` uses deterministic provider substitutes to check that verification and network failures leave other providers running; it does not verify live provider availability. All test data stays under ignored `.cache/` directories.

## 自动构建与发布 · GitHub Actions

[Build and release](https://github.com/Glacier95/movie-glacier/actions/workflows/release.yml) 在面向 `main` 的 PR、`main` 更新及手动运行时执行构建、单元测试与打包。三个平台分别上传 Actions 构建产物，保留 7 天。PR 只验证构建；合并到 `main` 后，如果应用版本尚未发布，就自动创建版本标签和 Release。

The workflow builds, tests and packages pull requests targeting `main`, updates to `main`, and manual runs. Each platform uploads an Actions artifact retained for seven days. Pull requests only validate builds. After merging to `main`, an unpublished application version automatically receives a version tag and a GitHub Release.

| 平台 / Platform | 发布文件 / Release files |
| --- | --- |
| Windows x64 | `Movie.Glacier.Setup.<version>.exe` |
| Mac Apple Silicon | `Movie.Glacier-<version>-mac-arm64.dmg`, `.zip` |
| Mac Intel | `Movie.Glacier-<version>-mac-x64.dmg`, `.zip` |
| 校验 / Verification | Available blockmaps and one combined `SHA256SUMS.txt` |

发布时，只需更新 `package.json` 的版本和中英文更新历史，然后合并到 `main`。例如版本 `0.7.0` 会自动生成标签 `v0.7.0`，无需手动打标签。三个平台都成功后，工作流检查安装包完整性、生成统一校验文件并发布 GitHub Release。同版本的后续提交只构建，不覆盖已发布安装包；下次发布应先升级版本号，例如 `0.7.1`。首次上传完成前保持草稿，失败后可重新运行原工作流。无需添加个人访问令牌，发布任务使用仓库自带的 `GITHUB_TOKEN`。

To release, update the version in `package.json` and the bilingual changelog, then merge to `main`. Version `0.7.0`, for example, automatically creates tag `v0.7.0` at the exact built commit. All three builds must pass before publication. The workflow validates the complete installer set, generates combined checksums and publishes the Release after its uploads finish. Later commits with the same version never replace published assets; increment the version for the next release. Failed runs can be retried to complete their draft. For an unpublished version, an existing tag pointing to a different commit is rejected. The publish job uses the built-in `GITHUB_TOKEN`; no personal access token is required. Prerelease versions are marked as prereleases.

手动运行时，选择 `main` 也会检查并发布尚未发布的版本；选择其他分支只生成构建产物。主分支正在执行的发布不会因新提交而中途取消。

A manual run on `main` also publishes an unpublished version; manual runs on other branches only produce build artifacts. A new push does not cancel a main-branch upload in progress.

CI checks do not replace native UI acceptance or live metadata-provider checks. macOS packages remain ad-hoc signed without Apple notarization.

## 开源与第三方服务 · License and third-party services

源码采用 [MIT 许可证](LICENSE)，第三方依赖保留各自许可证。影视文件、用户片库、API 密钥和网页会话不随项目分发；外部资料及服务遵循相应提供方的条款与授权。

Source code is licensed under MIT; dependencies retain their own licenses. Media files, user libraries, API keys, and browser sessions are not distributed with the project. External metadata and services remain subject to their providers' terms and permissions.
