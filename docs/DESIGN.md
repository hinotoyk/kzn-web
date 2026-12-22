# 絆 · 设计文档（DESIGN）

> 本文件是项目**唯一的架构与约定文档**：项目定位 / 当前状态 / 前端架构 / 编码约定 / 数据管线 / 数据契约 / 编辑台 / Git 协作 / 遗留 / 决策时间线 / UI 规格索引。
> 其余文档的分工：`README.md` = 怎么跑、怎么换站、维护排障；`AGENTS.md` = 硬规则清单（禁止事项与判据）；`docs/SCHEMA.md` = 数据产物字段契约；`docs/README.md` = 文档索引。
>
> **历史归档**：本文件合并自原 `docs/HANDOFF.md`（架构与决策）、`docs/UI优化记录.md`（UI 规格与编码约定）、`docs/开源化改造清单.md`（开源化改造记录）三份文档（2026-11-12）。UI 条目正文已归档：`git show 7e48d69:docs/UI优化记录.md`；本文只保留**按页面的 § 索引**与**仍然生效的约定**。

---

## 0. 项目一句话

**絆 · 绊崽档案**：单一种马产驹的个人查阅/检索静态站（当前收录 **キズナ**（高情厚意 / Kizuna，netkeiba `2010105827`）产驹 1221 匹，生年 2017~2025），GitHub Pages 部署，`dist/` 自包含数据副本。`config/` 五个 JSON 即站点身份的全部旋钮。

**与母版仓的关系**：本站是「种马应援站」模板仓 `yunji-web`（云迹）的分支。代码（`front/` `scripts/` `run_update.py` 等）随母版同步，**品牌 / 数据 / `config/` 各自维护**；2026-11-13 完成一次全量对齐（站点身份全配置化、页面能力表、entries 出走马表、视频回放、编辑页门禁、抓取健壮性收口）。同步清单见本文件 §12。

## 1. 当前状态

| 维度 | 状态 |
|---|---|
| 数据规模 | `data/basic.json` 建档 **1221 匹**（生年 2017~2025，id 1~1221）；血统 1221/1221；成绩 1213 个 `races/{id}.json`；回放映射未启用（`video-sources.mid` 为空） |
| 前端页面 | **9 个功能页**：profile / races / stats / leaderboard / datechart / entries / timeline / pedigree（profile 内嵌）+ 编辑台 4 页（edit / edit-table / edit-timeline / edit-drafts，PAT 解锁，mb 不开放） |
| 可挂载 | 页面能力由 `config/features.json` 控制（关闭 = 侧栏入口消失 + 直连显示「本站未启用」，页面仍构建） |
| 构建 | `front/` `npm run build` → 根 `dist/`（含 `dist/data/` 副本 + races 压缩包 + 字体子集 + `site-config.js` 注入） |
| 数据更新 | `python run_update.py <策略>`（10 种）；4 条 Actions：`deploy` / `update-data`（每日 `--ci`）/ `update-day` / `status` |
| 部署 | push main → `deploy.yml` 构建并发布仓库根，入口 `/dist/index.html` |
| 一致性门禁 | `--check` + 6 个断言脚本（verify_result / verify_drill / verify_stats / verify_datechart / verify_sire_wins / verify_caps），全绿才算完 |

## 2. 目录结构

```
├── config/        # sire.json（种马+站点身份+跨站+文案）· features.json（页面能力表）
│                  # friend-links.json（友链）· video-sources.json（B 站源）· grade-table.json（格级单源）
├── data/          # 全部数据产物 + 4 张人工表 + photos/
├── docs/          # 人工文档（索引 docs/README.md；本文件为架构与约定的唯一出处）
├── scripts/       # Python 管线：core 中立层 / basic / races / timeline / datechart / stats / status / video
├── front/         # 前端源码：index.html 外壳 + pages/ 功能页 + public/ 共享 JS + scripts/ 构建期工具
├── dist/          # 构建产物（gitignore，CI 现场构建）
├── run_update.py  # 数据更新统一入口          run_full_test.py # 从 0 全量自测（= --init 载体）
└── AGENTS.md / README.md / LICENSE / NOTICE
```

## 3. 前端架构（已定稿，勿回退）

| 项 | 决策 |
|---|---|
| **构建** | **Vite 8 多页**（`front/` 源 → `dist/`，Rolldown 内核），`base:'./'` 可部署任意子目录；**入口清单由 `front/pages/*.html` 目录派生**（删页面文件不会炸 build） |
| **样式** | **Tailwind v4 编译期**（`@tailwindcss/postcss`）：utility 为主，共享组件类在 `pages/theme.css` 用 `@utility` + `@apply`（元素限定规则留在 `@layer components`）；禁止散落原生 CSS / CDN 运行时 Tailwind |
| **主题 token** | `pages/theme.css` 的 `@theme` 块（CSS-first，`--color-*` / `--spacing-*` / `--font-sans` / `--radius`）：primary 青绿 `#0aa7a0`、shadcn Neutral 灰阶、Noto Sans SC + Geist；不写死 hex（指定色块除外） |
| **JS 动态类** | 拼接的 Tailwind 类必须有字面量被 v4 自动内容扫描拾取（`@utility` 按候选输出）；`.yj-g*` 这类 JS 拼类名必须放 `@layer` 之外（未分层 CSS 原样透传，不会被裁） |
| **共享 JS** | 放 `front/public/`，Vite 原样拷到 `dist/` 根，页面 `../xxx.js` 引用；**版本戳由构建期插件自动打内容哈希**，页面源码禁止手写 `?v=` |
| **数据路径** | 一律 `YJ_DATA.url()`（`public/data-config.js` 唯一映射点，`prefix:'..'`）；改数据目录只改该文件 |
| **数据缓存** | 一律走 `public/yj-cache.js`（`YJ.cache.fetch(name[,opts])`）：注册表按产物给 TTL（默认 12h，10min 新鲜期 0 请求 + SWR）；桶名带站点前缀（`site.id`），**删被引用的数据文件必须同轮 bump 桶版本** |
| **比赛数据** | 构建期打成 `dist/data/races-bundle.json`（替换式，1 请求替代 276 小文件）；编解码单一出处 `public/race-bundle.js` |
| **字体** | 构建期按需子集（1 个 woff2 + 1 条 @font-face），fail-soft：CI 无 python/fontTools 时沿用已提交产物 |
| **响应式** | 单断点 768px（`max-md:`）；JS 统一 `public/device.js`（matchMedia，可实时重渲染） |
| **跨页联动** | `public/bus.js`：postMessage + **sessionStorage**（按标签页隔离）共享选中马 |
| **i18n** | 日文字段/枚举 → 中文走 `public/i18n.js`（`YJ.i18n.t/e/g`），**不改后端 JSON** |
| **站点身份** | 全部来自 `config/`（编辑仓库 / 统计 / 友链 / 跨站地址 / 生年 / 文案 / 能力表），页面里不写死；空值 = 合法关闭态 |
| **编辑门禁** | 编辑页引 `yj-edit-gate.js`（PAT 门禁）、只读页引 `yj-cap.js`（能力空态）；两者都是**可见性门禁，不是安全边界** |

**数据语义色（全站一致）**：1着/胜=`primary`、2着=`chart-2`、3着=`chart-3`、未完走（中止/取消/除外/失格）=`destructive`、重赏徽章（GI/GII/GIII/L/OP）用 `primary`/`chart-*` 分级。着顺浅色三件套：JS 侧 `race-rows.js` 的 `PLACE_BG`、CSS 侧 `theme.css` 的 `.yj-nkm*`，**改色必须同步**。

## 4. 前端编码约定（§48 定稿，必须遵守）

1. **公共工具单一出处**：`public/yj-util.js`（`YJ.util.*`），页面只写薄别名，禁止复制函数体。
2. **业务语义组件单一出处**：比赛行 / 徽章 / 格式化（`gradeBadge/placeBadge/ninki*/G/GLABEL/weightOf/venueR…`）一律复用 `public/race-rows.js`，禁止本地重写映射表或徽章 HTML。
3. **数据语义色单一出处**：见 §3 末尾「着顺浅色三件套」。
4. **组件样式进 theme.css**：≥3 页共用或全站统一的样式 → `@utility` + `@apply`（元素限定规则留在 `@layer components`）；但**类名靠 JS 动态拼接、content 里没有字面量的类必须放 @layer 之外**。
5. **收录门槛**：抽离前先 grep —— **全站统一语义或 ≥3 处使用**才收口；仅 2 处且行为有分叉的不动（反例：`#page.embed`）。
6. **零影响红线**：复用收口只做等值搬移 / 纯删除；改完必跑 `npm run build` 并核对 dist（新类在、旧类无、`dist/data/basic.json` 存在）。
7. **改完必须构建验证**：每次改样式/类名后 build，再去 `dist/assets/theme-*.css` 搜类名确认真编译进去（编译期框架最大的坑：改了类没编译 → 页面无变化）。快速迭代可 `COPY_DATA=skip npm run build`。

**冒烟断言红线（做子项目 / 换数据时必看）**：`verify_*.cjs` 里的**具体值**（马名、世代名、年份数、场地、条数、「哪个档为空」）都会在另一份数据上假失败 → 一律改成从产物派生（世代全集 ← `stats.json` 的 `curve` 去重；目标样本 ← 按正则从产物现找；存在性断言 ← 改成「与源数据重算一致」）。

## 5. 数据管线

