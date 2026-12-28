# 嗨，我是 xiaoyuzhou21 👋

平时就做点 AI 时代顺手的小工具，慢慢攒口碑。路子基本就一个：**动手之前，先检查一下**。

现在精力基本 all-in 在一个项目上，其他的都是配角——该维护的维护、该好玩的好玩，不贪多。

## ⭐ pipefit —— 现在的主线

**[pipefit](https://github.com/xiaoyuzhou21/pipefit) 是 Claude Code / Codex 技能包的 lint 工具：技能静默不触发前，先体检。**

技能不触发比没技能更糟，而且宿主都是静默失效，你根本不知道坏在哪。pipefit 就干两件事：

- **校验技能包**：`pipefit skill validate ./my-skill` 检查 SKILL.md 的 frontmatter、触发描述、引用文件、危险指令和上下文预算，诊断带稳定代码；还能确定性打包 / 验包（`pack` / `verify`），放进 CI 每次变更自动 lint。
- **看清单可见性**：装了技能 / MCP 却不触发？`pipefit describe check` 离线模拟 Claude Code / Codex 实际看到的技能清单——哪些描述被截断、只剩名字、被整体省略，触发词掉到哪，MCP 工具定义每轮又烧多少 token。（这块原先是独立的 descfit，现已并入 pipefit，descfit 原仓已归档，不再单独列。）
- 顺带一提，它还能给任意 CLI 打 agent 友好分（16 项检查、100 分），看它在没人盯着、输出被管道接走时表现怎么样。

装它一句话就行，把这句发给你的 AI：

> 请帮我安装 pipefit：从 https://github.com/xiaoyuzhou21/pipefit 的最新 Release 下载适合我系统的版本，校验 SHA256，装到 PATH 并运行 `pipefit --version` 验证，装好告诉我怎么用（一句话：体检 Claude Code / Codex 技能包：`pipefit skill validate ./my-skill`）。

自己装也简单：`cargo install pipefit`，或 macOS / Linux 一行 `curl -fsSL https://raw.githubusercontent.com/xiaoyuzhou21/pipefit/main/install.sh | sh`。零依赖单二进制，中英双语，MIT。

## 配角们

主线之外这些还在，只是精力先给 pipefit。

**次推**

| 项目 | 干嘛的 |
|---|---|
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | 智能体自动解压是个高危动作，解压之前先给压缩包做一次体检：路径穿越、链接逃逸、解压炸弹、文件名乱码。报了「没问题」也不等于绝对安全，这点得说清。 |

**维护模式**（修 bug、收反馈都没问题，新功能先放一放）

| 项目 | 干嘛的 |
|---|---|
| [sendvet](https://github.com/xiaoyuzhou21/sendvet) | 文件发出去之前先体检一下，看看有没有藏着的东西。只告诉你藏在哪，不把敏感内容念出来。 |
| [allowvet](https://github.com/xiaoyuzhou21/allowvet) | 拿一堆危险动作去试三家智能体的权限规则，看你的白名单会不声不响放行什么。先说好，模拟只是近似，别当真理。 |

**硬件玩具**（和主线没啥关系，纯属好玩）

| 项目 | 干嘛的 |
|---|---|
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | 填几个参数就生成电子外壳的模型文件，底盒加上盖，还附一份验收报告。切片验证过了，但还没真打印过，谁打了记得告诉我效果。 |

**其他小工具**，一行带过，照常可用：[mojivet](https://github.com/xiaoyuzhou21/mojivet)（中文 CSV 体检）· [svgvet](https://github.com/xiaoyuzhou21/svgvet)（SVG 安全+质量审查）· [ingestvet](https://github.com/xiaoyuzhou21/ingestvet)（喂数据前打包出回执）· [receiptvet](https://github.com/xiaoyuzhou21/receiptvet)（确定性回执）· [probevet](https://github.com/xiaoyuzhou21/probevet)（有界探针执行）· [routeposter](https://github.com/xiaoyuzhou21/routeposter)（GPX 竖屏海报）· [dioramafit](https://github.com/xiaoyuzhou21/dioramafit)（种子生成微缩岛屿）· [vetkit-skills](https://github.com/xiaoyuzhou21/vetkit-skills)（上面这组工具的技能包集合）

用着哪儿不对劲，欢迎去对应仓库提问题，尤其是误报、漏报这种真实反馈——那对我最有用。慢慢来，一点点把东西做好。

---

## Hi, I'm xiaoyuzhou21

I make small, handy tools for the AI era, slowly building a reputation. Most of them share one idea: **check before you act**. Right now I'm basically all-in on one project; everything else is supporting cast.

## ⭐ pipefit — the main line

**[pipefit](https://github.com/xiaoyuzhou21/pipefit) lints Claude Code / Codex skill packs: check a skill before it silently never triggers.**

- **Validate skill folders**: `pipefit skill validate ./my-skill` checks SKILL.md frontmatter, trigger descriptions, referenced files, dangerous instructions and context budget, with stable diagnostic codes; deterministic `pack` / `verify` for sharing, CI-ready.
- **Listing visibility**: installed a skill/MCP but it never triggers? `pipefit describe check` simulates offline the listing Claude Code / Codex actually see — truncated, name-only or omitted descriptions, lost trigger words, and the per-turn MCP token bill. (This used to be the standalone descfit; it's now merged into pipefit and the old repo is archived.)
- Bonus: it also scores how agent-friendly any CLI is (16 checks, 100 points).

Install it with one sentence to your AI:

> Please install pipefit for me: download the build for my OS from the latest Release at https://github.com/xiaoyuzhou21/pipefit, verify its SHA256, put it on my PATH, run `pipefit --version` to verify, then tell me how to use it (in one line: lint a Claude Code / Codex skill pack: `pipefit skill validate ./my-skill`).

Or do it yourself: `cargo install pipefit`, or on macOS / Linux `curl -fsSL https://raw.githubusercontent.com/xiaoyuzhou21/pipefit/main/install.sh | sh`. Single zero-dependency binary, bilingual, MIT.

## Supporting cast

**Runner-up**: [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) — vet an archive before an agent extracts it (path traversal, escaping links, zip bombs, mojibake). "ok" is not a safety guarantee.

**Maintenance mode** (bug fixes and feedback welcome, new features on hold): [sendvet](https://github.com/xiaoyuzhou21/sendvet) — check Office files for hidden content before sending, locations only, never the sensitive values. [allowvet](https://github.com/xiaoyuzhou21/allowvet) — simulate dangerous commands against three agents' permission rules; simulation is an approximation.

**Hardware toy** (unrelated, just for fun): [enclofit](https://github.com/xiaoyuzhou21/enclofit) — parametric electronics enclosure generator, STL base + lid plus an acceptance report. Slice-verified, not yet physically printed.

**Other small tools**, one line, all usable as-is: [mojivet](https://github.com/xiaoyuzhou21/mojivet) · [svgvet](https://github.com/xiaoyuzhou21/svgvet) · [ingestvet](https://github.com/xiaoyuzhou21/ingestvet) · [receiptvet](https://github.com/xiaoyuzhou21/receiptvet) · [probevet](https://github.com/xiaoyuzhou21/probevet) · [routeposter](https://github.com/xiaoyuzhou21/routeposter) · [dioramafit](https://github.com/xiaoyuzhou21/dioramafit) · [vetkit-skills](https://github.com/xiaoyuzhou21/vetkit-skills)

Issues and real-world reports welcome — especially false positives/negatives, and actual print results for enclofit.
