# qtgame-onet · TapTap 上架资料

上架、更新 TapTap 时要填写的全部资料，值可直接复用。通用规则（通道、物料规格、审核雷区、CLI 要点）的单一事实源是量潮游戏研发图书馆 `data/library/taptap/index.md`，本文件只记本项目的取值，不复制通用规则。整理日期 2026-12-08。

## 应用标识

- 平台：TapTap 小游戏（H5、非关卡、竖屏）
- 应用：量潮连连看，App ID `1140579`
- 开发者：量潮游戏，Dev ID `555709`（认证已通过，认证公函有效期一年、每年更新）
- 版本号规则：`V-YYYYMMDD` 由平台按上传日期生成，CLI 不传（首版 `V-20261208` 审核中），不得与已上线或审核中的版本重复
- 操作通道：官方 `taptap-cli`（`npm i -g @taptap/cli`，设备码扫码登录）

## 商店文案

**游戏名称**：量潮连连看

**游戏类型**：`casual`（休闲）

**游戏简介**（字段 `description`）：

> 48 格水果铺满一盘。点两块一样的，中间能绕两个弯走过就连上，两块一起消掉；路被堵住也还有法子——盘外那一圈空道照样能绕。150 秒里清空 24 对，手越快、连得越紧分越高。卡住了用提示，实在没有能连的，盘面自己洗牌。

**开发者的话**（字段 `developer_message`，不得出现 AI 字样）：

> 这是量潮游戏的第一个小游戏。玩法老得不能再老，我们只做一件事：让它点起来顺手。三分钟一盘，随时能放下，下次接着消。

**首页推荐素材**（字段 `promotion_material_type`）：`BANNER_4`（宣传图）

**首页推荐语**（字段 `promotion_text`，**上限 25 字**）：

> 两块同图两折以内连上就消，三分钟清一盘

iOS 覆盖字段（名称/简介/图标/截图）全部留空，跟随安卓。

## 素材

文件与做法在应用仓 `docs/intro/`（`README.md` 列规格，`npm run intro` 一条命令重出），本文件只记取值要点：

- 图标：四块水果的 2×2 方阵，无文字、满幅不透明；上传后 `assetId` 1276882
- 宣传图（16:9）：左侧「量潮」/「连连看」两行游戏名，右侧盘面；**预检会核标题文字，只写「连连看」会被判「缺量潮」**（首轮就栽在这里，2026-12-08 实测）
- 1:1 宣传图：同一套图换成 3×4 盘面，标题同样要写全名
- 四张截图：① 开局满盘 ② 消掉几对、一块点中高亮 ③ 提示高亮两块 ④ 清空结算卡
- 实机录屏：一局走完（开局 → 连消 → 提示 → 洗牌 → 清空 → 结算），19 秒，720×1280

## 资质（字段与值）

| 项 | 值 |
|----|-----|
| 包体类型 `package_types` | `["h5"]` |
| 发布意图 `release_intent` | `launch`（正式上线） |
| 需联网 `is_internet_required` | `true` |
| 内购 `has_in_app_purchase` | `false`（无内购 → 免版号，`game-license` 从 unknown 降为 optional） |
| 文字剧情模拟 `has_text_story_simulation` | `false` |
| AI 内容 `has_ai_content` | `false` |
| IP 授权 `has_ip_authorization` | `false` |
| AI 接入声明 | `provide_aigc_service=false`、`package_types=["h5"]`，无证明文件；2026-12-08 提交，审核单 515655 |
| 适龄分级 `age_grade` | `12`（有计时与排位机制，按 12 报，与 tycoon 同档）；2026-12-08 提交，审核单 515655 |
| 隐私合规 | 「不处理个人信息」声明：代码里只有 localStorage 存档，无 fetch/XHR/cookie/外部请求；`save-mini-app-no-processing-draft` 存草稿 → `prepare-mini-app-privacy`（`version_id` 用 H5 包 `747070`，扫描 `has_limitations=false`）→ `submit-mini-app-privacy`；审核单 29194，审核中 |
| 防沉迷 | `anti_addiction_read=true`、`anti_addiction_status=2`（已接入 TapTap SDK）、`anti_addiction_zxb=false`；H5 在容器内启动，实名与时长由平台负责。草稿已存，未单独提审（该项 optional） |
| 前置备案 | 未办。官方要求上线前完成、全程约 20 个工作日；预检列为 blocker 时再倒排启动 |

## 包体与分发

- 构建：`node scripts/pack-taptap.mjs <版本号>` → `dist-taptap/qtgame-onet/index.html` + `qtgame-onet-taptap-<版本号>.zip`
- zip 结构：根下**只有一个游戏文件夹**（`qtgame-onet/`），`index.html` 在该文件夹第一层
- 屏幕方向：竖屏（平台字段 `screen_orientation=1`）
- H5 版本 ID：`747070`（包体 ID `275267`，上传任务 `3b5fbab7-7026-4d43-b9c1-c063ecf4c00a`）
- 分发状态：Android / iOS 均置「提供游玩」（H5：android=4、ios=0）；置为提供游玩触发实机录屏与 1:1 宣传图两项必填，已备
- 发布档期：立即上线（`release_schedule=immediate`）

## 更新发版（下次更新照此执行）

1. 先定本批次版本号（`V-YYYYMMDD` 由平台生成，本地 zip 名随便给一个不撞车的），后面的幂等键从它派生
2. 改 `src/` → 界面定稿 → `npm run intro` 重出全部素材（截图与录屏随界面变，先定稿再录）→ `node scripts/pack-taptap.mjs <版本>`
3. 打 zip 后先 `taptap-cli upload-h5-package <zip> --app-id 1140579 --dev-id 555709 --screen-orientation 1 --dry-run`，`archive_preflight.violations` 为空再 `--yes`
4. 没有未发布草稿时先 `app create-draft`，再 `app list-packages` 读 `package_slots.main.expected`，最后 `select-package` 换绑主包位
5. 资料或素材有变动才 `app save-changes`（read-before-write；图片值带 `url` + `info` 五项，info 直接用 `taptap-cli upload <png>` 的返回）
6. `app prepare-review-snapshot` → `app precheck-review` → `app submit-review`，三步都带 `--idempotency-key`
7. 提审后用 `app list-versions --page-all` 读回状态

## 幂等键

每次写操作都要带，键从本批次版本号派生，不要带日期：`h5-<版本>-1`、`draft-<版本>-1`、`review-<版本>-1`、`assets-<版本>-1`。

首版实际用的键是 `onet-create-1`、`onet-store-1`、`onet-platform-1`、`onet-bind-main-1`、`onet-qfacts-1`、`onet-qai-1`、`onet-qage-1`、`onet-qpriv-1`、`onet-qprivsub-1`、`onet-qad-1`、`onet-assets-2`、`onet-submit-1`。

## 查询

- 版本状态：`taptap-cli app list-versions --app-id 1140579 --dev-id 555709`（或开发者中心「版本记录」）
- 资质状态：`taptap-cli qualification get-assessment`、`get-mini-app-privacy-progress`
- 图片素材重复上传会撞限流：`uploadImage` 每 App 每分钟 10 次、每秒 1 次，批量传的时候逐张隔 8 秒

## 未填的可选项

- 广告变现：未接。若要接，走 `mini-app-ad get-config --dev-id 555709 --app-id 1140579` 取竖屏 `space_id`
- 官网 `download_site`：未填（官网见 onet.game.quanttide.com）
- 社群三件套 `chatting_*`：未填（须三项同填或同空）
- 商店标签：物料发布前不可配，发布后到开发者中心补