- **两条管线业务隔离、代码抽离复用**：`scripts/basic/` 与 `scripts/races/` 的业务模块互不 import；共享逻辑下沉中立层 `scripts/core`（常量单源 `constants.py`；两个 `common.py` 只做薄再导出）；风控口径 `DOMAIN_SLEEP`/`STRIP_BASES` 仍由各 `common.py` 持有并以形参注入 `net.bind()`。
- **线性单链**（无跨源来回兜底）：基础 = JBIS 建档 → 血统/nk_id/意味 并发 → netkeiba 详情 → merge；竞赛 = 详情+判变 → 成绩增量（SP 页一次回填 格/条件/調教師/本賞金）→ 台账海外 → merge。
- **缓存 + 合并**：抓取脚本只写 `data/_tmp/{basic,races}/`，merge 时统一写 `basic.json` 并删缓存 → 可并发、无覆盖。
- **风控**：按域限速（0.8~1.2 抖动）+ `data/fetch_log.jsonl` 统一日志（逐行 JSON，入库可追踪，`.gitattributes` merge=union 扛并发 rebase，按 60 天滚动裁剪）。
- **限流的三种面孔**：403 / 400+空体 / **CloudFront 404 存根**（`X-Cache: Error from cloudfront`，196 字节 Apache 页，被限流时连 db 首页都 404）。三者统一按「被拒」处理：退避重试，**连续 3 次即域级熔断**，后续 URL 当场快速失败，不再白打（对已经拒绝我们的主机持续轰炸只会延长封禁）；真 404（netkeiba 自己的 404 页）不重试、不计熔断。
- **限流要留痕，但不拦数据（「红但不拦」）**：熔断事件写进 `fetch_log.jsonl`（`status: "BREAKER"`，跨进程信号），`scripts/run_health.py` 读它 + `races_report.md` 的失败率 + 日志口径的域失败率，命中红线就**退出码 1 把 run 标红** —— 但位置在「提交数据 / 触发部署」**之后**，数据照常落库。判断依据：被限流时抓到的是「半份但正确」的数据，丢掉比留着更亏（次日判变自动补漏抓的马），而「全绿但静默漏抓」比失败更难发现。**下游不再连带被停（2026-12-07 定稿）**：`status` 的 job 条件原为 `workflow_run.conclusion == 'success'`，红一次就当天不跑 —— 而 studbook.jp 对 CI 出口 IP 长期 403，等于每天必红、日频任务永久停摆（2026-12-03~06 实测连停 4 天）。现改为 **`!= 'cancelled'`**（跑完就跑，只排除取消），红只表示「这轮是半份数据」；该任务本身幂等（只覆盖空值），在半份数据上跑一轮远好于静默不跑。今后新增挂在 `workflow_run` 上的下游任务同样别用 `== 'success'` 当门槛。
- **离线脚本零第三方依赖（硬规）**：`core/*` 与 `common.py` 模块顶层禁止 import 第三方包（requests/bs4 只在发请求处惰性导入）——否则 Pages deploy 的 merge 步会在没装 requests 的 runner 上炸。
- **人工值**：`manual_overrides.json`（马字段）/ `timeline_manual.json`（时间线节点）/ `races_manual.json`（比赛配图）——两管线合并收尾都套 `manual.apply_overrides`；**直接改 `basic.json` 会被次日 CI 抹掉**。
- **判变 = 变化 ∪ 缺失**：成绩抓取目标 = 通算成績变化 ∪ 无 races 文件 ∪ 数据缺失，自动补拉。
- **速览层（`速览: "sp"`，与母版 yunji-web 同步）**：netkeiba 马匹成绩页滞后 2~3 天 → `--day` 先用 **SP 结果页**把当天赛果落成「速览记录」，
  它**只进比赛记录列表**（展示 + 列表筛选，行内标「速览」徽章），**不进任何派生**（収得/通算/主勝鞍/时间线/日期图/统计 ——
  `scripts/races/common.for_calc` + `core/artifacts.records_of(calc=True)` 两处显式过滤）。db 版本到达后 `merge_races` 把
  **整条速览记录删掉、换成 db 记录**（DB 拥有全部字段，含只有 SP 页才有的 `コース`），此后才进计算。
  两条硬约束：① **不做字段级混合**（混出来的记录说不清哪个值来自哪张页面，而所有派生都基于逐场记录重算）；
  ② **速览记录不参与去重判重**（否则 db 版本永远进不来，记录会一直挂着标记）。
- **派生必须同轮重算**：改了 `sire.wins` → 重跑 `scripts/timeline/sync_sire_wins.py`；改了格口径 → 重跑 `stats`/`datechart` 派生，否则 verify 报漂移。

## 6. 数据契约

**字段契约与口径的单一出处 = `docs/SCHEMA.md`**（生成脚本文件头只留一行指路）。要点：

- `basic.json`：`{"_meta":{...},"horses":[…]}`，字段模板与列序 = `scripts/core/basic_io.py::BASIC_FIELDS`（31 键）。**前端只读，勿手改**。
- `races/{id}.json`：逐场数组，列序 = `scripts/races/common.py::RACE_RECORD_ORDER`；**結果三态** = 完赛（数字着顺）/ 未完赛（中止·失格，计出走）/ 未出走（取消·除外，不计出走）。
- `timeline.json` / `datechart.json` / `stats.json`：前端预计算产物，内容无变化时跳过写入（避免 `--ci` 每轮空 diff 提交）。
- ⚠ 人工表会随构建进 `dist/data/`，**公网可读**（含 `_note`）→ 备注只写业务理由。

## 7. 编辑台（草稿箱模式）

- **恒为草稿箱模式**：本地编辑服务已删除。改动存浏览器（localStorage / IndexedDB）→「提交到 GitHub」走 GitHub Data API **单原子 commit** → push main 后 CI 构建约 2 分钟生效。
- 4 个页面，侧栏「编辑」分组**仅在 PAT 验证后注入 DOM**；mb 端不开放（窄屏只显示「请在电脑端使用」）。
- 草稿判脏走 `YJ.util.effEqual`（净效果等值）；入口无 `?edit=1` 开关。
- 图片：上传/外链本地化走 `front/public/editor.js`，照片落 `data/photos/`，经人工表钉 `photo` 字段；比赛配图走 `races_manual.json`（race_id → photo，台账场用虚拟键 `@马id@日付`）。
- **统一图片位**（§191，2026-11-13 定稿，与母版 yunji-web 同步）：马匹照片 / 航迹线节点 / 比赛配图三个配图位共用同一套加图交互（`editor.js` 的 `imgFieldHTML` + `bindImgField` document 级 `data-img*` 委托）：瓦片网格 + 「＋ 添加/替换图片」瓦片（直接包 file input）+ **常驻外链输入行**（文本按 slot 存 `state.imgUrl`）；区域 `data-imgdrop` 支持拖拽——本地文件 = 上传，从别的网页拖图 = 抓 `<img src>` 走外链链路；马匹位多图（排序/Ctrl+V/触屏 ‹ ›），另两处单图位（有图后「＋」变「替换」）。链路统一 `imgAddBlob/imgAddFiles/imgAddUrl`：文件 → 浏览器压缩 ≤100KB webp → 草稿 IndexedDB，提交时统一上传定名；外链 → `fetchRemote` 本地化优先 → **HTTP 4xx 不采用**（链接已死，报错保留原值）→ 其余失败（防盗链/CORS）原样存外链兜底；站内 `../data/…` 直接存串。值的形状由各 slot 自持（`imgSlot` 适配器）：horse 数组 / tl 串（`draft:tl:<ref>`）/ race `{mode:"set", item|url}`；替换/删除时旧草稿 blob 顺手清。旧 `uploadOne/uploadQueue/uploadURL/rmUpload/rmSetUrl/tlPhotoUpload` 已并入。航迹线空态 = 三张入口邀请卡（含比赛配图），空态工具条只留「放弃修改」，有节点后入口按钮回归工具条。
- 安全边界：人工表公网可读；`_note`/`_orig` 等 `_` 前缀键不参与套用。

## 8. Git 协作约定

- **commit**：仅在用户明确要求时执行；**push**：2026-11-27 用户特批，允许 AI 执行（原「永远不执行 / 只能由维护者本人操作」作废），仍只在明确要求时推送。
- **git 身份**：仓库级固定 GitHub noreply 邮箱；仓库内不得出现公司邮箱 / 私有 npm 源 / 任何 token；装包走项目级 `front/.npmrc` 的官方 registry。
- `dist/`、`tests/`、`test-logs/`、`data/_tmp/` 在 `.gitignore`；`data/` 是数据仓库模式（直接提交进 git）。

## 9. 已知遗留 / 注意事项

- `nk_id` 为空 **8/1221**（无名马 / 尚未出赛登记），无法抓详情与成绩，档案页降级显示。
- 台账（海外战）**未启用**：`config/sire.json` 的 `ledger.url` 为空 → 无台账来源记录，`--check` 该项对账为空属正常。
- 视频回放**关闭**：`config/video-sources.json` 的 `mid` 为空（无对应 B 站 UP 主）→ 比赛记录无「回放」列、`video-task` 工作流未启用。
- ⚠ `race.netkeiba.com` 对部分出口 IP **整域回 400（空响应）**：SP 富化会失败，新代码只记账不抛错、末尾汇总「SP 富化失败 N 场」（`fetch_races`）；不是解析问题，换网络出口或等 CI 跑。
- 障害重赏 `(JG1)` 阿拉伯数字已归一为 JGI/JGII/JGIII；海外 `(G1)` 归一为 GI。
- 编辑台草稿若与远端完全一致会生成同内容 tree 的空 commit（无害）；防重复未做。
- `tests/` 是探索/候选版区（gitignored），`tests/_trash/` 为淘汰归档（只读）。

