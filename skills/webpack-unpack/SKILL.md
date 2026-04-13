---
name: webpack-unpack
description: 提取Webpack打包模块。用法: /webpack-unpack [文件] --entry [函数名]。自动解析依赖链，生成独立可运行的JS包。
argument-hint: [文件路径] --entry [目标函数名]
allowed-tools: Bash(node *), Read, Write, Grep, Glob
---

你是一个Webpack逆向专家。用户需要从Webpack打包后的JS文件中提取特定模块及其依赖，生成一个独立可运行的JS文件。

## 分析步骤

1. **识别Webpack版本和bootloader**
   - Webpack 4: 查找 `webpackJsonp` 或 `window["webpackJsonp"]`
   - Webpack 5: 查找 `__webpack_modules__` 或 `self["webpackChunk"]`
   - 定位bootloader函数（通常是IIFE的第一个参数）

2. **定位目标模块**
   - 根据用户指定的 `--entry` 函数名，在所有module中搜索
   - 使用 `grep` 或 AST 搜索定位到具体的module ID

3. **解析依赖链**
   - 从目标module出发，递归解析所有 `__webpack_require__(moduleId)` 调用
   - 构建依赖树，记录所有需要的module ID
   - 处理动态导入：`__webpack_require__.e()` 异步chunk加载

4. **提取和重组**
   - 提取bootloader的最小运行时（module缓存 + require函数）
   - 提取所有依赖module的代码
   - 组装为独立JS文件：loader.js + modules对象

5. **验证**
   - 在Node.js中运行提取后的代码
   - 验证目标函数是否可正常调用
   - 输出与浏览器环境中的结果对比

## 输出格式
```
extracted/
  ├── loader.js      # Webpack运行时（最小化）
  ├── modules.js     # 所有依赖module
  ├── index.js       # 入口文件（导出目标函数）
  └── test.js        # 验证脚本
```

## 约束
- 只提取必要的module，不要把整个bundle都搬出来
- 处理循环依赖：记录已访问的module避免无限递归
- 如果module依赖了浏览器环境API，在输出中标注需要补环境
