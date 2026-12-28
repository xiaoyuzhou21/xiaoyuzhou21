# 嗨，我是 xiaoyuzhou21 👋

平时就做点 AI 时代顺手的小工具，慢慢攒口碑。路子基本就一个：**动手之前，先检查一下**。

动手之前，先检查一下。现在主要做 pipefit 和 unpackvet；其他小工具都收在 guardvet 一个入口里，照常能用、慢慢维护；enclofit 是个硬件玩具，纯好玩。

## ⭐ 主线：pipefit（all-in）

**[pipefit](https://github.com/xiaoyuzhou21/pipefit) 是 Claude Code / Codex 技能包的 lint 工具：技能静默不触发前，先体检。** 这是现在唯一 all-in 的主线，元工具，杠杆在这儿——一个工具帮一堆工具变好用。

技能不触发比没技能更糟，而且宿主都是静默失效，你根本不知道坏在哪。pipefit 就干两件事：

- **校验技能包**：`pipefit skill validate ./my-skill` 检查 SKILL.md 的 frontmatter、触发描述、引用文件、危险指令和上下文预算，诊断带稳定代码；还能确定性打包 / 验包（`pack` / `verify`），放进 CI 每次变更自动 lint。
- **看清单可见性**：装了技能 / MCP 却不触发？`pipefit describe check` 离线模拟 Claude Code / Codex 实际看到的技能清单——哪些描述被截断、只剩名字、被整体省略，触发词掉到哪，MCP 工具定义每轮又烧多少 token。（这块原先是独立的 descfit，现已并入 pipefit，descfit 原仓已归档，不再单独列。）
- 顺带一提，它还能给任意 CLI 打 agent 友好分（16 项检查、100 分），看它在没人盯着、输出被管道接走时表现怎么样。

装它一句话就行，把这句发给你的 AI：

> 请帮我安装 pipefit：从 https://github.com/xiaoyuzhou21/pipefit 的最新 Release 下载适合我系统的版本，校验 SHA256，装到 PATH 并运行 `pipefit --version` 验证，装好告诉我怎么用（一句话：体检 Claude Code / Codex 技能包：`pipefit skill validate ./my-skill`）。

自己装也简单：`cargo install pipefit`，或 macOS / Linux 一行 `curl -fsSL https://raw.githubusercontent.com/xiaoyuzhou21/pipefit/main/install.sh | sh`。零依赖单二进制，中英双语，MIT。

## 主推：unpackvet

| 项目 | 干嘛的 |
|---|---|
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | 智能体自动解压是个高危动作，解压之前先给压缩包做一次体检：路径穿越、链接逃逸、解压炸弹、文件名乱码。报了「没问题」也不等于绝对安全，这点得说清。 |

## 统一入口：guardvet

以前散着的小工具现在都从这一个入口找：一个二进制、一个 MCP 服务器、一个路由 Skill，子命令转发给各工具，技能集合、工具清单、安装方法都在里面。各工具原仓都还在，照常可用；维护节奏放慢一点（周巡检），修 bug、收反馈都没问题。

👉 [guardvet 统一入口](https://github.com/xiaoyuzhou21/guardvet)

装它一句话：`curl -fsSL https://raw.githubusercontent.com/xiaoyuzhou21/guardvet/main/install.sh | sh`，装完跑 `guardvet doctor` 看还缺哪些工具；也可以 `cargo install guardvet`。

收在入口里的有：[sendvet](https://github.com/xiaoyuzhou21/sendvet)、[svgvet](https://github.com/xiaoyuzhou21/svgvet)、[mojivet](https://github.com/xiaoyuzhou21/mojivet)、[allowvet](https://github.com/xiaoyuzhou21/allowvet)、[ingestvet](https://github.com/xiaoyuzhou21/ingestvet)、[receiptvet](https://github.com/xiaoyuzhou21/receiptvet)、[probevet](https://github.com/xiaoyuzhou21/probevet)、[ctxscrub](https://github.com/xiaoyuzhou21/ctxscrub)、[coursevet](https://github.com/xiaoyuzhou21/coursevet)、[dioramafit](https://github.com/xiaoyuzhou21/dioramafit)、[routeposter](https://github.com/xiaoyuzhou21/routeposter)、[dragpic-studio](https://github.com/xiaoyuzhou21/dragpic-studio)、[metamop](https://github.com/xiaoyuzhou21/metamop)。

## 硬件玩具：enclofit

这个和上面的主线没啥关系，纯属好玩，单独放一块儿。

| 项目 | 干嘛的 |
|---|---|
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | 填几个参数就生成电子外壳的模型文件，底盒加上盖，还附一份验收报告。切片验证过了，但还没真打印过，谁打了记得告诉我效果。 |

用着哪儿不对劲，欢迎去对应仓库提问题，尤其是误报、漏报这种真实反馈——那对我最有用。慢慢来，一点点把东西做好。

---

## Hi, I'm xiaoyuzhou21

I make small, handy tools for the AI era, slowly building a reputation. Most of them share one idea: **check before you act**. My energy now goes mainly into pipefit and unpackvet; the rest live behind one entry point, still usable and maintained at a slower pace. Plus one hardware toy, just for fun. MIT-licensed, Chinese + English docs.

## ⭐ Main line: pipefit (all-in)

**[pipefit](https://github.com/xiaoyuzhou21/pipefit) lints Claude Code / Codex skill packs: check a skill before it silently never triggers.** This is the one all-in main line — a meta-tool, so the leverage is here: one tool that helps many tools get better.

- **Validate skill folders**: `pipefit skill validate ./my-skill` checks SKILL.md frontmatter, trigger descriptions, referenced files, dangerous instructions and context budget, with stable diagnostic codes; deterministic `pack` / `verify` for sharing, CI-ready.
- **Listing visibility**: installed a skill/MCP but it never triggers? `pipefit describe check` simulates offline the listing Claude Code / Codex actually see — truncated, name-only or omitted descriptions, lost trigger words, and the per-turn MCP token bill. (This used to be the standalone descfit; it's now merged into pipefit and the old repo is archived.)
- Bonus: it also scores how agent-friendly any CLI is (16 checks, 100 points).

Install it with one sentence to your AI:

> Please install pipefit for me: download the build for my OS from the latest Release at https://github.com/xiaoyuzhou21/pipefit, verify its SHA256, put it on my PATH, run `pipefit --version` to verify, then tell me how to use it (in one line: lint a Claude Code / Codex skill pack: `pipefit skill validate ./my-skill`).

Or do it yourself: `cargo install pipefit`, or on macOS / Linux `curl -fsSL https://raw.githubusercontent.com/xiaoyuzhou21/pipefit/main/install.sh | sh`. Single zero-dependency binary, bilingual, MIT.

## Featured: unpackvet

| Project | What it does |
|---|---|
| [unpackvet](https://github.com/xiaoyuzhou21/unpackvet) | Agents extracting archives unattended is a high-risk move, so vet the archive first: path traversal, escaping links, zip bombs, GBK mojibake. "ok" is not a safety guarantee. |

## One entry point: guardvet

The smaller tools that used to be scattered around are now collected behind one entry point: one binary, one MCP server, one routing Skill, subcommands forwarding to each tool — skill bundle, tool index and install instructions included. Their original repos are still there and usable; maintenance is slower-paced (a weekly pass), bug fixes and feedback still welcome.

👉 [guardvet entry point](https://github.com/xiaoyuzhou21/guardvet)

One-liner install: `curl -fsSL https://raw.githubusercontent.com/xiaoyuzhou21/guardvet/main/install.sh | sh`, then run `guardvet doctor` to see which tools are missing; or `cargo install guardvet`.

Collected there: [sendvet](https://github.com/xiaoyuzhou21/sendvet), [svgvet](https://github.com/xiaoyuzhou21/svgvet), [mojivet](https://github.com/xiaoyuzhou21/mojivet), [allowvet](https://github.com/xiaoyuzhou21/allowvet), [ingestvet](https://github.com/xiaoyuzhou21/ingestvet), [receiptvet](https://github.com/xiaoyuzhou21/receiptvet), [probevet](https://github.com/xiaoyuzhou21/probevet), [ctxscrub](https://github.com/xiaoyuzhou21/ctxscrub), [coursevet](https://github.com/xiaoyuzhou21/coursevet), [dioramafit](https://github.com/xiaoyuzhou21/dioramafit), [routeposter](https://github.com/xiaoyuzhou21/routeposter), [dragpic-studio](https://github.com/xiaoyuzhou21/dragpic-studio), [metamop](https://github.com/xiaoyuzhou21/metamop).

## Hardware toy: enclofit

Nothing to do with the main line above — just for fun, so it gets its own corner.

| Project | What it does |
|---|---|
| [enclofit](https://github.com/xiaoyuzhou21/enclofit) | Parametric electronics enclosure generator: JSON in, STL base + lid and an acceptance report out. Slice-verified, not yet physically printed. |

Issues and real-world reports welcome — especially false positives/negatives, and actual print results for enclofit.