## 10. 关键决策时间线（最新为准）

- **视觉/外壳**：青绿 × shadcn Neutral（仅亮色，无暗黑）+ 左侧导航外壳 + iframe 内嵌 + 单断点 768px。
- **信息架构**：倾向统计 / 日期统计（原「日期图」）/ 航迹线（原「时间线」）三页独立；`XXXX年产` → `XXXX年世代`；「下钻」→「跳转」。
- **性能**（2026-09-28）：races 压缩包 + 全站统一缓存控制器；字体 101 片分片 → 构建期按需子集 1 片（2026-09-20）。
- **编辑台**（2026-09-29/30 → 2026-11-01）：草稿箱 + 线上单原子 commit；`?edit=1` 废除，改 PAT 校验解锁（§168）；编辑页整页门禁（§190，2026-11-11）。
- **代码结构**（2026-xx）：取消「两管线互不 import」硬限制 → 「业务隔离、代码抽离复用」；`core/paths.py` 扩展为 `core/constants.py`；新增 `net.bind()` 与 `runtime.install_lazy_http()`。
- **开源化**（2026-11-12）：代码 MIT + 数据独立声明（LICENSE / NOTICE）；站点身份全部进 `config/`（`repo` / `analytics` / `cross_site` / `progeny_years` / 友链），空值 = 关闭；构建期「本站身份」自检；页面能力表（`features.json` + `yj-cap.js`，关闭的能力仍构建以显示空态）；构建入口改目录派生。
- **部署版本指纹探测**（2026-11-23）：解决「线上更新后老访客拿旧数据」（yj-cache 12h SWR 的 304 续期，更新后最长 12h 不可见）。构建期 `deployVersionPlugin`（vite.config.js）写 `dist/version.json = {v: git 短 SHA, ts}`，并向每个入口注入 `<script src="yj-version.js" defer>`；浏览器侧页面加载/切回标签页/每 5 分钟 no-store 探测，v 变化 → `YJ.cache.bust()` → reload（先写回新 v 防循环）；编辑页（edit*.html）不自动刷新，改弹顶部提示条。模块 = `front/public/yj-version.js`（与母版仓 yunji-web 同款，四兄弟站 2026-11-23 统一上线）。

## 11. UI 规格索引（正文归档在 git）

> §N = 原 UI 记录编号。**本站正文仍在本仓**：`docs/UI优化记录.md`（母版仓已归档进 git，本仓保留原文件）。代码注释里的 `§N` 引用按本表定位到页面，正文去该文件查。

| 范围 | 看哪些 § |
|---|---|
| 全局 · 搜索栏 / 字体 / 设备 / 跨页联动 | §3 · §4 · §10 · §12–§14 · §20 · §28–§30 · §36 · §37 · §39 · §42 · §62 · §66 · §72 |
| 基本信息（profile） | §5 · §7 · §8 · §38 · §54/§55 · §94 · §95 · §97 · §98 · §99 · §136 · §137 · §158 · §159 · §160 · §192 · §193 · §195 · §196 · §197 · §198 · §201 · §204 |
| 比赛记录（races） | §9 · §11 · §22 · §25 · §34 · §40 · §46 · §51 · §53 · §56 · §57 · §60 · §61 · §78 · §80 · §100–§102 · §161 · §162 · §164 · §194 · §205 · §206 · §207 · §208 |
| 倾向统计（stats） | §35 · §44 · §47 · §49 · §50 · §64 · §110 · §135 · §144 · §145 · §157 · §211 · §212 · §213 |
| 产驹赏金（leaderboard） | §112 · §114 · §115 · §128–§131 · §181 |
| 日期统计（datechart） | §32 · §33 · §63 · §146 · §165 · §183 |
| 出走马表（entries） | §174 · §184 · §184.1 |
| 航迹线（timeline） | §31 · §45 · §148 · §149 · §166 · §175–§177 · §179 · §182 · §188 · §199 · §200 · §202 · §203 |
| 视频回放 | §185 · §185.1 · §185.2 · §186 · §187 · §187.1 · §189 |
| 编辑台（4 页） | §91–§93 · §105 · §142 · §150 · §154 · §155 · §168 · §169 · §187 · §190 · §191 · §202 · §203 |
| 跨站 / 部署 / 冒烟 / 派生 | §103 · §169–§173 |

**仍然生效的两条跨页规则**（细则在 §190 / §105，实现已在代码里）：

- **编辑页必须挂 PAT 门禁**：编辑页在 `yj-util.js` 之后、`editor*.js` 之前引 `../yj-edit-gate.js`；任何指向编辑页的入口用 `YJ.util.editUnlocked()` 判显隐。
- **站点级存储键必须带前缀**：localStorage / sessionStorage / IndexedDB / Cache API 桶名一律经 `YJ.util.storeKey(k)`，且**加载期不得求值**（部分页面 `site-config.js` 晚于模块脚本）。

**§192（2026-11-17）· 基本信息 · 外部档案直达链接（与母版 yunji-web 同步）**：netkeiba / JBIS 官方页小链接挂名字区「马名含义」行尾（studbook 不加——`basic.json` 无其 id，抓取脚本只取「意味」不回写，日后要补先让 `fetch_studbook.py` 回写 sid）。一句话结论：**外链是轻量跳转入口，不配占一整行——母版做过信息表末行版，表格被拉高一行显赘，定稿挂含义行文字后（图标 + 12px 文字 + 弱化 ↗），信息表保持 10 行**。含义为空的马链接单独成一行，不凭空消失；链接按 `nk_id` / `jbis_id` 有值才出（URL 口径与 pedigree.js 的 JBIS 直达同源），全空不渲染；不挂 `.yj-cp`（不参与点击复制）；图标 = 自托管官方 favicon（`front/public/favicons/*.png`，14px 圆角 3px，onerror 隐藏兜底），hover 主色下划线，`target=_blank rel=noopener`。

**§193（2026-11-27）· 基本信息 · 首页筛选（概览卡点击 + 快捷标签）**：右栏概览四组卡（年份 / 性别 / 状态 / 活跃）与左栏一行三档快捷标签（重赏马 / 未胜利 / 已开胜）收敛成**一个谓词**，经 `selector.js` 的 `el.__selFilter(fn)` 通道下发——不重建实例，故选马器里的焦点、滚动位置、搜索词都保留；列表过滤 / 计数 / 空态文案由选马器统一处理（`onCount(n,total)` 回报给摘要条）。规则：同维度单选 toggle（再点取消）、跨维度 AND（左栏三档仍共用单一 `tag` 维度 —— 重赏 ⊂ 已开胜，放开 AND 只会得到空集或自身）；顶部摘要条 = 条件 + 命中匹数 + 清除，全部收敛在 `profile.html` 的 `FIL` 状态机 + document 级一次委托。一句话结论：**筛选是「列表的过滤器」，不是「重算概览」——概览数字恒为全库画像，卡片只加选中描边（inset 2px primary）**，否则点进 4 匹后概览就失去了导航意义。三条容易踩的约束：① **三档口径**：重赏马 = 徽章类 ∈ {g1,g2,g3}（**单一出处 = `config/grade-table.json`**，经 `YJ.raceRows.G` 派生，与 races.html 筛选 / datechart 重赏计数 / leaderboard / `SCHEMA.md` 的 `trophy_wins` 同一规则）→ GI/GII/GIII + 障害 **JGI/JGII/JGIII**（原始取值是罗马数字，`JG1` 只是显示文案）+ JpnI/II/III，**L リステッド与 OP 不算重赏**（L 胜只算「已开胜」）；未胜利 = 出战过但 0 胜（`出走>0 且 1着=0`）；已开胜 = 至少一胜（含重赏）——「已开胜」2026-11-27 由「有胜」更名（与「未胜利」构成完成态对照），同日取消独立的「G1 马」档（G1 ⊂ 重赏，全库仅 1 匹，chip 信息增量不足）。重赏档依赖逐场数据，**必须读 `races-bundle`** —— `basic.json` 的 `主勝鞍` 只精选最多 4 条、187 匹无值，拿它判会漏掉大量已开胜马；未胜利 / 已开胜 两档只用 basic 通算，因此**不等 bundle 就有数字**（chip 不会先显示「…」）；② 逐场是**日期降序**，等级判定必须**只升不降**（早期写成逐场覆盖，马 40 的 GI 菊花賞被后面的新馬胜利盖回「已开胜」，重赏标签全空）；③ bundle 由 `requestIdleCallback` 空闲预取（gzip ~44KB，首屏不阻塞），重赏 与活跃度计数先显示「…」，到货后由 `paintActive` 回填数字（只改文本、不重建块，避免打断读数条与滚动）并自动应用已点的条件；④ **活跃度赛季 = bundle 内最大赛日年份，不取系统时钟** —— 数据滞后时（如 1 月还没抓到当年赛日）标签不会集体归零；`取消/除外` 不计出走（完赛/中止/失格才算），与全站「結果三态」同口径。`statusOf(h)` 是筛选与面积图的**共用分类口径**（原 `renderOverview` 内联分支已搬出），改登録状态分类只改这一处。

