# 你好，我是 xiaoyuzhou21

我做小而专的 Rust 命令行工具，主题是**动手之前先检查**：agent 调用前、命令放行前、解压前、发送前、打印前。每个只做一件事，中英双语文档，MIT 协议。

| 项目 | 中文一句话 |
|---|---|
| [pipefit](https://github.com/xiaoyuzhou21/pipefit) | 给 CLI 做 agent 友好度体检打分，并指出怎么改；也能校验/打包 Skill。 |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | 把 24 条危险动作模拟到三家 agent 的权限规则上，看 allowlist 会无提示放行什么；模拟为近似。 |
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | 发送 Office 文件前只读体检隐藏内容，只报位置、不回显敏感值。 |
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | 解压前只读体检 ZIP/TAR：路径穿越、链接逃逸、解压炸弹、GBK 乱码；ok 不等于安全。 |
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | 参数化电子外壳生成器：JSON 进，单流形 STL 底盒+上盖与验收报告出；已实切、未真打印。 |

欢迎到各仓提 issue 和真实使用反馈，尤其误报/漏报，以及 enclofit 的真打印结果。

---

## Hi, I'm xiaoyuzhou21

I build small Rust CLIs that **check before you act** — before an agent calls a tool, before a command is allowed through, before an archive is extracted, before a file is sent, before a part is printed. Each one does one narrow job, ships with English + Chinese docs, and is MIT-licensed.

| Project | What it does |
|---|---|
| [pipefit](https://github.com/xiaoyuzhou21/pipefit) | Scores how agent-friendly a CLI is (16 checks, 100 points) and tells you what to fix; also validates/packs agent skill folders. |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | Simulates 24 dangerous commands against Claude Code / Codex / Cursor permission rules to show what your allowlists let through without asking. Simulation is an approximation. |
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | Read-only check of docx/xlsx/pptx for hidden sheets, revisions, comments and caches before you send — reports locations, never echoes the sensitive values. |
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | Vets ZIP/TAR archives before extraction: path traversal, escaping links, zip bombs, GBK filename mojibake. An "ok" report is not a safety guarantee. |
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | Parametric electronics enclosure generator: JSON in, single-manifold STL base + lid and an acceptance report out. Slice-verified, not yet physically printed. |

Issues and real-world reports are welcome in each repo — especially false positives/negatives and, for enclofit, actual print results.
