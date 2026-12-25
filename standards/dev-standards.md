# 个人开发规范

> 原则：**少而稳、一眼能看懂**。只记录已验证、会长期遵守的约定。

---

## 1. 命名规范

- **统一使用 `PascalCase`**：目录名、GitHub 仓库名、项目主名称保持一致（如 `DeepStudy`、`PCKit`、`AiRecordsView`）。
- **系列前缀**：
  - `Deep*`：内容、学习、跨端效率应用（`DeepStudy`、`DeepRead`、`DeepSend`、`DeepFeed`）
  - `*Kit`：Windows 系统与硬件工具（`PCKit`、`ScreenKit`）
  - 独立工具：辨识度高的简洁英文名（`QuickNote`、`BatteryLens`、`Reash`）
- **产物与素材隔离**：模型权重、训练脚本包等非软件工程不放在主项目目录下。

## 2. 仓库标签（Topics）

不加多余前缀，只用简短小写词，每个仓库 **1~3 个** 即可：

| 维度 | 可选标签 |
| :--- | :--- |
| 系列 | `deep`、`kit` |
| 平台 | `windows`、`android`、`web` |
| 特性 | `ai` |

## 3. 新项目上线 Checklist

新建或整理一个项目时，按顺序勾完这 4 步：

- [ ] **补齐 `.gitignore`**：忽略构建产物、依赖目录与本地大文件（`*.exe`、`node_modules/`、`.app-data/` 等）
- [ ] **推上 GitHub**：按需建 Private/Public 仓，保持本地目录名与仓库名一致
- [ ] **打上简洁 Topics**：参考上方标签表，1~3 个即可
- [ ] **收录进导航页**：在 [`booeq/booeq` README](../README.md) 对应分组中加一行记录