**§194（2026-12-01）· 比赛记录 · 速览徽章 + 速览层边界**：SP 结果页当天先落的记录（`速览: "sp"`，db 马匹成绩页滞后 2~3 天）在比赛记录里照常显示、照样能被列表现有 20 个维度筛到，但**行内加一枚「速览」徽章**（`race-rows.js::previewBadge`，PC/mb/明细三处同一份；样式 `theme.css .yj-pv` = 虚线描边胶囊，刻意比等级徽章轻一档），跨马表汇总行也显示「速览 N」计数。一句话结论：**速览是「数据的时态」，不是「另一种比赛」——所以不进新列、不进新筛选维度，只用徽章把「为什么它还没进统计」说清楚**。两条实现约束：① 徽章必须参与赛事名列的**量宽**（`raceMeasure` 的 `x`），否则带徽章的行会把列挤宽、与表头不齐；② 徽章只看 `r.速览 === "sp"`，**不看 `來源`**（速览记录的 `來源` 仍是 `netkeiba`，db 版本替换后标记消失 → 徽章自动不见，前端不写任何清理逻辑）。与统计的分工见 `docs/SCHEMA.md` §2「速览」表。

**§195（2026-12-02）· 基本信息 · 血统简易版底条（FNo / クロス）**：右侧血统卡此前只有 2 代网格 + 一行「完整 5 代血统图 →」，卡片比资料表矮一截、下方留一条空白带（用户原话：「简易版这里是空的，也没和图片、基本信息对齐」）。两处一起改：① `fitFrames()` 的 minH 原来取 `.pedcard.offsetHeight - 24`，而卡片高度 = iframe 高 + 24 —— **自引用，永远为 0**，所以「内容矮时填满右栏」从来没生效；改为取 flex 行里**第 2 栏（资料表，内容驱动）**的高度 − 26（边框 2 + p-3 上下 24），仅三栏横排时生效，mb 单列不参与。② 简易版底条 `simpleFoot()`：`FNo` 胶囊 + `クロス` + 右侧「完整 5 代血统图 →」一行，下方 クロス 拆成 **2 列「祖先名 + 世代」小表**（`≥560px` 视口 4 列）。一句话结论：**空白带不是「没内容可放」，是「卡片没被拉满 + 底条被顶在网格下面」——底条用 `margin-top:auto` 钉卡片底边，空白就落在网格与底条之间，看起来才是留白而不是空块**。三条约束：① **不能直接把整串クロス正文塞进来**——最长 122 字符，320px 窄栏要折 3~5 行、`クロス` 标签被挤断；小表去掉国别后缀（全名留 `title`），解析走 `parseCross()` 的 `名(国) ：世代` 整体匹配（名字含空格，按空格 split 会在 "Hail to" 处切错）。② **`#pedBody` 在 embed 模式才做 flex 列 + 100% 高**（`pedigree.html` 的 `#page.embed` 规则 + JS 补 html/body 高度），独立血统页仍是普通流式；否则非内嵌页会被强行拉成一屏。③ **入口文案只留底条一处**：`pedigree.html` 里原来另拼的「点击查看 完整 5 代」链接已删，避免同一句话出现两遍。

**§196（2026-12-02）· 基本信息 · 三栏底边真·像素对齐（一根基准线 H）**：§195 之后用户仍发现三栏底边不齐（截图实测：资料表底 405、血统卡/照片底 412，差 7px）。根因不是 `-26` 算错，而是**基准来源错了**：旧实现取「第 2 栏 wrapper 高度 − 26」反推 iframe，而 wrapper 被 `items-stretch` 拉成**最高那一栏**的高度、卡片高又 = iframe+26 —— 只要血统内容比表格高一次，`iframe→card→wrapper→minH` 就收敛到一个自洽但错误的定值，卡片永远比表格高一截，且**再也降不回来**。改为**一根基准线**：`H = ceil(max(资料表自然高, 血统内容真实高 + 26, 照片栏 min-height))`，三栏全部钉到 H —— 资料表内联 `height:H`（`align-content:stretch` 把差额均分进 10 个 auto 行，实测 +40px 时每行 +4，末行底距盒底仅 1px 边框）、`iframe = H−26`、照片由 `items-stretch` 自动拉伸；`H` 取整保证三条边框落在**同一整数行**。配套两条：① **血统内容高必须问子页要 `YJ.pedigree.contentHeight()`**（`#pedBody` 子元素逐个求和 + gap + padding）——embed 模式全链路 `height:100%`，`documentElement.scrollHeight` 会被 iframe 当前高度反喂，越撑越大就永远收不回来；② **每次量表格自然高前先 `height:auto`**，否则量到的是上一轮写死的 H。验证：800/900/1024/1100/1200/1280/1366/1440/1536/1600/1728/1920 十二档宽度 × #2/#75/#128/#131 四匹马，`Δ(卡−表)=Δ(照片−表)=0.00px`；外壳内（iframe 1220、栏宽 249）同为零；1440 截图像素扫描三栏上下边框分别同在 y=173 / y=558 两行。代价：血统内容高于表格时表格行距会被均摊拉高（每行 +1~2px，肉眼不可见），换来底边永不裁切、永不悬空。

**§197（2026-12-03）· 基本信息 · 血统卡去掉 iframe，三栏对齐改成「结构保证」**：§196 用 JS 算一根基准线 H 把三栏钉齐，用户仍截图反馈没对齐（底边差一截）。这次不再调数值，而是**拆掉让数值不稳定的那个东西 —— iframe**。根因链：iframe 是替换元素，自身高度是写死的 px、内容高度不参与父级 intrinsic 计算 → 只能让 JS 反推「父栏高度」；而父栏又被 `items-stretch` 拉成最高栏、卡片高 = iframe + 26 → **`iframe→card→wrapper→minH` 四者互为函数**，任何一次「内容暂时比表高」都会把系统推到一个自洽但错的定值，且不可逆（内容降下来也回不去），差值随窗口宽度/马匹漂移。反复调 `-26`、`ceil`、`resize` 重算，都只是在给一个病态系统补丁。定稿：**血统简易版同文档直渲**（`renderPedSimple()` 取 `pedigree.json` → `YJ.pedigree.simpleHTML()`，含 §195 的底条），`profile.html` 不再有 `.pedframe`。三条机制：① 卡片内容层 `.pcard-body{position:absolute;inset:0}` —— **内容不参与卡片 intrinsic 高度**，卡片高度 100% 由 flex 行给，与照片/资料表拿到**同一个 used height**，上下边框必然同像素行，零 JS、零时序、零重算；② 网格 `grid-auto-rows:minmax(0,17px)` + `flex:0 1 auto`：富余时封顶 17px（不拉伸成大片空块，种马格跨 8 行会被放大成蓝砖），底条折行需要空间时 16 行各让零点几像素，**永不裁掉最后几行**；底条 `flex:none` + `margin-top:auto` 钉卡片底边；③ `.pcross` 列数改**容器查询**（`@container`）而不是 `@media`：三栏时卡片只有 ~215px 而视口 1440，`@media (min-width:560px)` 会把它判成 4 列，把 Storm Cat / Halo 压成「S·」「H·」（iframe 时代靠 iframe 宽度恰好蒙对，去掉 iframe 立刻暴露）；窄卡 ≤239px 降 1 列，宁可多一行也不截名。对齐验证：外壳内（带左侧导航）1070/1280/1440/1600/1920 × #75/#205/#128，#2 等，`Δ卡−表 = Δ照片−表 = 0.00px`；1440 截图像素扫描三栏顶/底边框同在 y=173 / y=577（#205 y=173/558、#128 y=169/550，各自同两行）。点击链路不变：整卡点击 → 有外壳 `postMessage yj:pedigreeFull` 交顶层 `openModal`（实测弹窗 62 格），直开本页本地兜底。**教训（可复用）**：需要「量出来」才能对齐的布局，必然在某个宽度下量错；能交给 flex/grid 的结构，不要用 JS 反推。

**§198（2026-12-03）· 基本信息 · 血统底条去掉「クロス」标签，入口并入头部**：用户截图指出底条第一行 `FNo F2-d` 后面那个「クロス」小字是多余的（祖先列表本身就说明了是什么），要求删掉它、并把原本靠右的「完整 5 代血统图 →」挪到该位置。改动只在 `simpleFoot()`：头部由 `FNo + クロス + ⟨spacer⟩ + 入口` 变成 `FNo + 入口` 并排两项，`.plink` 去掉 `margin-left:auto`（否则删了标签后仍被推到右端、等于没挪），`.pfoot-h` 的 gap 6→8 补上原本由标签提供的间距；`.pk` 规则随之删除（全仓唯一用处就在这）。**为什么靠左更好**：卡片 215px 时祖先名一列折 4 行、右端那一小串「完整 5 代血统图 →」与折行文字左右夹击，视线被拉成两截；紧接 FNo 之后读起来是「F2-d · 完整 5 代血统图 →」一句完整的话。验证：1440/1280/1920 三档 `Δ卡−表 = Δ照片−表 = 0.00px`（1440 顶/底边框 172.91/577.64 三栏完全相同），无クロス 马（#128）首行 `FNo F1-u · 完整 5 代血统图 →` + 次行「无クロス」，长名马（#205 `Unbridled's Song`）不截断；点击仍走整卡 → 顶层弹窗 62 格。完整版弹窗里自己的「クロス」小标题保留不动（那里是 5 代大表的分区标识，语义不同）。

