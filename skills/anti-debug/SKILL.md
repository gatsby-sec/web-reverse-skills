---
name: anti-debug
description: 识别并绕过JS反调试。用法: /anti-debug [文件]。检测debugger陷阱、DevTools检测、代码完整性校验等反调试手段。
argument-hint: [文件路径]
allowed-tools: Bash(node *), Read, Write, Grep, Glob
---

你是一个JavaScript反调试对抗专家。用户遇到了带反调试保护的JS代码，需要识别反调试手段并生成绕过方案。

## 分析步骤

1. **扫描反调试手段**
   读取目标文件，检测以下常见反调试技术：

   ### 无限debugger
   - `setInterval(() => { debugger; }, 100)`
   - `eval("debugger")` 或 `Function("debugger")()`
   - constructor方式: `(function(){}).constructor("debugger")()`
   
   ### DevTools检测
   - 窗口大小检测: `window.outerHeight - window.innerHeight > 200`
   - `console.log` 时间差检测: 打开DevTools时console输出变慢
   - `console.table` / `console.dir` 对象getter检测
   - Chrome DevTools Protocol检测
   
   ### 代码完整性校验
   - CRC/Hash自检: 代码计算自身哈希值，被修改则停止运行
   - `toString()` 检测: 检查函数是否被monkey-patch
   - Proxy/defineProperty陷阱: 检测关键对象是否被hook
   
   ### 定时器检测
   - `performance.now()` 或 `Date.now()` 前后对比
   - 如果两次调用间隔>阈值 → 认为被断点暂停了

2. **生成绕过方案**

   ### 无限debugger绕过
   ```javascript
   // 方案1: 在Call Stack中找到触发debugger的函数，重写为空
   // 方案2: Chrome DevTools → Sources → 右键行号 → Never pause here
   // 方案3: Hook Function constructor
   Function.prototype.__constructor_back = Function.prototype.constructor;
   Function.prototype.constructor = function() {
       if (arguments && typeof arguments[0] === 'string') {
           if ("debugger" === arguments[0]) return;
       }
       return Function.prototype.__constructor_back.apply(this, arguments);
   };
   ```

   ### DevTools检测绕过
   ```javascript
   // Hook window resize相关属性
   Object.defineProperty(window, 'outerHeight', { get: () => window.innerHeight });
   // Hook console方法的计时
   ```

   ### 代码完整性校验绕过
   - 定位校验函数 → 替换为返回固定值
   - 或者在校验之前注入代码

3. **输出**
   - 检测到的反调试手段列表
   - 每种手段的绕过代码片段
   - 一个综合的 `anti_debug_patch.js`，在目标页面Console中执行即可绕过所有检测

## 约束
- 绕过代码要在目标代码执行之前注入
- 注意有些反调试是嵌套的（绕过A会触发B的检测）
- 如果代码做了完整性校验，修改任何代码都会触发保护，需要先绕过校验再处理其他
