# Windows Calculator

一个基于 Vue 3 + Vite 的 Windows10 风格计算器界面，支持标准、单位换算和程序员三种模式。

## 功能

- 标准模式：加减乘除、百分比、倒数、平方、开方、退格、清除、历史记录
- 单位换算：长度、质量、温度换算
- 程序员模式：BIN / OCT / DEC / HEX 显示、位运算、移位、十六进制输入
- 历史记录：仅在标准模式可用，点击按钮弹出

## 开发运行

```bash
npm install
npm run dev
```

启动后，Vite 会在本地提供开发地址，通常是 `http://localhost:5173`。

## 打包

```bash
npm run build
```

打包产物会输出到 `dist/` 目录。

## 预览构建结果

```bash
npm run preview
```

## 技术栈

- Vue 3
- Vite
- 纯 CSS 实现界面样式

## 说明

这个项目当前没有引入桌面壳。如果你想把它打包成 Windows 安装包或桌面应用，可以在现有前端基础上继续接入 Electron 或 Tauri。