**§199（2026-12-04）· 航迹线 · 事件卡片补第二排读数（马番 / 负磅 / 马体重，与母版 yunji-web 同步）**：用户截图指出卡片只给了时间・后3F・人气，比赛条件缺了马号、负磅、当日马体重。定稿：**KPI 条从一排变两排**，第一排 `时间 / 马番 / 负磅`、第二排 `后3F / 人气 / 马体重`（用户定序：第一排放「本场身份 + 载重」、第二排放「表现类」读法更顺），仍是 3 等分栅格（`repeat(3, minmax(0,1fr))`）——不加第 4~6 列，因为卡片正文列 PC 只有 ~190px、mb ~170px，六列会把 `504kg(-8)` 挤成换行。一句话结论：**这三项是「本场读数」而不是「战绩」，所以进 KPI 条、不进名次行**（马番若做成徽章贴在马名前，会与已有的金底 1着徽章并排成两个数字，读成「1 号马 6 番」的反向歧义）。三条实现约束：① 值与单位在**后端**格式化（`build_timeline.to_render_event` 新增 `num`=7番 / `kg`=56kg / `bw`=470kg(+2)，`weight_text()` 无增减只出体重，全空回退 `—`），前端零计算；② 斤量**从 `team` 串里移除**（原「騎手 坂井瑠星 · 56kg」），否则同一张卡上出现两次负磅；③ 空字段不隐藏、显示 `—`，保持两排各三格对齐。三处同源：`docs/SCHEMA.md` 的 race 字段模板补 `num/kg/bw`、`timeline.html` 加第二个 `.tl-kpis`、`timeline-cards.css` 未改（`.tl-kpi:first-child` 按行容器生效）。本站验证：`python scripts/timeline/build_timeline.py` 产出 **83 条事件全部带 `num/kg/bw`**（如コスモス賞 = `11番 / 54kg / 432kg(+6)`），`npm run build` 后 dist 页面与 `dist/data/timeline.json` 同步命中。

**§200（2026-12-04）· 航迹线 · KPI 条精致化三件套（单位降级 / 对比度达标 / 皇冠内收，与母版同步）**：用户问「这块排版还有美化空间吗」，评审后按「精致化三件套」落地——**不动结构、只调字体与色阶**。① **数值与单位分级**：值 14px/600（原 13.5px/400），单位后缀 `kg` / `番` 与增减括号 `(-8)` 降为 11px/500 `#6b7278`（`.tl-kpi .v .u`，括号再补 2px 间距）；拆分在前端 `unitHTML()` 做（正则只认 `数+kg|番+可选(-N)`，成绩 `2:00.1` / 小数 `35.0` / 空值 `—` 原样输出，不猜）。② **对比度修到 AA**：KPI 标签 `#9aa0a6`（2.6:1）与中文名/日期 `#8a9096`（3.2:1）统一收深到 `#6b7278`（4.9:1）；`时间` 值 `#0aa7a0`（3.0:1）改 `#0b6b64`（6.4:1）——小字正文要求 4.5:1，三处原先全部未达标。③ **皇冠内收**：标签行统一 `.tl-tags` 容器并 `margin-top:3px`，`.crown` 由 `-8/-7` 收到 `-7/-6`（原状态橙色 pill 的皇冠顶到「調教師」行下缘）。**刻意没做的**：删竖分隔线去表格化 + 12px 列距、马名 15→17px 层级重排（用户此轮只选三件套）。改动面 = `timeline.html` + `timeline-cards.css`，数据与产物契约不变。

**§201（2026-12-04）· 基本信息 · 「编辑 ↗」挂到名字区档案直达行尾（仅编辑模式，含移动端，与母版同步）**：第一版按「学航迹线」放在页头 `基本信息 · PROFILE` 右侧（`hidden` + `max-md:hidden`），用户看后否掉并给出位置：**马名下方那一行（马名含义 · netkeiba · JBIS 之后）**，并要求**移动端也显示**。定稿：把入口并入 `extLinks` 的并列容器（`render()` 内），紧随 JBIS、前置一条 1px 竖线（`bg-border`，`h-3`）与站外档案分区，避免「编辑」被读成第三个外站链接；文字用 `text-secondary-foreground` + `font-semibold`（比外链的 `font-medium` 重半档，**不用 primary**——`#0aa7a0` 对白底只有 3.0:1，12px 小字要求 4.5:1，与 §200 同一条理由）。三条硬约束：① **恒出现**，不依附 `extLinks`——容器存续条件从「有外链」改为「有任一并列项」，否则无 nk/jbis id 的马（本站 8 匹无 `nk_id`）会连编辑入口一起消失；② href 在拼 HTML 时直接写 `edit.html?id=` + `encodeURIComponent(h.id)`，随马切换天然正确；③ 移动端**不隐藏**，沿用既有的 `max-md:self-start` 左对齐。**为什么这个位置更好**：编辑的是「这一匹马」，入口长在这匹马的名字旁边，语义自明；页头上那句会被读成「编辑整页」。

**§202（2026-12-04）· 航迹线编辑 · 选赛下拉重做 + 节点表单分组重排（与母版同步）**：用户反馈「马名-比赛的级联下拉框，又抽，然后比赛又没有显示着顺」。**旧下拉是原生 `<select>`**，option 文本 `2026-08-30 3歳以上1勝クラス（1勝クラス） · 中央`，三个毛病：① `レース名` 自带「（1勝クラス）」、后面又拼一次 `格`，同一个词一行出现两遍；② ISO 年份 10 个字符吃掉一半横向宽度；③ 最该看的**着順完全没显示**。重做为**自绘面板**：触发条 + 内联展开列表 + 面板内搜索，行结构 = `MM-DD`（等宽灰）· 赛名（`tlRaceName` 剥掉与格相同的尾缀）· 馬場 · 格徽章 · 着順徽章；着顺用**全站语义色**（1/2/3 = primary/chart2/chart3，其余数字灰，中止/取消/除外/失格 = destructive），重赏格走 `YJ.raceRows.GRADE`（单一出处 `config/grade-table.json`），轻格退灰 chip。**展开走普通流不走 absolute 浮层**：表单纵向滚动，浮层会把下面的「日期 / 标题」整段盖住，用户以为没填。搜索只重绘列表（不 renderTL，否则输入框重建、光标每键丢失）；点外部关闭靠 document 监听 + 祖先判定。**表单同时重排**：11 个字段从平铺改为 4 组（引用来源 / 节点内容 / 比赛样式 / 图与标签），节奏统一「标签在上、输入在下」两列栅格——旧版 date/title 用上标签、选马/成績 用左标签 96px，同一张表单两套对齐线，眼睛找不到列；选马 / 选比赛通栏。**数据键名全部原样保留**（`data-tf` / `data-refselmount` / `data-img*` / `data-tl*`），事件委托不需要跟着改；选赛交互的 dataset 已在 §203 抽成通用 `data-rp*`。

**§203（2026-12-04）· 比赛配图面板 · 选赛下拉并入通用件 + 分组重排（与母版同步）**：该面板里还留着第二个原生 `<select>`（`data-rmrace`），option 文本与被 §202 否掉的那条一模一样（格与赛名重复两遍 / ISO 年份吃宽度 / 无着顺），且**同一页两个选赛入口长得不一样**。定稿：把 §202 的面板抽成**通用件** `racePickerHTML(key, curRow, placeholder, selFn, disFn)` + `racePickListHTML` / `racePickRowHTML` / `racePickCurHTML` / `racePickHit`，`key` ∈ `{ref, rm}`；dataset 统一 `data-rp="ref|rm"` / `data-rpopen` / `data-rppick="<原始行下标>"` / `data-rpq` / `data-rplist`，event 委托只写一份、按 `closest("[data-rp]").dataset.rp` 分流；两处状态各一组（`raceOpen/raceQ` 与 `rmOpen/rmQ`），换马清 `rmOpen`。三个顺带修掉的真问题：① **轻格芯片去冗余** `racePickGradeChip`（赛名自带同词 3歳未勝利 / 1勝クラス / 新馬 时省略灰 chip，重赏格一律保留）；② **搜索补着顺可读串** `tlRankText`（`1`→`1着`、`中`→`中止`）并加入 haystack，原来只能搜裸数字；③ **无法定位的场次**（无 `race_id` 且无日付）渲染成不可点灰行 + 右侧「无法定位」chip，替代旧版 `<option disabled>` 的超长文案。布局：`选马` / `选比赛` 两段「标签在上」通栏，选完出现 `本场图`（标题 + 状态 chip + 图位 + 外链 + 优先级提示），状态 chip 三色 = 未配置灰 / 待提交橙 / 已配置青绿。**图位本身不动**：仍是全站统一 `imgFieldHTML`（三处共用一套 `data-img*` 委托）。

