# Web Reverse Engineering Skills for Claude Code

一套用于 Web 逆向工程的 Claude Code Skills，覆盖反混淆、Webpack解包、环境补全、签名破解、反调试五大场景。

## Skills 列表

| Skill | 功能 | 用法 |
|-------|------|------|
| **deobfuscate** | JS反混淆（OB/Webpack/Eval/JSFuck） | `/deobfuscate [文件] [行号范围]` |
| **webpack-unpack** | 提取Webpack模块+依赖链 | `/webpack-unpack [文件] --entry [函数名]` |
| **env-patch** | 生成Node.js浏览器环境补丁 | `/env-patch [目录] --target node` |
| **sign-crack** | 分析请求签名算法+Python复现 | `/sign-crack [HAR文件或URL]` |
| **anti-debug** | 识别+绕过反调试手段 | `/anti-debug [文件]` |

## 安装

```bash
git clone https://github.com/gatsby-sec/web-reverse-skills.git
cp -r web-reverse-skills/skills/* ~/.claude/skills/
```

## 配合 MCP 使用（可选）

如需浏览器自动化辅助逆向，在 `.claude/settings.json` 中添加 Playwright MCP：

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

## License

MIT
