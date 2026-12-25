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

## 4. 客户端发版与原地覆盖更新

后续所有带客户端（Windows `.exe` / Android `.apk`）的软件，均默认内置 **自动检查更新 + 原地覆盖更新**：

- **统一发布源**：通过 GitHub Releases 发布安装包（`.apk` / `-setup.exe`）与 `SHA256SUMS.txt`，客户端启动时自动检查 `releases/latest`（并在「设置」页提供手动检查入口），发现新版弹窗提示下载并校验 SHA-256 后原地覆盖安装。
- **数据只留本地、更新只覆盖客户端（强制）**：
  - 所有用户数据（数据库、配置、密钥、历史记录、文件等）**只保留在用户自己的设备本地**，不上传云端；
  - 客户端设计必须确保**更新只覆盖客户端程序本身，完整保留原有本地数据**（Android 使用固定签名 Keystore 保证覆盖安装不丢数据；Windows 安装器不清理用户数据目录，且数据库/配置迁移保持向后兼容）。
