# qtgame-spider · TapTap 上架资料

上架、更新 TapTap 时要填写的全部资料，值可直接复用。通用规则（通道、物料规格、审核雷区、CLI 要点）的单一事实源是量潮游戏研发图书馆 `data/library/taptap/index.md`，本文件只记本项目的取值，不复制通用规则。整理日期 2026-12-15。

## 应用标识

- 平台：TapTap 小游戏（H5、非关卡、竖屏）
- 应用：量潮蜘蛛纸牌，App ID `1167518`（游戏内名「蜘蛛纸牌」；商店名取自候选「量潮蜘蛛纸牌」，改名须用户定）
- 开发者：量潮游戏，Dev ID `555709`（认证已通过，认证公函有效期一年、每年更新）
- 版本号规则：`V-YYYYMMDD` 由平台按上传日期生成，CLI 不传；不得与已上线或审核中的版本重复（当前首版 `V-20261215` 审核中）
- 操作通道：官方 `taptap-cli`（`npm i -g @taptap/cli`，设备码扫码登录）；MCP 上传通道已废弃
- 官网 `download_site`：`https://spider.game.quanttide.com/`（打 `v*` tag 走 OSS + CDN 发布）

## 商店文案

**游戏名称**：量潮蜘蛛纸牌

**游戏类型**：`casual`（休闲）

**游戏简介**（字段 `description`）：

> 104 张牌摆成十列，每列最上面一张翻开。把牌挪到比它大 1 的那张上，凑齐同花色 K 到 A 连成一串，这一摞自动收走，收满 8 摞就赢。按住一串连着的牌能整串拖走，卡住有提示，走错能撤销，五轮发牌里自己找出路。默认单花色最轻松，想加难度可选两种、四种花色；进度存在本地，随时放下，下次接着玩。

**开发者的话**（字段 `developer_message`，不得出现 AI 字样）：

> 我们是量潮游戏。蜘蛛纸牌是很多人在电脑上学会的第一款纸牌：一个人、一副牌，一下午就过去。我们把它收进一页网页——打开就是一局，不用装也不用等；牌跟手，放错会弹回来，撤销和提示都在手边，收满一摞时那声脆响还是老样子。留给自己的三分钟，也留给家里人。

**首页推荐素材**（字段 `promotion_material_type`）：`BANNER_4`（宣传图）

**首页推荐语**（字段 `promotion_text`，**上限 25 字**）：

> 十列百零四张牌，收满八摞就赢

iOS 覆盖字段（名称/简介/图标/截图）全部留空，跟随安卓。

## 素材

文件与做法在应用仓 `docs/intro/`（`README.md` 列规格，`npm run intro` 一条命令重出），本文件只记取值要点：

- 图标：一张牌背 + 一张黑桃牌斜放在绿呢上，无文字、满幅不透明；`assetId 1424307`
- 宣传图（16:9）与 1:1 宣传图：左侧「量潮」品牌行 + 金底描边「蜘蛛纸牌」大字 + 金线，右侧四列（1:1 三列）牌局；`assetId 1424318` / `1424329`（2026-12-15 重出重传，见下）
- 四张截图：① 开局满盘 ② 拖一整串牌（跟手层、源位虚影、目标列绿框）③ 提示高亮与绿框 ④ 收满 8 摞结算卡；`assetId 1424350 / 1424355 / 1424362 / 1424370`
- 实机录屏：难度菜单 → 开局 → 提示连拖三步 → 发牌 → 撤销 → 收满 8 摞结算，18.9 秒，720×1280，视口与成片同尺寸（画面占比 100%）；`videoId 6258071`
- **机审教训（2026-12-15 实测）**：首版宣传图把游戏名排成一行白色粗体，`precheck-review` 虽零 blocker，但 `preaudit_status=rejected`，意见是「标题文字直接使用基础默认字体、未做美术与排版设计」。改成品牌行 + 金底描边大字 + 金线 + 暗底衬托后 `preaudit passed`。标题不能只摆一行字
- 商店名定稿、或界面一改，素材全部重出再提审

## 资质（字段与值）

| 项 | 值 | 状态（2026-12-15） |
|----|-----|-----|
| 包体类型 `package_types` | `["h5"]` | 创建时已选，读回 `declared_package_types=["h5"]` |
| 发布意图 `release_intent` | `launch`（正式上线） | 已存 |
| 需联网 `is_internet_required` | `true`（H5 包由平台托管、每次加载走网络；对局本身零外发请求） | 已存，`unknown_facts` 清空 |
| 内购 `has_in_app_purchase` | `false`（无内购 → 免版号，`game-license` 为 optional） | 已存 |
| 文字剧情模拟 `has_text_story_simulation` | `false` | 已存 |
| AI 内容 `has_ai_content` | `false` | 已存 |
| IP 授权 `has_ip_authorization` | `false`（原创纸牌玩法，无 IP 引用） | 已存 |
| AI 接入声明 | `provide_aigc_service=false`、`package_types=["h5"]`，无证明文件 | **approved**（审核单 `523760`） |
| 适龄分级 `age_grade` | `8`（无计时、无内购、无社交、无对抗，按 8 报） | **approved**（审核单 `523760`） |
| 隐私合规 | 「不处理个人信息」声明：代码里只有 `localStorage` 存档，无 fetch/XHR/cookie/外部请求；`save-mini-app-no-processing-draft` → `prepare-mini-app-privacy`（`version_id=841470`，扫描 `has_limitations=false`）→ `submit-mini-app-privacy` | **reviewing**（审核单 `34965`） |
| 防沉迷 | `anti_addiction_read=true`、`anti_addiction_status=2`、`anti_addiction_zxb=false`；H5 在容器内启动，实名与时长由平台负责 | 已存（optional，未单独提审） |
| 广告 | 未接。游戏无广告位；要接再走 `mini-app-ad get-config --dev-id 555709 --app-id 1167518` 取竖屏 `space_id` | — |
| 前置备案 | 未办。官方要求上线前完成、全程约 20 个工作日；`get-assessment` 当前把 ICP 列为 optional（小游戏域），预检列为 blocker 时再倒排启动 | — |

