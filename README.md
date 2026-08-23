# 🌟 psenY7's VPM Listing Repository

**psenY7 的 VRChat Creator Companion (VCC) & ALCOM 官方插件订阅源**

[![VCC Add Repository](https://img.shields.io/badge/VCC-Add%20Repository-2ea44f?style=for-the-badge&logo=vrchat)](https://pseny.github.io/vpm-repository/)
[![ALCOM Supported](https://img.shields.io/badge/ALCOM-Supported-blue?style=flat&logo=vrchat)](https://alcom.vrcget.app/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Page](https://img.shields.io/badge/Web-VPM%20Listing-orange?style=flat&logo=github)](https://pseny.github.io/vpm-repository/)

---

## 📖 仓库简介 (Introduction)

本仓库是 **psenY7** 专为 VRChat 创作者开发的实用工具与优化插件合集订阅源。  
通过将本仓库添加到 **VCC (VRChat Creator Companion)** 或 **ALCOM**，你可以在任何 Unity 模型工程中随时一键安装、升级与管理以下所有插件。

👉 **[在线 Web 订阅源主页 (一键添加与手动下载)](https://pseny.github.io/vpm-repository/)**

---

## ⚡ 一键添加到 VCC / ALCOM (Quick Install)

### 方式 1：网页端一键添加 (推荐 ⭐)
1. 点击打开：**[psenY7's VPM Listing 网页主页](https://pseny.github.io/vpm-repository/)**。
2. 点击页面顶部的绿色 **`Add to VCC`** 按钮，浏览器将自动唤起 VCC / ALCOM 客户端并确认添加。

### 方式 2：客户端手动添加
在 **VCC** 或 **ALCOM** 客户端中：
1. 进入 **Settings (设置)** -> **Packages (包管理)** 标签页。
2. 点击 **Add Repository (添加仓库)**。
3. 粘贴以下订阅源 URL 并确认：
   ```text
   https://pseny.github.io/vpm-repository/index.json
   ```
4. 进入你的任意 Avatar 工程，即可在插件列表中搜索并一键勾选安装！

---

## 📦 已收录插件清单 (Included Packages)

| 插件名称 | Package ID | 最新版本 | 核心功能简介 | 仓库链接 |
| :--- | :--- | :--- | :--- | :--- |
| **🦴 VRC PhysBone Merger** | `pseny7.vrc.physbone-merger` | `1.2.0` | 纯非破坏性 VRChat 动骨合并与性能优化工具。支持零风险严格策略、智能碰撞体去重、Hierarchy 动骨数量徽章、实时性能等级预测及上传极晚期自动构建。 | [GitHub](https://github.com/psenY/VRCPhysBoneMerger) |
| **📦 VRC Package Inspector** | `pseny7.vrc.packageinspector` | `1.1.0` | UnityPackage 极速免导入资源与动骨分析器。基于零磁盘纯内存管道流引擎，无需解压即可秒速探查包内 Prefab、PhysBone、DynamicBone、材质及层级文件树。 | [GitHub](https://github.com/psenY/VRCPackageInspector) |
| **👗 VRCFury BlendShape Link Helper** | `pseny7.vrc.vrcfury.blendshape-link-helper` | `1.0.0` | 智能 VRCFury BlendShape Link 一键绑定与形态键连线工具。支持 Hierarchy 右键一键绑定、智能识别身体网格、单复数/同义词/前缀自动连线与可视化配置面板。 | [GitHub](https://github.com/psenY/VRCFuryBlendShapeLinkHelper) |
| **🗂️ VRC ND Menu Manager** | `pseny7.vrc.nd-menu-manager` | `1.0.0` | 专为 VRChat 设计的非破坏性改模菜单与状态机生成向导。具备一键批量向导、智能增量追加、3D 隔离渲染视窗及 256 位参数预算监控与诊断中心。 | [GitHub](https://github.com/psenY/VRCNDMenuManager) |

---

## 🛠️ 单独通过 UPM Git URL 安装

如果你不需要添加整个订阅源，也可以在 Unity 的 `Package Manager` -> `Add package from git URL...` 中单独输入以下地址安装对应插件：

- **VRC PhysBone Merger**：
  ```text
  https://github.com/psenY/VRCPhysBoneMerger.git
  ```
- **VRC Package Inspector**：
  ```text
  https://github.com/psenY/VRCPackageInspector.git
  ```
- **VRCFury BlendShape Link Helper**：
  ```text
  https://github.com/psenY/VRCFuryBlendShapeLinkHelper.git
  ```
- **VRC ND Menu Manager**：
  ```text
  https://github.com/psenY/VRCNDMenuManager.git
  ```

---

## 📄 开源许可 (License)

本订阅源及其收录的插件均基于 [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html) 开源。欢迎提交 Issue 或 Pull Request！