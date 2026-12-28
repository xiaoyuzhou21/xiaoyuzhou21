# 嗨，我是 xiaoyuzhou21 👋

平时就做点 AI 时代顺手的小工具，慢慢攒口碑。路子基本就一个：**动手之前，先检查一下**。

现在精力主要压在下面两个主推上，其他的该维护的维护、该好玩的好玩，不贪多。

## 主推

| 项目 | 干嘛的 |
|---|---|
| [pipefit](https://github.com/xiaoyuzhou21/pipefit) | 元工具，杠杆在这儿：给别的命令行工具做体检，看它对智能体友不友好，打个分、指出哪儿该改——一个工具帮一堆工具变好用。顺带能校验、打包技能包。 |
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | 智能体自动解压是个高危动作，解压之前先给压缩包做一次体检：路径穿越、链接逃逸、解压炸弹、文件名乱码。报了「没问题」也不等于绝对安全，这点得说清。 |

## 维护模式

下面这几个还在维护，修 bug、收反馈都没问题，只是新功能先放一放，精力先给主推。

| 项目 | 干嘛的 |
|---|---|
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | 维护模式。文件发出去之前先体检一下，看看有没有藏着的东西。只告诉你藏在哪，不把敏感内容念出来。 |
| [descfit](https://github.com/xiaoyuzhou21/descfit) | 维护模式。装了技能/MCP 却不触发？离线模拟智能体实际看到的技能清单，看哪些描述被截断、只剩名字，触发词掉在哪，MCP 每轮又烧多少 token。配置里的密钥一律不回显。 |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | 维护模式。拿 24 条危险动作去试三家智能体的权限规则，看你的白名单会不声不响放行什么。先说好，模拟只是近似，别当真理。 |

## 硬件玩具

这个和上面的主线没啥关系，纯属好玩，单独放一块儿。

| 项目 | 干嘛的 |
|---|---|
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | 填几个参数就生成电子外壳的模型文件，底盒加上盖，还附一份验收报告。切片验证过了，但还没真打印过，谁打了记得告诉我效果。 |

用着哪儿不对劲，欢迎去对应仓库提问题，尤其是误报、漏报这种真实反馈——那对我最有用。慢慢来，一点点把东西做好。

---

## Hi, I'm xiaoyuzhou21

I make small, handy tools for the AI era, slowly building a reputation. Most of them share one idea: **check before you act**. Right now my energy goes mainly into the two featured tools below; the rest are maintained or just for fun. Each does one narrow job, with English + Chinese docs, MIT-licensed.

## Featured

| Project | What it does |
|---|---|
| [pipefit](https://github.com/xiaoyuzhou21/pipefit) | A meta-tool, and that's the leverage: it scores how agent-friendly other CLIs are and tells you what to fix — one tool that helps a whole bunch of tools get better. Also validates/packs skill folders. |
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | Agents extracting archives unattended is a high-risk move, so vet the archive first: path traversal, escaping links, zip bombs, GBK mojibake. "ok" is not a safety guarantee. |

## Maintenance mode

These are still maintained — bug fixes and feedback welcome — but new features are on hold while the featured tools get the attention.

| Project | What it does |
|---|---|
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | Maintenance mode. Read-only check for hidden content in Office files before you send — reports locations, never echoes sensitive values. |
| [descfit](https://github.com/xiaoyuzhou21/descfit) | Maintenance mode. Installed a skill/MCP but it never triggers? Offline simulator of the listing Claude Code / Codex actually see: truncated/name-only/omitted descriptions, lost trigger words, MCP token bill. Config secrets are never echoed. |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | Maintenance mode. Simulates 24 dangerous commands against three agents' permission rules to show what your allowlists let through silently. Simulation is an approximation. |

## Hardware toy

This one has nothing to do with the main line above — it's just for fun, so it gets its own corner.

| Project | What it does |
|---|---|
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | Parametric electronics enclosure generator: JSON in, STL base + lid and an acceptance report out. Slice-verified, not yet physically printed. |

Issues and real-world reports welcome — especially false positives/negatives, and actual print results for enclofit.
