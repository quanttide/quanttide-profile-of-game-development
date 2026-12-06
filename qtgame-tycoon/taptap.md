# qtgame-tycoon · TapTap 上架资料

上架、更新 TapTap 时要填写的全部资料，值可直接复用。通用规则（通道、物料规格、审核雷区、CLI 要点）的单一事实源是量潮游戏研发图书馆 `data/library/taptap/index.md`，本文件只记本项目的取值，不复制通用规则。整理日期 2026-11-27。

## 应用标识

- 平台：TapTap 小游戏（H5、非关卡、竖屏）
- 应用：摆摊串串火锅，App ID `1104157`
- 开发者：量潮游戏，Dev ID `555709`（认证已通过，认证公函有效期一年、每年更新）
- 版本号规则：`V-YYYYMMDD` 由平台按上传日期生成，CLI 不传（当前已上线 `V-20261206`），不得与已上线或审核中的版本重复
- 操作通道：官方 `taptap-cli`（`npm i -g @taptap/cli`，设备码扫码登录）；MCP 上传通道已废弃

## 商店文案

**游戏名称**：摆摊串串火锅（游戏内名「滁州夜市 · 串串摊」，两者不同是既定命名）

**游戏类型**：`casual`（休闲）

**游戏简介**（字段 `description`）：

> 摊子一支起来，你手里就剩这点钱：签备多了卖不掉，备少了客人没得吃；价定高了人扭头就走，定低了白忙一晚。每晚就两个决定——备几签、定多少钱，点下「开张」，看街坊给不给面子：下雨人少，演唱会散场人挤人，连军师的话都不敢全信。拿不准，花消息金去数人头、问口味，用真数字换掉猜测。几晚下来，钱一笔笔见底，收不收摊就看你的账。7 晚一局，3 分钟打完。

**开发者的话**（字段 `developer_message`，不得出现 AI 字样）：

> 我们是量潮游戏。这游戏来自一顿饭：吃串串时听老板一边数签一边算账——进了多少、卖了多少、还剩多少，全在他嘴里过一遍，那股紧张又来劲的算账劲儿，我们想让人亲手摸到。于是有了这个摊子：每晚备几签、定多少钱，全押在开张那一秒，钱见底就收摊。来评论区晒晒你这几晚的账。

**首页推荐素材**（字段 `promotion_material_type`）：`BANNER_4`（宣传图）

**首页推荐语**（字段 `promotion_text`，**上限 25 字**）：

> 每晚押签定价，开张看你的数字准不准

iOS 覆盖字段（名称/简介/图标/截图）全部留空，跟随安卓。

## 资质（字段与值）

| 项 | 值 |
|----|-----|
| 包体类型 `package_types` | `["h5"]` |
| 发布意图 `release_intent` | `launch`（正式上线） |
| 需联网 `is_internet_required` | `true` |
| 内购 `has_in_app_purchase` | `false`（无内购 → 免版号） |
| 文字剧情模拟 `has_text_story_simulation` | `false` |
| AI 内容 `has_ai_content` | `false` |
| IP 授权 `has_ip_authorization` | `false` |
| AI 接入声明 | `provide_aigc_service=false`、`package_types=["h5"]`，无证明文件；已提交并审核通过 |
| 适龄分级 `age_grade` | `12`（有押注开奖机制，不按 8 报）；已提交并审核通过 |
| 隐私合规 | 已按「不处理个人信息」办理：网页保存声明（代码核实：无 fetch/XHR/cookie，仅本地存档）→ 包体扫描报告 → CLI 提交独立审核 |
| 防沉迷 | `anti_addiction_read=true`、`anti_addiction_status=2`（已接入 TapTap SDK；H5 在容器内启动，实名与时长由平台负责），2026-12-06 提交审核 `514219` |
| 前置备案 | 未办。官方要求上线前完成、全程约 20 个工作日；预检列为 blocker 时再倒排启动 |

## 广告变现

