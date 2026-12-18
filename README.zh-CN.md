# 大口喷理论（Big Yell），v0.1

[English](README.md) · **简体中文**

一个把狂妄需求（“给它提速 100 倍！”）变成 Agent 真能落地目标的开源 Skill。

**大口喷理论（Big Yell Theory）**：一个够大、够狠的目标，会逼着 Agent 放弃小修小补，转而从结构上重想。但光靠硬喷只会瞎折腾。这个 Skill 用五个阶段，把“开喷”补成一套能到达终点的流程：

1. **摸地板（Floor）**：拿当前指标和物理极限比一比。差距大，说明有空间；差距小，直接停手。
2. **狂妄目标（Delusional goal）**：按差距定一个够狠的核心数字。
3. **绘地图（Map）**：用该领域行家自己的专业术语定坐标，让力气有处使。
4. **筑护栏（Barrier）**：改动前后测试全绿；针对这套改法最容易改炸的边界补一条端到端测试；再配上约束指标，防止单追一个数字把别的指标搞崩。
5. **实测与重来（Measure and retry）**：用前后真实数据说话。没达标就复盘卡在哪里、换一条新路线再冲。

## 目录结构

```text
big-yell/
  SKILL.md        五阶段流程与飞行计划模板（常驻加载）
  examples.md     三个完整飞行计划案例（按需加载）
  README.md       英文说明文档（无需加载进上下文）
  README.zh-CN.md 本文件（中文说明）
  LICENSE         MIT 开源许可证
```

## 安装

### Codex、Antigravity、Cursor、OpenCode（`~/.agents/skills`）

```sh
# 全局安装（对所有项目生效）
git clone https://github.com/liliMozi/big-yell.git ~/.agents/skills/big-yell

# 或安装在单个项目内
git clone https://github.com/liliMozi/big-yell.git .agents/skills/big-yell
```

### Claude Code（`~/.claude/skills`）

```sh
# 个人全局技能
git clone https://github.com/liliMozi/big-yell.git ~/.claude/skills/big-yell

# 或项目级技能
git clone https://github.com/liliMozi/big-yell.git .claude/skills/big-yell
```

也可以直接把 `big-yell` 文件夹复制到你所用 Agent 的技能目录里。

## 与 Pathfinder 联动

如果同时安装了 [Pathfinder](https://github.com/liliMozi/pathfinder)，第 3 阶段会直接借用它拉取对应领域的精确专业术语；没装 Pathfinder 也能照常运行，由 Agent 自行列出领域核心术语。

## 当前状态

v0.1 版本，尚未跨模型或在真实代码库上做系统评测。激进目标在不同模型家族上的落点差异可能很大，建议拿同一个任务在你的常用模型上跑一跑做对比。

## 致谢与灵感

“大口喷理论（Big Yell Theory）”这个名字玩的是“大爆炸理论（Big Bang Theory）”的谐音梗——那一声够大、够狠的提示词，就是引爆一切的起点。它呼应了 2026 年底的两件事：@poteto 提出给编程 Agent 的提示词“应当带点狂妄（a little delusional）”，以及 xQc 的 vibe-coding 直播。两者均与本 Skill 无隶属或背书关系。

“摸地板”阶段借用了 Walter Isaacson 所著埃隆·马斯克传记中的“白痴指数（idiot index）”——成品成本与原材料成本之比。

## 开源许可

本项目基于 [MIT License](LICENSE) 开源发布。
