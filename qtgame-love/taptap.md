# qtgame-love · TapTap 上架资料

上架、更新 TapTap 时要填写的全部资料，值可直接复用。当前游戏是单文件互动小说原型（`apps/qtgame-love/src/index.html`，已部署到 `https://love.game.quanttide.com/`），尚未创建 TapTap 应用；标「待定」的值补齐后才能复用。通用规则（通道、物料规格、审核雷区、CLI 要点）的单一事实源是量潮游戏研发图书馆 `data/library/taptap/index.md`，玩法与意图的事实源是领域仓 `apps/qtgame-love/`（README、`docs/forms.md`）与创始人意图仓 `qtgame-love/index.md`，本文件只记本项目取值，不复制三者。整理日期 2026-11-29。

## 应用标识

- 平台：H5 小游戏（单文件 `index.html`，产物即源码，无构建步骤；竖屏）
- 应用：qtgame-love，原型名「咖啡厅重逢 · 互动小说」（`index.html` 的 title）；**商店名待定，命名归用户**
- 开发者：量潮游戏，Dev ID 与认证状态见 `../qtgame-tycoon/taptap.md`（同一认证主体）
- 版本号规则：应用创建后按 H5 平台口径 `V-YYYYMMDD`，不与已上线或审核中的版本重复
- 操作通道：官方 `taptap-cli`；MCP 上传通道已废弃（规则见 library）
- 官网 `download_site`：应用创建后填 `https://love.game.quanttide.com/`（push main 自动发布，见领域仓 `.github/workflows/deploy-site.yml`）

## 商店文案（草稿）

**游戏名称**：待定（项目 qtgame-love）

**游戏类型**：待定（候选 `casual`；平台枚举确认后填）

**游戏简介**（字段 `description`）：

> 春雨落在咖啡厅的玻璃上。你们隔着一张桌子，坐了十年——他手机里攒着几十张看不清脸的照片，她攥着那句没说出口的话。推不推门、坐不坐下、叫不叫出那个藏在心里的名字，都由你选；选完当场给回应，冷场也是回应。她和他各走一遍，才看得见这十年两个人的不同。勇气与心意都不写明数值，只让你看见结果。两种视角，三种结局。

**开发者的话**（字段 `developer_message`，不出现 AI 字样）：

> 我们是量潮游戏。这款游戏改编自创始人写的三部曲：校园是前传，职场是正传，重生是 if 线。小说读者一直坐在全知席上，看着两个人靠近；我们想把你放进当事人的位置——只给你主角知道的事，只让你做主角会做的选择。攒了十年的照片、推门前那三秒，这些还没落定的东西，比结局更值得走一遍。

**首页推荐素材**（字段 `promotion_material_type`）：待定

**首页推荐语**（字段 `promotion_text`，上限 25 字）：

> 推不推门，坐不坐下，这十年由你开口

iOS 覆盖字段（名称/简介/图标/截图）：计划留空，跟随安卓（与 tycoon 一致）。

## 素材

规格、数量与审核红线见 library「物料」，本文件不复制；本项目取值如下。

| 素材 | 做法 |
|------|------|
| 图标 `icon` | 待定（视觉归用户；原型已有雨窗咖啡厅场景可作来源） |
| 宣传图 `banner_4` | 待制作；用原型「推门」一幕排游戏名，游戏名定后落字 |
| 实机截图（≥3 张） | 待制作；无头 Chrome 截真实流程：开场雨窗 → 推门选择 → 毛巾/两杯咖啡 → 结局（她、他各一） |
| 1:1 宣传图 `square_promo_image` | 待制作（上传竖版录屏后变必填）；主体与横版一致 |
| 实机录屏 `gameplay_demo_video` | 待制作；录「选视角 → 推门 → 结局」，竖版 MP4/H.264，规格见 library |

**素材来源**：`assets/comic/page1–4.png` 已补齐，取自 quanttide-create 的「咖啡厅重逢」分镜（4 页 10 镜）；截图与录屏可直接用真实画面，不再只剩渐变。

## 资质（字段与值）

| 项 | 值 |
|----|-----|
| 包体类型 `package_types` | `["h5"]`（单文件静态页；若上架 TapTap 走 H5） |
| 发布意图 `release_intent` | `launch`（计划正式上线；应用未创建） |
| 需联网 `is_internet_required` | 待确认（原型代码无 fetch/XHR/cookie；按平台口径填） |
| 内购 `has_in_app_purchase` | `false`（无内购计划 → 免版号） |
| 文字剧情模拟 `has_text_story_simulation` | `true`（她/他双视角分支叙事，对应形态 1） |
| AI 内容 `has_ai_content` | `false`（当前原型无 AI 内容；若采纳形态 5 须重填并走 AI 声明） |
| IP 授权 `has_ip_authorization` | `true` —— 已获创始人授权（事实源：创始人意图仓 `qtgame-love/index.md`） |
| AI 接入声明 | 当前 `provide_aigc_service=false`；若改形态 5 再按 library 补证明文件 |
| 适龄分级 `age_grade` | 待定（恋爱情感叙事，预计 12；提交审核通过才生效） |
| 隐私合规 | 原型不处理个人信息（代码核实：无 fetch/XHR/cookie、无本地存档）；建应用后按 library 路径办理 |
| 前置备案 | 未办；官方要求上线前完成，全程约 20 个工作日（规则见 library） |

## 包体与分发

- 构建：无（`src/index.html` 即产物）；若上 TapTap，zip 根下唯一 `qtgame-love/` 文件夹，`index.html` 在该文件夹第一层（规则见 library）
- 屏幕方向：竖屏，平台字段 `screen_orientation=1`（原型 `#app` max-width 520px）
- 分发状态：未配置；置「提供游玩」会触发实机录屏与 1:1 宣传图必填（见 library）
- 发布档期：未提审；建应用后按 tycoon 的 `immediate` 口径办理

## 更新发版（建应用后照此执行）

1. 改 `apps/qtgame-love/src/index.html` → push main 自动发布官网（现有 workflow）
2. TapTap 包：把 `index.html` 放进 zip 根下唯一 `qtgame-love/` 文件夹，无构建步骤
3. 版本号用当天 `V-YYYYMMDD`（避开已上线/审核中的版本）；当前应用未创建，无版本号
4. 登录、上传、换绑主包、资料保存、预检、提审、自测的命令族见 `../qtgame-tycoon/taptap.md`「更新发版」，替换 app-id 与包名
5. 形态若从 1 + 2 改到含 LLM 的形态 5，先重填「资质」表的 AI 项再提审

## 查询

- 应用未创建，无 App ID、版本号与媒体资产 ID
- CLI 查询命令族（版本状态、资质状态、视频审核）见 `../qtgame-tycoon/taptap.md`「查询」

## 未填的可选项

- 商店名、游戏类型、图标/宣传图/截图/录屏、首页推荐素材、iOS 覆盖字段
- App ID、版本号、发布档期、适龄分级、隐私合规提交
- 社群三件套 `chatting_*`：未填（须三项同填或同空）
- 商店标签：发布后到开发者中心补
- 宣传片 `trailer`：未填（选填）
