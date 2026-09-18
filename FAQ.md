# FAQ / 常见问题

## 中文

### 安装与 SmartScreen

**Q: 安装时 SmartScreen / 杀软拦截？**  
A: 当前 Beta 可能未做完整代码签名。请确认文件来自 [本仓库 Releases](https://github.com/XYAIStudio/xyai-studio/releases)。有哈希时先校验再继续。

**Q: 必须卸载旧版吗？**  
A: 强烈建议。旧构建与 0.5 并存容易导致路径/组件冲突。

### 业务空间 / OpenXYOS

**Q: 什么是业务空间 / OpenXYOS？**  
A: 在本地对话与智能体之外，用于业务侧能力的空间（XYOS / OpenXYOS 路径）。日常聊天与知识库不必先启用。

**Q: 0.5 和 0.3 有何区别？**  
A: 0.5 强调本地优先 Electron 壳 + Codex 对话路径 + OpenXYOS；源码在 [`release/0.5`](https://github.com/XYAIStudio/xyai-studio/tree/release/0.5)。`main` 仍以 0.3 树为主。详见 [Architecture](Architecture)。

### 反馈渠道

- 安装失败、崩溃、功能错误 → **Issue（Bug）**
- 「怎么用」、配置疑问 → **Discussions（Q&A）**
- 功能想法 → **Discussions（Ideas）** 或 Feature Issue

---

## English

### Install / SmartScreen

**Q: SmartScreen or AV blocks the installer?**  
A: Beta builds may be unsigned. Confirm the file is from [official Releases](https://github.com/XYAIStudio/xyai-studio/releases). Verify hashes when available.

**Q: Must I uninstall old builds?**  
A: Yes, strongly recommended to avoid path/component conflicts with 0.5.

### Business space / OpenXYOS

**Q: What is it?**  
A: Optional business-side space beyond local chat/agents. Not required for everyday chat + knowledge bases.

**Q: 0.5 vs 0.3?**  
A: 0.5 focuses on local-first Electron + Codex path + OpenXYOS; source on [`release/0.5`](https://github.com/XYAIStudio/xyai-studio/tree/release/0.5). `main` remains the 0.3 tree. See [Architecture](Architecture).

### Where to ask

- Bugs/crashes → **Issue**
- How-to → **Discussions Q&A**
- Ideas → **Discussions Ideas** or Feature Issue
