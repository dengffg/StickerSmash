## 项目简介

StickerSmash 是一个使用 Expo 与 React Native 构建的跨平台示例应用，演示从相册选取图片、添加可拖拽/缩放/旋转的贴纸（Sticker），并将合成后的图片导出或保存到本地的完整流程。项目采用 `expo-router` 进行文件式路由，支持 iOS、Android 与 Web 运行。

## 主要功能

- 选择图片：从系统相册选择图片作为画布背景。
- 贴纸编辑：
  - 添加/删除贴纸
  - 拖拽、缩放、旋转贴纸
  - 贴纸层级管理（置顶/覆盖）
- 画布预览与导出：
  - 将画布视图转为图片
  - 保存到系统相册（移动端）
- 多端支持：在 iOS/Android/Web 上以一致的方式体验与调试。

注：以上为典型 StickerSmash 流程能力概述，具体可在 `app/` 目录内查看页面与组件实现。

## 技术栈与第三方依赖

- 应用框架与基础

  - **expo (~53.x)**: 开发、打包与多端运行环境
  - **react (19.x)** / **react-native (0.79.x)**: UI 框架与原生渲染
  - **expo-router (~5.x)**: 基于文件的路由系统
  - **react-native-web (~0.20.x)** / **react-dom (19.x)**: Web 端支持

- UI 与交互

  - **@expo/vector-icons**: 常用图标库
  - **@react-navigation/native / @react-navigation/bottom-tabs / @react-navigation/elements**: 导航与 Tab 结构
  - **react-native-gesture-handler / react-native-reanimated**: 手势与高性能动画（用于拖拽/缩放等交互）
  - **react-native-safe-area-context / react-native-screens**: 安全区域 & 原生屏幕容器
  - **expo-status-bar / expo-system-ui / expo-constants**: 状态栏、系统 UI 与常量
  - **expo-haptics**: 触觉反馈
  - **expo-blur**: 毛玻璃/模糊效果

- 媒体与导出

  - **expo-image / expo-image-picker**: 高性能图片组件与相册选取
  - **expo-media-library**: 保存图片到系统图库（移动端）
  - **react-native-view-shot**: 将 React Native 视图截图为图片
  - **dom-to-image**: Web 端将 DOM 转为图片

- 其他
  - **expo-linking / expo-web-browser**: 深链与内置浏览器
  - **expo-font / expo-splash-screen / expo-symbols**: 字体加载、启动屏、符号资源

开发依赖（局部）

- **@babel/core**: Babel 编译
- **eslint / eslint-config-expo**: 代码质量与风格检查
- **typescript**: 类型支持

依赖版本请以 `package.json` 为准。

## 目录结构（简要）

- `app/`: 基于 `expo-router` 的页面与路由
- `assets/`: 图片、图标等静态资源
- `app.json`: Expo 应用配置（图标、启动屏、平台配置等）
- `package.json`: 依赖与脚本

项目还包含 `app-example/` 示例目录，配合脚本可快速获得空白项目结构。

## 本地运行

前置条件：

- Node.js (建议 LTS) 与 npm
- 安装 Expo CLI（可选）
- iOS 需安装 Xcode（模拟器），Android 需安装 Android Studio（模拟器）

安装依赖：

```bash
npm install
```

启动项目（选择其一或并行）：

```bash
# 通用启动（会弹出 Dev 工具）
npx expo start

# 直接启动到 Android 模拟器或已连接真机
npm run android

# 直接启动到 iOS 模拟器（macOS）
npm run ios

# 启动 Web 端
npm run web
```

启动后可通过：

- Expo Go（手机扫码）
- Android 模拟器 / iOS 模拟器
- Web 浏览器
  进行调试与预览。

## 构建与发布（概览）

本项目默认使用开发服务器进行调试。如需构建发布包，建议参考 Expo 官方文档使用 EAS：

- 文档：`https://docs.expo.dev/build/introduction/`

## 常见问题

- iOS/Android 模拟器无法连接开发服务器：

  - 确保手机/模拟器与电脑在同一网络
  - 切换连接模式（隧道/本地）
  - 检查防火墙与代理

- Web 端截图/导出异常：
  - 浏览器跨域或渲染限制导致，尝试使用 `react-native-view-shot`（原生端）或确保资源同源

## 许可证

本示例仅用于学习与演示，未附带明确许可证时默认遵循仓库根目录的许可约定或内部使用规范。
