# .vscode

## 1. 项目概述

本目录为 **Visual Studio Code / Cursor** 工作区级配置，仅包含一项与 Git 相关的编辑器设置，用于抑制大仓库下 Git 索引相关的告警。不涉及任何业务功能或对外服务。

## 2. 技术栈

### 前端

无。

### 后端

无。

### 数据库

无。

### 开发工具与运维

- VS Code / Cursor 工作区设置（`settings.json`）

## 3. 项目架构

单文件配置，无模块关系。

## 4. 目录结构

```
.vscode/
├── README.md
└── settings.json
```

## 5. 核心文件说明

### 项目入口文件和配置文件

- `settings.json`：当前内容为 `git.ignoreLimitWarning` 设为 `true`，用于允许 Git 扩展在文件数量较多时减少限制提示（具体效果以编辑器版本为准）。

### 核心业务逻辑实现

无。

### 数据模型和 API 接口

无。

### 关键组件和服务模块

无。
