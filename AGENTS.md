# AGENTS.md — 游戏研发档案工作指南

本文档为在 **quanttide-profile-of-game-development**（游戏研发档案）中工作的 Agent 与协作者提供指南。

## 仓库定位

按项目存放上架与更新要填写的资料：文案、素材规格与做法、资质取值、包体与分发配置、更新发版步骤——值可直接复用。通用规则与红线的单一事实源是量潮游戏研发图书馆（`data/library/taptap`），规格、玩法、代码的事实源在领域仓 quanttide-game，本仓两者都不复制。

## 结构

- 项目一目录（`qtgame-tycoon/`），项目内按事项一文件（`taptap.md`）
- 新增项目目录时同步更新 README 的目录结构

## 提交与推送

- 子仓独立提交推送；挂载点两处（容器仓 `domains/game`、领域仓 `data/profile`），指针更新在挂载处完成
- 提交后默认推送到远端