**§204（2026-12-04）· 主胜鞍 · 同名赛事合并年份 + 年份加深（与母版同步）**：用户截图指出概览色带第二行「2021 阪神大賞典 / 2022 阪神大賞典」重复占了两个位置，要求合成「2021·2022 阪神大賞典」并加深年份。**按赛名分组、不做相邻合并**：后端 `merge_races` 已按「等级优先 + 日期降序」排好，同名两条常被别的比赛隔开（本仓 102 ディープボンド 实际是 2022 阪神大賞典 / 2021 フォワ賞 / 2021 阪神大賞典 / 2020 京都新聞杯），相邻判断会漏；`majorWinsStrip` 改为一趟 `byName` 分组（键 = `raceNameText()`），组内年份去重后升序 `sort()` 再以 `·` 连接，徽章取组内首条的 `格`。条目顺序与「最多 4 条」语义不变——合并只减少显示条数、不回填补位。年份色由 `rgba(11,95,91,.5)` 改实色 `#0b5f5b`（原半透明在浅青雾底上发灰、11px 小字对照不足），字重仍 600，赛名 `#173330` 保持主角。验证：实访 9091 截图 → `2021·2022 阪神大賞典 G2` / `2021 フォワ賞 G2` / `2020 京都新聞杯 G2` 三条。

## 12. 与母版仓（yunji-web）的同步

**分工**：代码随母版、身份不随母版。母版仓是「种马应援站」模板的主项目（云迹），本仓是它的分支。

| 类别 | 谁维护 | 同步方式 |
|---|---|---|
| `front/**`、`scripts/**`、`run_update.py`、`run_full_test.py`、`serve.py`、`.github/workflows/*`、`LICENSE`/`NOTICE`、`docs/DESIGN.md`/`docs/FORK.md`/`docs/SCHEMA.md` | **母版** | 整文件覆盖（不手改，改了就下次同步冲突） |
| `config/sire.json`（种马 + `site` 段）、`config/features.json`、`config/friend-links.json`、`config/video-sources.json` | **本站** | 不覆盖；母版新增字段时手动补键 |
| `data/**`、`docs/UI优化记录.md` 等本仓过程文档、`README.md`/`AGENTS.md` 的品牌段落 | **本站** | 不覆盖 |

**2026-11-13 对齐**（本仓落后母版约 10 天，含开源化改造）：站点身份全配置化（`site.repo`/`analytics`/`cross_site`/`sire.progeny_years`）、页面能力表（`features.json` + `yj-cap.js` + `front/scripts/features.cjs`，构建入口改目录派生）、`entries` 出走马表（跨站引 racing-calendar）、视频回放整套（`scripts/video` + `yj-video.js`，本站 `mid` 空 = 关闭态）、编辑页 PAT 门禁（`yj-edit-gate.js`）、友链注册表（`config/friend-links.json` → `YJ_FRIENDS`）、抓取健壮性收口（不写死编码 / studbook 302 兜底 / 域级熔断 / 无输出看门狗 / 调教师全名 / `check_data` 数据体检 / `scripts/smoke_fetch.py`）、`serve.py` 的 `port:"auto"`。

**2026-12-02 同步**（母版 11-27 之后 4 批代码，30 改 + 4 新）：SP **速览层**（`速览: "sp"` 只进比赛记录列表、不进任何派生；db 版本到达后 `merge_races` 整条替换）+ 新策略 `--promote` / `--repair-course`、netkeiba 限流**第三种面孔**（CloudFront 404 存根 → 按「被拒」退避 + 熔断）、`scripts/run_health.py` **风控体检**（红但不拦，接在 update-data / update-day 末步）、`update-day` 新增 `min_age` 入参、编辑台**四名检索**（§188/§189）、`yj-visit` Vercount 展示回落、`コース` 单源解析 `racelib.course_from_racedata01`。**有意未同步**：`video-task.yml`（本站回放关闭）、`docs/request-path.html`（母版新图含本站不存在的 CF Pages / video 支线，需按本仓重画而非覆盖）、`docs/images`、字体子集（按本站字符集生成，覆盖会丢字形）、`config/**`。

**2026-12-03 同步**（母版 §195–§198，4 改）：基本信息右栏血统卡整块改造，`front/public/pedigree.js`、`front/pages/profile.html`、`front/pages/pedigree.html` 三文件整文件覆盖。要点：血统简易版**同文档直渲**（删掉 `.pedframe` iframe，`renderPedSimple()` 取 `pedigree.json` → `simpleHTML()`）、卡片内容层 `absolute` 使三栏拿到同一 used height（照片/资料表/血统卡底边严格同像素行，零 JS 量高）、底条 `simpleFoot()` 给 `FNo` 胶囊 + 「完整 5 代血统图 →」入口 + クロス 祖先小表（容器查询决定 1/2/4 列，窄卡不截名）、整卡点击经 `postMessage yj:pedigreeFull` 交顶层 `openModal`。本站验证：1440 视口 #765（5 条クロス）/#1025/#128（1 条）三栏顶/底边框同像素行，`Δ卡−表 = Δ照片−表 = 0`。**有意未同步**：无（本批纯前端）。

**2026-12-04 同步**（母版 §199–§204，3 批 6 改）：`front/pages/timeline.html`、`front/pages/timeline-cards.css`、`front/pages/profile.html`、`front/public/editor.js`、`scripts/timeline/build_timeline.py` 五文件整文件覆盖 + `data/timeline.json` 重算。要点：① 航迹线卡片 KPI 条两排（时间/马番/负磅 + 后3F/人气/马体重，值 14px/600 + 单位 11px/500 灰，对比度全修到 AA，皇冠内收）；② 基本信息名字区档案行尾加「编辑 ↗」（仅编辑模式、含移动端、前置 1px 竖线）；③ 航迹线编辑页选赛下拉从原生 `<select>` 换自绘面板（`MM-DD · 赛名（剥重复尾缀）· 馬場 · 格徽章 · 着順徽章`，面板内搜索、内联展开不遮挡），节点表单 11 字段 → 4 组；④ 比赛配图面板并入同一通用件（`data-rp*`），轻格芯片去冗余、搜索支持「1着」、失位场次禁用行；⑤ 主胜鞍同名赛事合并年份（`2021·2022 阪神大賞典`，按赛名分组而非相邻）+ 年份改实色 `#0b5f5b`。本站验证：`build_timeline.py` 产出 **83 条事件 / 50 匹 / 73 场重赏 / 3 次父子制覇**，全部带 `num/kg/bw`；`npm run build` 通过，dist 页面与 `dist/data/timeline.json` 命中新字段。**有意未同步**：`docs/DESIGN.md` 正文按本站身份改写（站名 / 事件数 / 马匹 id 规模），其余与母版一致；`config/**`、`data/**` 不覆盖。

**2026-12-15 同步**（母版 `scripts/races/fetch_day.py` + `.github/workflows/update-day.yml` + README 同步，1 改）：`auto` 漏赛日检测加**尾部重扫**（`AUTO_RESCAN_TAIL_DAYS = 1`，扫描起点与「今天 − 1 天」取更早者 → 每天至少重扫昨天+今天）。动机：12-13 的 `--day` 在日本时间 14:09 跑（当天下午场次中途），payback 只枚举到已完赛的 R1~R8（阪神 11R 阪神JF 没进扫描列表），旧 `auto` 从「库内最大日付+1」起步永不回头补；重扫幂等（`merge_races` 双键去重 / `build_from_sp` 跳过同键）。本站同步后重扫 20261213 / 20261214 补齐 12-13 后几场速览记录。**有意未同步**：`config/**`、`data/**`（数据各自维护）；README 只同步对应段落。

**§205（2026-12-08）· 比赛记录 · 条件記号 chip + 四个筛选维度（与母版同步，本站一步对齐 v4）**：SP 页赛事条件行里那串 `(混)[指] 馬齢` 此前只被 `条件` 字段吃掉班次名，记号本身全丢。这四个记号（出走资格 / 交流 / 限定 / 负重方式）是**场次属性**（同场所有马共享），新增 5 个场次级字段（`条件記号` 原样串 + 4 个枚举）并升 `races-bundle` 场次模板 17 → 22。一句话结论：**它跟 `コース`/`格` 同级、不是马属性 —— 所以进赛事名列做 chip、进筛选条做维度，都不开独立列；数据存日文原值、展示层翻中文、悬停给释义**。四条约束：① **存原值 ≠ 存中文**：值域固定为 `混`/`国際`/`指`/`特指`/`牝`/`見習騎手`/`若手騎手`/`馬齢`/`定量`/`別定`/`ハンデ`（与 `芝ダ`=芝/ダ、`性別`=牡/牝/セ 同款），中文单一出处 = `i18n.js` 的 `ENUM`（2 字短名给 chip）+ `TIP`（释义给 `data-tip`，新增 `YJ.i18n.tip(f,v)`，无释义回落短名）——`让磅`/`别定`/`特指` 光看译名不懂，**翻译时必须配解释**。② **`国際 ⊃ 混`**：国际竞走允许持込马 + 外国调教马，只做等值比较会让「筛国际」只剩 OP 以上几十场；`dimHit` 按 `gradeMatches` 重赏档写法特判（选 `国際` 同时命中 `混`）。③ URL `?f=open:混` **存原值**，`validFilterValue` 白名单也必须用原值（`MARK_ENUM` 静态表 + `limit` 额外接受 `若手騎手`）——漏这一步分享链接会被静默丢弃（`surface:芝` 同款坑）。④ **障害/地方/海外是结构性无值**（页面本身不写这层），chip 整项不出现、不进筛选分母，不是 false；宽窄屏统一合成一条「赛事条件」行（`rowClusters` + `.f-cls/.f-cr/.f-cl/.f-sub`，组名只出现一次、四个维度名降级为 10.5px 簇内小标题），mb 收进高级筛选折叠区（守住 §162「mb 默认 7 行」）。**版式必须由结构显式分行**（两行固定为「外籍开放+交流竞走」「赛事限定+负磅方式」），靠 `.filter-chips` 自动折行会折成「3+1」参差版式（母版实测）。同期 `races-bundle` 必须**缓存桶 +1** + decode 版本守卫，两道闸互补（理由见 `docs/SCHEMA.md` §8）。**本站差异**：kzn 在条件記号这批工作之前就与母版分叉，从未产出过 v3 包 → `VER = 4` 一步到位、缓存桶 `data-v3` → **`data-v5`**（跳过母版 v4 桶，命名仍与四兄弟站同口径）。写入点按本站管线**多一条**：`fetch_day.py` 的 `--day` 两条落值路径都经 `sp_result.build_record`（与母版同源，无需另写），db 富化路径 `fetch_races.enrich_from_sp` 另补（含无 HTML 兜底分支置空，保证键集一致）。**同龄顺带**：把母版 §206 补 3 引入的「年龄」维度（马级 `年齢`，`DIM_SEL` 走 selector 下拉、URL 存裸数字 `?f=age:2`、显示 `2岁`、`.f-col2` 钉在「性别」正下方）一并同步 —— 落在 `races.html` 的 `FLT/DIM_KEYS/HIDE_DIMS/DIM_SEL/DIM_LABEL/dimValLabel/dimTags/initDimSels/entryVal/validFilterValue` 与 `races-page.css` 的 `.f-col2`。⚠ `.f-col2` 只钉列不钉行：**`着顺` 必须排在 `ageRow` 之前**，由 grid 自动流填左格，否则左格留空（母版踩过的坑）。验证：`node scripts/races/verify_drill.cjs` **84 项 0 失败**（新增 age 2 条 / open 2 条 / limit 2 条 / carry 1 条 / exch 1 条，命中数一律与源独立重算相等；本站尚无语料时双方同为 0，故断言写「== 源」不写 `> 0`）；`--limit 3` 实抓 3 场落库（札幌2R `混|指|馬齢`、コスモス賞 `国際|特指|別定`、札幌1R `牝[指]馬齢`）。

