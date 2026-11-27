<p align="center">
  <img src="build/icon.png" width="88" alt="铸文图标">
</p>

<h1 align="center">铸文 · Zhuwen</h1>

<p align="center">把长篇小说的正文、人物和伏笔，放在同一个写作工作台。</p>

<p align="center">
  <a href="#开始使用">开始使用</a> ·
  <a href="#用铸文写一章">用铸文写一章</a> ·
  <a href="https://github.com/hechuan1023/zhuwen-ai-writer/issues">反馈问题</a>
</p>

写到第三十章，想确认某个角色此时知道什么，或者十章前埋的伏笔打算在哪里回收？铸文把章节编辑器、小说资料库和场景规划板放在一起。正文和资料保存在本机，写作和整理可以离线进行。需要讨论剧情或打磨一段对白时，可以在同一个工作台打开 AI 助手。

## 用铸文写一章

1. **先排场景。** 在场景规划板上把细纲拖到对应章节，标记 POV、主线和支线。用叙事时间线检查事件顺序，或用人物出场矩阵看谁在哪一幕出现。
2. **边写边查设定。** 打开侧栏查看人物卡、世界设定或伏笔。给人物记录知识边界，给伏笔标记埋设位置和计划回收位置，写到后面可以随时核对。
3. **按需请 AI 帮忙。** 选中一段对白，引用相关人物卡，再请 AI 检查角色口吻。发送前可以查看上下文，收到回复后可以预览修改并决定是否采纳。
4. **写完后看进度或导出。** 用字数目标和专注会话跟踪进度，或把稿件导出为 DOCX、EPUB 等格式。

资料库覆盖故事大纲、章节细纲、人物卡、世界设定、灵感笔记、时间线、伏笔和人物关系。AI 写作可以按作品组合技法卡，例如人物声线、悬疑信息差和章末钩子。

## 开始使用

GitHub 暂无公开安装包。可以从源码启动，或在 Windows 上自行构建 NSIS 安装包。已有本地发行文件的读者可以运行 `Zhuwen-Setup-0.4.9.exe`。macOS 打包脚本已提供，实际安装尚待验证。

### 从源码启动

安装 Node.js 22.12 或更新版本，然后运行：

```bash
git clone https://github.com/hechuan1023/zhuwen-ai-writer.git
cd zhuwen-ai-writer
npm ci
npm run build
npm run dev
```

### 启用 AI

有激活令牌时，在 **设置 → AI 助手** 中填写。使用 AI 需要联网，请求会经铸文 AI 网关发送。本地编辑、资料整理和专注功能可直接使用。

## 开发

项目使用 Electron、React、TypeScript、TipTap 和 SQLite。

| 命令 | 用途 |
| --- | --- |
| `npm run build` | 类型检查并构建应用 |
| `npm run test:unit` | 运行单元测试 |
| `npm run test` | 运行 Electron 数据层冒烟测试 |
| `npm run test:ui` | 运行界面冒烟测试 |
| `npm run dist` | 构建 Windows 安装包，输出到 `release/` |

界面冒烟测试使用本地模拟 AI 服务。运行前请使用未设置 `ZHUWEN_CLIENT_TOKEN` 的环境，以覆盖未激活状态。

更多资料见 [AI 面板交接](docs/CHAT-PANEL-HANDOFF.md)、[维护交接](docs/OPTIMIZATION-HANDOFF.md)和 [AI 网关配置](server/README.md)。

## 反馈

遇到问题时，可以在 [GitHub Issues](https://github.com/hechuan1023/zhuwen-ai-writer/issues) 附上系统版本、铸文版本和复现步骤。如果你在用铸文写长篇，也欢迎分享哪个环节最顺手，或哪一步经常打断写作。
