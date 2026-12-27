# 嗨，我是 xiaoyuzhou21 👋

平时就做点 AI 时代顺手的小工具，多线开花，慢慢攒口碑。

基本都是一个路子：**动手之前，先检查一下**。让智能体调用工具之前、放行一条命令之前、解压一个包之前、把文件发出去之前、打印一个外壳之前——先看一眼，心里有底再动手。每个工具只干一件事，不贪大，文档中英文都有，随便用。

现在手上有这些：

| 项目 | 干嘛的 |
|---|---|
| [pipefit](https://github.com/xiaoyuzhou21/pipefit) | 给命令行工具做个体检，看看它对智能体友不友好，打个分，再告诉你哪儿该改；顺带能校验、打包技能包。 |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | 拿 24 条危险动作去试三家智能体的权限规则，看你的白名单会不声不响放行什么。先说好，模拟只是近似，别当真理。 |
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | 文件发出去之前先体检一下，看看有没有藏着的东西。只告诉你藏在哪，不把敏感内容念出来。 |
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | 解压之前先看看包里有没有猫腻：路径穿越、链接逃逸、解压炸弹、文件名乱码。报了「没问题」也不等于绝对安全，这点得说清。 |
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | 填几个参数就生成电子外壳的模型文件，底盒加上盖，还附一份验收报告。切片验证过了，但还没真打印过，谁打了记得告诉我效果。 |
| [descfit](https://github.com/xiaoyuzhou21/descfit) | 装了技能/MCP 却不触发？离线模拟智能体实际看到的技能清单，看哪些描述被截断、只剩名字，触发词掉在哪，MCP 每轮又烧多少 token。配置里的密钥一律不回显。 |

用着哪儿不对劲，欢迎去对应仓库提问题，尤其是误报、漏报这种真实反馈——那对我最有用。慢慢来，一点点把东西做好。

---

## Hi, I'm xiaoyuzhou21

I make small, handy tools for the AI era — several lines at once, slowly building a reputation. Most of them share one idea: **check before you act** — before an agent calls a tool, before a command is allowed through, before an archive is extracted, before a file is sent, before a part is printed. Each does one narrow job, with English + Chinese docs, MIT-licensed.

| Project | What it does |
|---|---|
| [pipefit](https://github.com/xiaoyuzhou21/pipefit) | Scores how agent-friendly a CLI is and tells you what to fix; also validates/packs skill folders. |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | Simulates 24 dangerous commands against three agents' permission rules to show what your allowlists let through silently. Simulation is an approximation. |
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | Read-only check for hidden content in Office files before you send — reports locations, never echoes sensitive values. |
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | Vets ZIP/TAR archives before extraction: path traversal, escaping links, zip bombs, GBK mojibake. "ok" is not a safety guarantee. |
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | Parametric electronics enclosure generator: JSON in, STL base + lid and an acceptance report out. Slice-verified, not yet physically printed. |
| [descfit](https://github.com/xiaoyuzhou21/descfit) | Installed a skill/MCP but it never triggers? Offline simulator of the listing Claude Code / Codex actually see: truncated/name-only/omitted descriptions, lost trigger words, MCP token bill. Config secrets are never echoed. |

Issues and real-world reports welcome — especially false positives/negatives, and actual print results for enclofit.