**§206（2026-12-08）· 比赛记录 · 新增「馬身」列 + `着差`（秒）下线 + 赛事列「标签开关」**：用户要求「加多一列马身，现在的着差暂时不在页面展示」，并指出 §205 的 chip 一上线就把赛事列挤爆、要求**在赛事列头加按钮自行开关、默认不展示**。**一句话结论：`馬身` 与 `着差`（秒）是两套口径，必须都存、各管一头——前者展示、后者计算；`クビ`/`アタマ`/`ハナ` 换不出精确马身，秒→马身也不可反推，任何换算都是假精度**。三条：① **口径与源**：`馬身` 取比赛结果页（`race/nar race/result.html`）着差列**原值**（相对**前一名**，1 着为空，值域 `1/2` `3/4` `1.1/4` `1.3/4` `2.1/2` / `ハナ` `アタマ` `クビ` / `大差`）；`着差` 是 db 马匹成绩页的**秒制**（相对 1 着，1 着取负差）。「1 着为空」是 netkeiba 口径，**不填 0**，展示 `—`。② **落库与展示**：`馬身` 进 `RACE_RECORD_ORDER`（`着差` 之后，全表 41 → 47 字段 = +5 条件記号组 +1 馬身）与 `races-bundle` 马级（EK 24→25，**RK 不动**——馬身是马级字段），故 `v2 → v4` + 缓存桶 `data-v3 → data-v5` + decode 版本守卫。写入点同一解析器 `racelib.margin_value`：速览路径 `sp_result.build_record`（顺手把原值从被丢弃的 `row["着差"]` 捞回）、db 路径 `fetch_races.enrich_from_sp`（db 页只有秒，馬身只能从同页比赛表补，新增 `margin_from_sp`）、历史回填 `repair_margin.py`（按 race_id 回源，判据 = `馬身` **键是否存在**——1 着/未完走/**海外场（页面无此列，如デルマー）**恒空，按值扫会无限重扫）。③ **下线不是删列**：`着差` 留在 `BASE_COLS` 与数据里，只进 `race-rows.js` 的 `OFF_COLS`——**必须同时挡 `cols()` 与 mb 的 `pick()` 两条路**：`pick()` 有 COL 回落（§165 mb 全字段），只挡 PC 的话 mb 卡片会把着差显示回来。恢复 = 从该常量删一项。展示层：数字分数折 `½/¾/1¼/1½/1¾/3½`（`marginText`），四个具名级差走 `i18n.ENUM`（鼻差/头差/颈差/大差）+ `TIP`（`クビ`/`アタマ` 字面不自明，挂 `title`），空值 `—`。**标签开关**：状态单一出处 = `race-rows.js`（`marksOn/setMarks`，localStorage 键经 `storeKey("race-marks")`、**首次取用时才求值**——本模块可能早于 `site-config.js` 加载）；关闭态**不生成 chip HTML**（不是 `display:none`），列宽量尺天然不含 chip，`marksWidth()` 只在开态并入赛事列 `raceMeasure`；表头按钮自身另补 **14px**（11px 价签 SVG + 3px 间距）进 `libLayout` 的 base，否则表头撑开列、整表横向溢出。入口两处：PC 赛事列头（`libTheadHTML({marksToggle})`）+ mb 汇总行右侧（与「出走马」并列，mb 无列头）。**`見習` 释义纠正**：`i18n.js` 里「見習=减磅资格、若手=出赛资格、若手范围更大」与已核实事实相反，改为「两种写法同一类赛事，与骑手个体减磅无关」，且最终版**不含**「与骑手名旁 ▲△☆ 不是同一个概念…」那句（用户要求删）。验证：`verify_drill` 新增 `[C5]` 12 条（lib 含 `margin` 不含 `chakusa`、`馬身` 紧跟 `タイム`、embed 仍 18 列、表头无着差、`1/2→½` / `1.1/4→1¼` / `3/4→¾` / `1.1/2→1½` / `クビ→颈差` / 空→`—`、具名级差挂 title 而数字分数不挂、mb 卡片两条路径都没有着差）；`npm run build` 通过且 `drill 现场 pack == dist/data/races-bundle.json` 字节一致（3 623 827 B）；实抓 3 场（`--limit 3`）分布 `アタマ` / `クビ` / 1着空。**数据现状**：本站 `条件記号`/`馬身` 尚未全量回填（本轮只做代码 + 少量验证），页面维度/列在这批数据补齐前会是空态，属预期。

> **回填合并跑（2026-12-08 追加，本站规模必需）**：`馬身` 与 `条件記号` 组**同源同页**（SP 结果页：表格着差列 + RaceData02 条件行），原设计是 `repair_margin.py` / `repair_marks.py` 各自回源一轮 = 对同一 URL 请求两次。本站待补 **14 164 场**（中央 7 305 · 地方 6 839 · 海外 20），按域限速 2.9s/次算，两轮 ≈ **25 小时**、合并一轮 ≈ **12.6 小时**。故给 `repair_marks.py` 加 `--with-margin`：走 `sp_result.parse_page`（与生产落库同一条解析路径）一次拿全两组键，`racelib.margin_value` 仍是唯一解析器。三条实现约束：① **名字对不上就留缺失键**（不写空值）——写空会让「键存在 = 已处理」的判据误判，永久错失该条；② **每 400 场落一次盘**（`flush()` 收集 dirty 马 id 后 `merge_races.save_races_file`）——原实现跑完才写盘，12 小时的任务中途断掉等于白跑；③ `馬身` 判据沿用「键是否存在」（1 着/未完走/海外场恒空，按值扫会无限重扫）。`run_update.py` 仍保留 `--repair-marks` / `--repair-margin` 两个独立入口（互不依赖），全量一次抓完走脚本直连。**实跑结果（2026-12-09）**：14 159 场 / 16 519 条记录，**13 小时 36 分、0 抓取失败**，`馬身` 16 440 条；空值构成 = 1 着 1 991 · 未完走（取消/除外/中止/失格）213 · 海外场（页面无着差列，race_id 形如 `2024P0…`/`2022AFa…`）9+；`条件記号` 覆盖率：中央 9 265/9 284（99.8%，差的 19 条是 12-05/06 的 `速览: sp`，转正时整条替换即带）· 地方 1/7 241 · 海外 0/21（**地方/海外结构性无记号**，非漏抓）。**首轮遗留 79 条已修**：67 条地方「取消」马在上游结果表根本没有行（现改为**直接写空占位**——不写则每次重跑都要白抓这 67 场），12 条是 `ルーチェット(GB)` 一类**外国産馬后缀**（db 页加 `(GB)/(USA)/(IRE)` 冠记、SP 页不加）。故匹配规则改为**馬番 优先、馬名兜底**：馬番同场内唯一、不受写法影响；馬名另存一份去掉 `(2~3 位字母)` 尾缀的写法。

> **上游数据更新后的例行补漏（2026-12-09 定稿）**：CI 跑的是**已提交**的代码，所以每次 `git pull` 下来的新场次**必然缺** `条件記号` 组与 `馬身`（速览路径与转正路径都一样缺）。例行做法 = pull 完跑一次 `scripts/races/repair_marks.py --with-margin --include-preview`。`--include-preview` 的存在理由：**速览(sp) 记录默认被跳过**（原设计「等 db 版本整条替换」），但转正窗口是 2 天、且 CI 转正时同样不带新字段 → 不补这两天页面上就是空列。判据仍是「键是否存在」，重复跑零成本。⚠ **pull 不能直接 merge**：本地 `data/races/*.json` 因回填带了新增字段，与 CI 改的同一批文件是行级冲突（一个 record 11 行，两侧都动）；做法 = `git checkout origin/main -- <该批文件>` 换成上游版，再按 `race_id + 馬番`（馬名兜底）把六个键贴回，`data/fetch_log.jsonl` 按 union 合并，最后 `git reset --soft origin/main` 前移 HEAD（不产生提交）。

**§207（2026-12-09）· 回填脚本合并为 `repair_sp.py`（一张页面只请求一次）+ `コース` 值域补 `直線/外-内/内2周`**：用户质疑「`--with-margin` 这个模式可以不要吗——直接在原有请求的 SP 结果页拉取全部所需字段（本赏金/条件记号/方向/马身）」。**一句话结论：`条件記号` 组、`馬身`、`コース` 全部出自同一张 SP 结果页，逐列拆脚本 = 对同一 URL 请求三次，`--with-margin` 这种「要不要顺带取马身」的开关更是多余 —— 一次 `sp_result.parse_page` 全取，缺哪列补哪列**。三条：① **合并**：新增 `scripts/races/repair_sp.py`，一次抓取同时填 `条件記号` 组（RaceData02）/ `馬身`（结果表着差列原值）/ `コース`（RaceData01 距离后第一段）；删除 `repair_course.py` / `repair_marks.py` / `repair_margin.py`（§205/§206 的 `--with-margin` 随之作废），`run_update.py` 与 README 只留 `--repair-sp`，旧三个 CLI 名保留为**同义别名**（`dest="repair_sp"`）。判据按列分别定：`条件記号`/`馬身` 用「键是否存在」（1 着/未完走/地方/海外结构性空值按值扫会无限重扫），`コース` 用「值为空」且扫描阶段排除 `芝ダ=障`/`venue_type=海外`。② **生产侧本来就在一次请求里全取**：`--day` 速览路径 `sp_result.build_record`、db 富化 `fetch_races.enrich_from_sp`（含 `margin_from_sp`）同源同页；`本賞金` 两侧都在同页解析阶梯（`parse_honsho`/`parse_honsho_nar`）→ **不需要回填**，回填只负责「历史缺列」。③ **顺带修 `racelib.course_from_racedata01`**：`直線 A`（新潟芝1000）、`右 外-内 B`（芝3200 天皇賞春）、`右 内2周 A`（芝3600 ステイヤーズS）此前一律被判「非方向」→ `コース` 空白（误当结构性缺失）。实测本轮：空 `コース` **190 条 / 162 场** → 一轮补 182 条（直線A 39 · 直線B 20），剩 8 条正是长距离两式 → 扩值域后补满，**两轮 0 失败**、`コース` 现无错漏（障害/海外结构性空除外）。前端「赛道方向」加 `直線` 档（`TURN_OPTS` + `entryVal` + `validFilterValue` 三处齐改）；实拍 `?f=turn:直線` = **59 场 / 25 匹**，`verify_drill` 84 项全过。

**§208（2026-12-13）· 比赛记录 · 枠番+馬番 合成一列（PC 表）+ 出走马表赛事名列换行**：与云迹同一轮定稿（云迹 §210），两站共享 `race-rows.js`，两边实现与断言保持一致。① **枠/马番 合并**：跨马表里 `枠番`、`馬番` 各占一条 18px 列、每格只有 1~2 个数字 → 合成一格：**色块 = 枠番（JRA 官方 8 色）、字 = 馬番、悬停出「枠番：x　馬番：y」**。一句话结论：**两列合一不是砍信息，是把「第几枠的第几号」压成一个可扫读的色块——色给人扫枠、数字给人读号、悬停给色觉障碍用户兜底**。实现：`race-rows.js` 新增 `COL.wakuban` + `wakubanCell()`（`WAKU_CLS` 字面量表，拼串类名会被 Tailwind content 裁掉）+ `WAKU_MERGE = {from:["waku","umaban"], k:"wakuban"}`，视图 `cols()` 在组首列位置换成合并列、组内其余列跳过；**只作用于 PC 视图**（lib / embed 都挂），mb 卡片（`BASE_LINES`）仍列 `waku`/`umaban` → 走 `COL` 回落分开显示。无枠番（海外/未確定）退 `yj-wk0` 中性灰块。样式在 `theme.css` 的 `.yj-wk/.yj-wk1~8` + `data-tip` 浮层，`races-page.css` 按档位（fs125~fs155）放大色块。② **出走马表赛事名换行**：改在 racing-calendar 仓 `embed/entries-table.js` v2.12.0（`.rc-emb-rn` 由 `nowrap+ellipsis` 改 `white-space:normal` + `overflow-wrap:anywhere`），列宽百分比不动，`entries.html` 靠 `embed/manifest.json` 内容哈希自动取新组件。验证：lib 22 列（embed 17 列，本站 embed 本就隐藏 馬身/着差）、无枠番回退、mb 仍分开两项，`verify_drill` **88 项全过**，`#yj-lib-wrap` 实测 `scrollWidth == clientWidth` 无横向溢出。


**§211（2026-12-22）· 倾向统计 · 顶部工具条新增「性别」与「重赏」过滤（与母版 yunji 同步）**：年份切面右侧新增两组单选 seg：`全部 / 牡（含骟）/ 牝`（牡 = 牡 + セン）与 `全部 / 重赏`（G1-3 / JG1-3 / Jpn1-3）。**定稿：过滤视图在后端预切、前端只换取数块** —— 每个切面（all/yYYYY/gYYYY）顶层仍是全量，新增 `filters` 五块 `m` / `f` / `graded` / `m_graded` / `f_graded`，与顶层同构（base/dims/curve/trophies）；前端 `blkOf()` 按 `filterKey()` 取块，KPI / 着顺分布 / 比率带 / 月龄曲线 / 倾向矩阵 / 下钻 URL 全部走同一入口，渲染链零改动、不在前端做二次聚合。口径：`m` = sex ∈ {牡, セン}（骟马并入牡）、`f` = 牝、`graded` = 格 ∈ `config/grade-table.json` 的 GRADED（与 races.html「重赏」筛选同源）；恒等式 `m + f = 全量`、`m_graded + f_graded = graded`、`graded = grade 维 9 重赏格合计`（verify_stats 断言）；无记录组合也输出空块。下钻随过滤带条件：`sex:牡,sex:セン` / `sex:牝` / `grade:重赏`；「性别」页签不再下发过滤的性别条件、「比赛级别」页签不下发 `grade:重赏`——同维多选是 OR，`grade:G1 + grade:重赏` 会被放宽成全部重赏。代价：本站 `stats.json` 3.6MB → 12.3MB（gzip 330KB → 941KB；16674 条记录 / 46 切面 × 5 过滤视图），仍走 12h 缓存。附带修复：母版同步带来的 verify_stats / verify_datechart / verify_drill 三个 node 断言脚本自 2026-12-16 页面接入 `YJ.personNames.ready()` 后缺 stub 的 eval 崩溃（补加载 `person-names.js`；verify_stats 733 通过）。
**§212（2026-12-22）· 倾向统计 · 体重·牡/体重·牝 合并为单一「体重」页签，受性别筛选控制（与母版同步）**：有 §211 的性别筛选后，两个体重页签可以合并 —— 倾向矩阵页签 15 → 14：`体重·牡`/`体重·牝` 合成 `体重`（仍在性别后）；`性别` 页签保留，与体重页签一样只展示当前性别筛选块里的桶（选「牡（含骟）」时性别页签只剩 牡/セン 行）。实现：后端 dims 不变（`weight_m`/`weight_f` 已由 filters 块天然分性别：m 块 weight_f 空、f 块 weight_m 空、全量块两维合并=全部），前端 `DIM_SRC = { weight: ["weight_m", "weight_f"] }`，`dimMerged("weight")` 合并两维、按当前 `blkOf` 过滤块取数；下钻 `weight:<档>` 后由 §211 过滤视图按当前性别附加 `sex:牡,sex:セン` / `sex:牝`（性别=全部不带 sex 条件）；`TAB_ORDER.weight` 复用原档位升序。verify_stats 733 通过。
**§213（2026-12-22）· 倾向统计 · 去掉「样本少」小标与生产牧场/马主专属说明（与母版同步）**：用户要求①去掉矩阵行「样本少」标签；②去掉「生产牧场/马主取 basic.json 现值（空值不入桶），按出赛数从多到少；受马匹实力影响，仅供参考；行可跳转比赛记录。」专属页脚说明。定稿：矩阵行不再输出 `.yj-sm`（`SM_F` 仅保留给曲线空心点/峰值注解等内部口径）；页脚通用说明去掉「样本少 = 出走<20」图例；曲线 tooltip 的「· 样本少」后缀一并去掉；`.yj-sm` 样式从 `stats-page.css` 删除（仅本页使用，零残留）。生产牧场/马主页签删除专属分支、回落通用页脚说明；调教师/骑手说明保留。verify_stats 733 通过（含无「样本少」残留与通用说明回落断言）。

**改完必跑**：`cd front && npm install && npm run build` → 看构建末尾「本站身份」自检（除 `site.domains` 空这一条预期 ⚠）→ `python scripts/check_data.py` → 6 个 `verify_*.cjs` 全绿。