## 包体与分发

- 构建：`npm run pack:taptap`（或 `node scripts/pack-taptap.mjs <版本名>`）→ `dist-taptap/qtgame-spider/index.html` + `qtgame-spider-taptap-<版本名>.zip`；包是 `src/index.html` 的原样搬运，无注入、无构建
- zip 结构：根下**只有一个游戏文件夹**（`qtgame-spider/`），`index.html` 在该文件夹第一层
- 首版包：`h5VersionId 841470`、`h5PackageId 313212`、`artifactId 358633`，主包位已绑（`select-package` 后 `version_id 1498663`）
- 屏幕方向：竖屏（平台字段 `screen_orientation=1`）
- 分发状态：Android `4` / iOS `0`（标签均为「正式上线」，即提供游玩）；置为提供游玩触发的实机录屏与 1:1 宣传图两项必填已备
- 发布档期：`release_schedule=immediate`
- 提审：`prepare-review-snapshot` → `precheck-review`（零 blocker、`preaudit passed`）→ `submit-review --idempotency-key spider-submit-1`，`V-20261215` 状态 **reviewing**（2026-12-15 提交）

## 更新发版（下次更新照此执行）

1. 先定本批次版本名（本地 zip 名），后面的幂等键从它派生；平台侧版本号 `V-YYYYMMDD` 由平台生成，不手填
2. 改 `src/` → 界面定稿 → `npm test` 过 → `npm run intro` 重出全部素材（截图与录屏随界面变，先定稿再录）→ `npm run pack:taptap`
3. `taptap-cli upload-h5-package <zip> --app-id 1167518 --dev-id 555709 --screen-orientation 1 --dry-run`，`archive_preflight.violations` 为空再 `--yes`（上传会自动生成未发布草稿，无需 `create-draft`）
4. `app list-packages` 读 `package_slots.main.expected`，`select-package` 换绑主包位（缺草稿直接 422，上传成功 ≠ 绑定）
5. 素材：`taptap-cli upload <图> --idempotency-key <键>`、`upload-video <片> --scene gameplay_demo_video`；资料字段 `app save-changes`（read-before-write：`app get-module` 取 `current_value` 当 `expected`，图片值带 `url` + `info` 五项，info 直接用 `upload` 的返回；图标字段的 `expected` 是**默认图标对象**不是 null）
6. 分发状态有变动才写 `region_flag_android/ios`（H5 可选 android `[1,3,4]`、iOS `[1,3,0]`）
7. 资质有变动才办：写材料前先 `qualification get-assessment` 取 `snapshot` 当 `expected_snapshot`，每次写完必须重读再提交
8. `app prepare-review-snapshot` → `app precheck-review --data '{"release_schedule":{"kind":"immediate"}}'`（不带 idempotency-key）→ `app submit-review`（带 `--idempotency-key`）
9. 提审后 `app list-versions --page-all` 读回状态；首审预计 1–3 日，更新版本预计 1 日内
10. 一天只走一条发版链：草稿位只有一个，审核中的版本会把第二条挡在外面

## 幂等键

每次写操作都要带，键从本批次版本名派生，**不带日期**：`h5-<版本>-1`、`draft-<版本>-1`、`review-<版本>-1`、`assets-<版本>-1`。日期键会让同一天第二版被当成第一版的重试（CLI 原样返回上一版 id，`ok: true` 却什么都没上传）。

首版实际用的键：`spider-create-1`、`spider-bind-main-1`、`spider-icon-1`、`spider-banner4-1/-2`、`spider-square-1/-2`、`spider-shot1..4-1`、`spider-store-1`、`spider-assets-1/-2`、`spider-platform-1`、`spider-qfacts-1`、`spider-qai-1`、`spider-age-1/-2`、`spider-agesub-1`、`spider-qaisub-1`、`spider-qpriv-1`、`spider-qprivprep-1`、`spider-qprivsub-1`、`spider-qad-1`、`spider-precheck-1`（实际未用）、`spider-submit-1`。

## 查询

- 版本状态：`taptap-cli app list-versions --app-id 1167518 --dev-id 555709 --page-all`（或开发者中心「版本记录」）
- 资料体检：`taptap-cli app analyze-status --app-id 1167518 --dev-id 555709`
- 资质状态：`taptap-cli qualification get-assessment`、`get-mini-app-privacy-progress`
- 自测二维码：`taptap-cli test-qr-code --app-id 1167518 --dev-id 555709 --data '{"package_id":841470}' --output <png>`（提审包与自测包分开）
- 图片素材重复上传会撞限流：`upload` 每 App 每分钟 10 次、每秒 1 次，批量传逐张隔 8 秒

## 未填的可选项

- 社群三件套 `chatting_*`：未填（须三项同填或同空）
- 商店标签：物料发布前不可配，发布后到开发者中心补
- 宣传片 `trailer`：未填（选填）
- iOS 覆盖字段：全部留空，跟随安卓