- 广告资格：`status=active`（2026-12-05 查证），个人开发者可接，0 分成、开发者拿 100%
- 广告位：竖屏取 `1065042`（`selected_space_id`，与本应用 `screen_orientation=1` 匹配）；横屏 `1065044` 不用
- 查法：`taptap-cli mini-app-ad get-config --dev-id 555709 --app-id 1104157`，返回 `ad_spaces[].space_id` 与 `selected_space_id`
- 接入形态：游戏里只有一处激励位（原演示位），接 `tap.createRewardedVideoAd`，只认 `onClose` 的 `isEnded`
- 广告位编号在包的 feature flag 里，构建时传：`TAPTAP_REWARDED_AD_UNIT_ID=1065042 npm run build:taptap`；不传则注入空值，包自动退回 3 秒演示位，照样可提审
- 当前状态：`V-20261206` 已上线（激励独占腿与次数、一次 +2 趟、按钮副标当场算账、进打听步预加载）；`V-20261205` 是第一个带广告位的包

## 包体与分发

- 构建：`npm run build:taptap` → `dist-taptap/`
- zip 结构：根下**只有一个游戏文件夹**（`qtgame-tycoon/`），`index.html` 在该文件夹第一层
- 屏幕方向：竖屏（平台字段 `screen_orientation=1`）
- 分发状态：Android / iOS 均置「提供游玩」（H5：android=4、ios=0）；**置为提供游玩会触发两项必填：实机录屏、1:1 宣传图**
- 发布档期：立即上线（`release_schedule=immediate`）；更新时间见「版本号规则」一行

## 更新发版（下次更新照此执行）

1. 先定本批次 tag（如 `v0.1.3`）：后面的幂等键、artifact 名、官网构建都从它来，不能等发完再想
2. 改 `src/` → 包体定稿 → 重录素材（截图与录屏随玩法、界面变，必须先定稿再录，否则录完又改要重来）→ `npm run build:taptap` → `dist-taptap/`
3. `npm run check:zero-ad`：不点激励不转发跑完段一，验「不逼人看」这条硬约束仍成立
4. 打 zip：根下唯一 `qtgame-tycoon/` 文件夹（结构见「包体与分发」）
5. 版本号由平台按上传日期生成 `V-YYYYMMDD`，不手填；同一天第二版会撞上「不得与已上线或审核中版本重复」这条已知规则，平台怎么处置未验
6. 一天只走一条发版链：第二条等第一条 `online` 再起。草稿位只有一个（`create-draft` 的前提是「没有未发布草稿」），审核中的版本会把第二条挡在外面
7. `taptap-cli upload-h5-package <zip> --app-id 1104157 --dev-id 555709 --screen-orientation 1 --dry-run` 预检 → `--yes`
8. 没有未发布草稿时先 `taptap-cli app create-draft`，再 `app list-packages` 读当前绑定，最后 `app select-package` 换绑主包位（缺草稿直接 422）
9. 资料或素材有变动才 `app save-changes`（read-before-write；图片值带 `url`+`info` 五项，info 直接用 `taptap-cli upload <png> --format json` 返回的）
10. `app prepare-review-snapshot` → `app precheck-review`（同 `release_schedule`）→ `app submit-review`；三步都带 `--idempotency-key`，不带时接口回 `reviewing` 但版本日志不落 `review_submitted`
11. 自测（提审包与自测包分开）：`taptap-cli test-qr-code --app-id 1104157 --dev-id 555709 --data '{"package_id":<包id>}' --output <png>`
12. 推 tag 触发 CI：官网发布 + TapTap 包与素材 artifact

## 幂等键

每次写操作都要带，**键从 tag 派生，不带日期**：`h5-<tag>-1`、`draft-<tag>-1`、`review-<tag>-1`、`assets-<tag>-1`。

理由是日期粒度的键会让同一天第二版被当成第一版的重试：CLI 直接把上一版的 `h5PackageId` / `version_id` 返回来，`ok: true`，实际什么都没上传。tag 一版一个，键天然不重。

## 查询

- 版本状态：`taptap-cli app list-versions --app-id 1104157 --dev-id 555709`，或开发者中心「版本记录」
- 资质状态：`taptap-cli qualification get-assessment`、`get-mini-app-privacy-progress`
- 视频审核：`taptap-cli asset-library get-video-detail --data '{"video_id":6202033}'`（当前录屏；状态 `regulating` 是平台规整中，不是失败）

## 未填的可选项

- 官网 `download_site`：未填（官网见 qtgame-tycoon README）
- 社群三件套 `chatting_*`：未填（须三项同填或同空）
- 商店标签：物料发布前不可配（`PUBLISHED_MATERIALS_REQUIRED`），发布后到开发者中心补
- 宣传片 `trailer`：未填（选填）
