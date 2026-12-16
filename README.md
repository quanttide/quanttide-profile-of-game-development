# quanttide-profile-of-game-development

量潮游戏研发档案。按项目存放上架与更新要填写的资料表——文案、素材规格与做法、资质取值、包体与分发配置、更新发版步骤，值可直接复用。通用规则的单一事实源是量潮游戏研发图书馆（data/library/taptap），规格与代码的事实源在领域仓 quanttide-game，本仓不复制。

## 目录结构

按项目一目录，项目内按事项一文件；领域级档案放根 index：

- [index.md](index.md) —— 游戏领域档案：定位（娱乐与学习结合、严肃游戏）、主题（战棋、模拟经营）
- [qtgame-tycoon/](qtgame-tycoon/) —— 量潮模拟经营游戏（商店名「摆摊串串火锅」）
  - [taptap.md](qtgame-tycoon/taptap.md) —— TapTap 上架资料（应用标识、商店文案、素材、资质、包体与分发、更新发版、查询、未填项）
- [qtgame-onet/](qtgame-onet/) —— 量潮连连看（商店名同游戏名）
  - [taptap.md](qtgame-onet/taptap.md) —— TapTap 上架资料（App ID 1140579、商店文案、素材要点、资质取值与审核单、包体与分发、更新发版）
- [qtgame-love/](qtgame-love/) —— 量潮恋爱游戏（原型「咖啡厅重逢 · 互动小说」，商店名待定）
  - [taptap.md](qtgame-love/taptap.md) —— TapTap 上架资料（已填原型取值与文案草稿；App ID、素材、资质提交等待定）
- [qtgame-spider/](qtgame-spider/) —— 量潮蜘蛛纸牌（商店名「量潮蜘蛛纸牌」）
  - [taptap.md](qtgame-spider/taptap.md) —— TapTap 上架资料（App ID 1167518、首版 V-20261215 审核中，文案与素材取值、资质与审核单、包体与分发、更新发版）
- [qtgame-2048/](qtgame-2048/) —— 量潮 2048（商店名「量潮 2048」）
  - [taptap.md](qtgame-2048/taptap.md) —— TapTap 上架资料（App ID 1169533、首版 V-20261216 未发布，文案与素材取值、资质与审核单、包体与分发、更新发版）

## 文档分工

- [AGENTS.md](AGENTS.md) —— 仓库定位、边界与踩过的坑
- [CONTRIBUTING.md](CONTRIBUTING.md) —— 写什么、不写什么、发版后回写什么

## 子模块管理

本仓是档案子仓库，挂载于两处，只在挂载处更新指针：

- 容器仓 quanttide-profile：`domains/game`
- 领域仓 quanttide-game：`data/profile`
