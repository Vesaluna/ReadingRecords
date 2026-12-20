**Language / 语言:** [English](../README.md) · **简体中文** · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# 阅读记录 (Reading Records) 项目文档

本项目是一款基于 iOS 平台开发的数字化阅读管理工具，旨在为用户提供高效、私密的阅读进度追踪与数据管理方案。系统采用 Apple 最新的 SwiftUI 框架与 SwiftData 持久化引擎构建，遵循 MVVM 架构设计模式。

### 1. 项目概述
* **开发日期**: 2026年4月18日至2026年4月25日
* **核心目标**: 解决用户在多书籍阅读过程中进度难量化、数据易丢失的问题。

### 2. 技术栈与环境要求

#### 2.1 技术规格
* **编程语言**: Swift 5.10
* **界面框架**: SwiftUI
* **持久化层**: SwiftData (Core Data 演进版)
* **导出格式**: JSON (JavaScript Object Notation)
* **通讯组件**: MessageUI (用于邮件反馈系统)

#### 2.2 运行环境
* **IDE**: Xcode 17.0 或更高版本
* **操作系统**: iOS 17.0 或更高版本
* **硬件建议**: iPhone 15 Pro 或以上机型模拟器/真机

### 3. 功能模块说明

#### 3.1 书籍与进度管理
* **结构化存储**: 存储书籍元数据（标题、作者、出版社、ISBN 关联信息）。
* **原子化记录**: 每一条阅读进展都被记录为独立的 `ReadingLog` 对象，系统通过聚合算法实时计算当前页码与百分比进度。
* **级联处理**: 采用 `@Relationship(deleteRule: .cascade)`，确保书籍删除时关联的阅读日志同步销毁，维护数据库引用完整性。

#### 3.2 数据备份与恢复 (Data Portability)
* **导出逻辑**: 将 `[Book]` 对象图完整序列化为 JSON 字符串，并支持通过 `UIActivityViewController` 进行跨设备分享。
* **导入逻辑**: 支持 `.fileImporter` 系统级文件选择，集成安全访问权限管理（Security-Scoped Resources），实现全量数据恢复。

#### 3.3 多语言国际化 (i18n)
* **动态切换**: 独立于系统设置的多语言切换逻辑，支持 **简体中文**、**English**、**Italiano**、**日本語**、**한국어**。
* **资源管理**: 基于 String Catalogs (`.xcstrings`) 实现高精度的词条匹配。

### 4. 项目目录结构

```text
./
├── 阅读记录/                 # 主程序目录
│   ├── ____App.swift       # 应用生命周期入口
│   ├── Models/             # 核心数据模型 (Book, ReadingInsights)
│   ├── Views/              # UI 视图层
│   │   ├── ContentView.swift & MainTabView.swift
│   │   ├── Book/           # 书籍列表、详情编辑及进度组件
│   │   ├── History/        # 阅读历史回顾与标签管理
│   │   ├── Profile/        # 用户设置、数据管理及反馈系统
│   │   └── Statistics/     # 统计图表、成就徽章与时间轴
│   ├── Managers/           # 业务逻辑层 (DataManager, LanguageManager)
│   ├── Resources/          # 本地化字符串 (Localizable.xcstrings)
│   └── Assets.xcassets/    # 静态资源 (应用图标、颜色、占位图)
└── 阅读记录.xcodeproj        # Xcode 工程配置文件
```

### 5. 安装与运行指南
1. **获取源码**:
   ```bash
   git clone https://github.com/Vesaluna/ReadingRecords.git
   ```
2. **启动工程**: 双击项目根目录下的 `阅读记录.xcodeproj` 文件。
3. **配置环境**: 在 Xcode 顶部工具栏选择一个合适的 iOS 17+ 模拟器（推荐 iPhone 15 Pro）。
4. **编译运行**: 按下 `Command + R` 启动应用。

### 6. 开发规范总结
* **性能优化**: 使用 `@Query` 属性包装器实现高效的数据库响应式检索。
* **安全性**: 导入过程中实施严格的类型校验与异常捕获（`do-catch` 机制），防止损坏的 JSON 文件导致程序崩溃。
* **交互规范**: 关键操作集成 `UIImpactFeedbackGenerator` 触感反馈，确保操作的可感知性。

### 7. 参考资料与致谢 (References & Acknowledgments)

在本项目开发及演示文档制作过程中，我们参考了以下开源项目、技术文档及 AI 工具，向相关作者与机构表示诚挚感谢：

#### 7.1 技术文档与语言规范
* **[Swift 官方文档 (中文版)](https://swift.readthedocs.io/zh-cn/latest/)**：本项目核心逻辑、语法规范及工程架构的主要参考来源。
* **[Apple Developer Documentation](https://developer.apple.com/documentation/)**：深入学习了 SwiftUI 框架、SwiftData 数据库管理以及 iOS 系统底层 API 的使用。

#### 7.2 AI 辅助协作
* **[Google Gemini](https://gemini.google.com/)**：作为本项目的 **AI 辅助开发者**，Gemini 在代码重构、多语言本地化翻译（IT/JA/KO）、逻辑漏洞排查及文档编写方面提供了关键支持。
* **[Nano Banana 2 (Gemini 3 Flash Image)](https://gemini.google.com/)**：辅助生成了 App 的原始视觉素材、UI 概念设计及图标草图。

### 8. 许可与申明 (License & Statements)

#### 8.1 开源许可
* 本项目采用 **[MIT License](../LICENSE)** 进行许可。你可以自由地使用、复制、修改和分发本软件，但须保留原始版权声明和许可声明。

#### 8.2 学术申明
* 本项目仅用于 **学术交流** 及 **课程作业提交**。
* 开发者不对因使用本软件而产生的任何直接或间接损失负责。
