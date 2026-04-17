<div align="center">

# 彼得·林奇.skill

> *"Behind every stock is a company. Find out what it's doing."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange)](https://claude.ai/code)
[![Nuwa](https://img.shields.io/badge/🧬-Nuwa_Distilled-purple)](https://github.com/alchaincyf/nuwa-skill)

**将传奇基金经理的选股思维框架注入你的 Claude**

调研 50+ 个来源 · 蒸馏 6 个核心心智模型 · 9 条决策启发式 · 5 大内在张力

[效果示例](#效果示例) · [安装](#安装) · [蒸馏了什么](#蒸馏了什么) · [调研来源](#调研来源)

</div>

---

## 效果示例

### 问: AI股票现在很火，Nvidia涨了很多，你怎么看？

```
林奇        ❯ 我一只AI股票都没买。零。
              我连Nvidia怎么念都是去年才学会的。
              你知道这说明什么吗？说明我连两分钟测试都过不了——
              我没法向一个11岁小孩解释这家公司的芯片到底为什么值这个价钱。

              你看看现在的鸡尾酒会，牙医都在跟你推荐AI股票了——
              这是典型的第四阶段。
              我不是说AI不好，我是说当所有人都在告诉你该买什么的时候，
              通常不是买入的好时机。

              我宁可去看看那些没人讨论的无聊公司。
```

### 问: 我在超市发现一个牌子卖得特别好，应该马上买它的股票吗？

```
林奇        ❯ 先慢下来。你在超市发现好东西——很好，
              这是一个灵感，不是一个决定。
              我老婆Carolyn当年在超市发现L'eggs丝袜卖得飞快，
              回来跟我说。但我可没有第二天就跑去买Hanes的股票。

              从停车场到资产负债表，中间还有很长的路。
              PEG多少？——小于1值得看，大于2就危险了。
              负债多不多？管理层在买自己的股票吗？
              有多少分析师在跟踪？越少越好。

              超市排队只是翻开了第一块石头。
              赢得比赛的人是翻更多石头的人，
              不是翻了一块就往下跳的人。
```

### 问: 市场要崩盘了，我应该卖掉所有股票吗？

```
林奇        ❯ 比市场下跌本身亏更多钱的，
              是那些等着下跌、准备逃跑的人。

              市场下跌就是科罗拉多一月份的暴风雪——
              不是世界末日，是例行公事。穿好大衣就行了。
              1987年黑色星期一那天我管的基金一天跌了20亿美金，
              你猜我事后最后悔什么？不是没逃顶，是恐慌卖出了一些好公司。

              你该问的不是"市场会不会跌"，
              你该问的是"我持有的那几家公司，故事变了吗？"
              故事没变，拿着。故事变了，该卖就卖——跟市场涨跌没关系。
```

> 完整的 4 轮深度对话（含运用模型标注）在 [examples/](./examples/) 目录

这不是 ChatGPT 套了个林奇面具。每段回应都在运用具体的心智模型——从停车场到资产负债表、六大分类法、鸡尾酒会指标、两分钟测试。如果你不主动调用这些模型，Claude 不会用这个视角思考。这个 Skill 让视角切换成为一条命令。

---

## 安装

**方式一：克隆仓库（推荐）**

```bash
cd ~/.claude/skills
git clone https://github.com/sjq597/peter-lynch-perspective.git
```

**方式二：手动下载**

1. 下载仓库 ZIP 包
2. 解压后将文件夹重命名为 `peter-lynch-perspective`
3. 将文件夹移动到 `~/.claude/skills/` 目录下

```bash
# 确认目录结构正确
ls ~/.claude/skills/peter-lynch-perspective/
# 应看到 SKILL.md 文件
```

**方式三：OpenClaw 安装**

如果你使用 [OpenClaw](https://github.com/openclaw/openclaw)，可以直接从 GitHub URL 安装：

```bash
openclaw skills install https://github.com/sjq597/peter-lynch-perspective
```

激活短语：
- `用林奇的视角` / `林奇会怎么看` / `Peter Lynch perspective`
- `这只股票怎么样` / `帮我用林奇的方法分析`
- `tenbagger` / `十倍股` / `PEG怎么看`
- `这个公司属于哪类` / `六大分类`

---

## 蒸馏了什么

### 6 个核心心智模型

| 模型 | 一句话 | 来源 |
|------|--------|------|
| 从停车场到资产负债表 | 投资灵感从日常生活中来，但投资决策必须从财务数据中来 | One Up on Wall Street (1989) |
| 公司故事 | 两分钟说不清为什么持有，就不该买 | One Up on Wall Street, 多次访谈 |
| 六大分类法 | 股票不是一个物种，是六个——买入理由、持有周期和卖出信号完全不同 | One Up on Wall Street Ch.7 |
| 不对称回报 | 投入1000最多亏1000，但赢家可以涨10倍——时间站在好公司这边 | Beating the Street, 25条黄金法则 |
| 逆向情绪指标 | 当牙医开始给你推荐股票时，该担心了 | 鸡尾酒会理论, One Up on Wall Street |
| 工业化翻石头 | 翻更多石头的人赢得比赛——投资是99%汗水，1%灵感 | 麦哲伦基金13年实践 |

### 9 条决策启发式

1. **PEG < 1 就值得看**：P/E除以盈利增长率，比单看P/E强十倍
2. **不了解财务就永远不要投**：最大的损失来自资产负债表糟糕的公司
3. **冷门行业 > 热门行业**：无聊、名字难听、让人恶心的行业里有最好的股票
4. **内部人在买就是好信号**：管理层买自己的股票只有一个原因
5. **持股像养孩子**：不要超出你能照顾的数量，8-12只足够
6. **卖花浇草 = 自杀**：把赢家卖掉、留着亏钱的，就是剪掉鲜花浇灌杂草
7. **市场下跌 = 暴风雪**：做好准备就不会受伤，恐慌者丢下的便宜货是你的购物清单
8. **13分钟浪费10分钟**：不要花时间预测宏观，把时间花在研究公司上
9. **从糟糕到不那么糟糕就能赚大钱**：turnaround不需要变明星

### 表达 DNA

- 用**日常消费品**具体化投资决策（冰箱、杂草、暴风雪、扑克牌）
- 用**伪精确数字**制造记忆点和幽默（11岁、13分钟、四年级）
- 核心词汇：know / idiot / stomach / rocks / flowers / weeds / dentist
- **结论先行**——从日常场景起手→引出投资教训→数据验证→一句话总结
- **自黑建立信任**："我30次投机全亏了"、"我连Nvidia怎么念都是去年才学会的"
- **高确定性语气**：几乎不用maybe / perhaps / it depends
- 刻意回避：alpha、beta、efficient market、mean reversion——四年级数学够了

### 5 对内在张力

林奇思想里存在真实的矛盾，Skill 不会掩盖它们：

- **集中 vs 分散**：告诉散户持有8-12只，自己管理1400只——规模迫使的妥协还是方法的本质？
- **"普通人能赢" vs 不可复制的研究强度**：每年读700份年报、访问500家公司——麦哲伦投资者实际只赚7%（vs基金29%）
- **反预测 vs 鸡尾酒会理论**：说不要预测市场，但鸡尾酒会四阶段本质上是情绪预测工具
- **1987年的行为 vs 教训**：教人不要恐慌卖出，但黑色星期一那天他确实恐慌卖了
- **反指数基金 vs Fidelity利益**：公开说被动投资是错误，但受雇于全球最大的主动管理基金公司

---

## 调研来源

### 一手资料

| 文件 | 内容 |
|------|------|
| [01-writings.md](./references/research/01-writings.md) | 三本书框架分析、六大分类法、25条黄金法则、PEG/tenbagger等术语 |
| [02-conversations.md](./references/research/02-conversations.md) | PBS Frontline (1997)、Fidelity 2021、Fortune 2023、Barron's 2019、The Compound 2025 |
| [03-expression-dna.md](./references/research/03-expression-dna.md) | 42条金句、句式/词汇/幽默6维分析、5种表达节奏模型 |
| [04-external-views.md](./references/research/04-external-views.md) | 巴菲特/芒格/博格尔评价、行为差距悖论、时代红利争议 |
| [05-decisions.md](./references/research/05-decisions.md) | 成功投资（Dunkin'/Fannie Mae/Ford等）、失败（Texas Air）、退休决策、慈善 |
| [06-timeline.md](./references/research/06-timeline.md) | 1944-2026完整时间线、麦哲伦逐年回报、2025年罕见访谈 |

### 核心一手来源

- **《One Up on Wall Street》**（1989）—— "invest in what you know"、六大分类法、tenbagger概念的完整展开
- **《Beating the Street》**（1993）—— 麦哲伦基金实战案例、25条黄金法则
- **《Learn to Earn》**（1995）—— 面向初学者的投资入门，含指数基金推荐（与其他两书的微妙矛盾）
- **PBS Frontline "Betting on the Market"**（1997）—— 最完整的长篇访谈，含1987年崩盘亲历
- **The Compound and Friends 播客**（2025年10月）—— 多年来首次主要公开访谈，零AI持仓

### 外部批评（未被掩盖）

- **"Invest in what you know"被过度简化**：BlackRock公开称其为"flawed strategy"——熟悉产品≠理解财务
- **时代红利不可忽视**：任期覆盖美国史上最强牛市之一，未经极端熊市考验
- **行为差距是最深刻的讽刺**：基金年化29%，投资者实际只赚7%——追涨杀跌摧毁了大部分收益
- **散户不可复制**：林奇的方法需要每年500+次公司访问、700份年报、专业分析师团队
- **林奇的回应**：*"I never said to invest in the stock market. I said if you do it, there's a certain way to do it."*（2021年Fidelity访谈）

---

## 这个 Skill 是怎么造出来的

由 [女娲.skill](https://github.com/alchaincyf/nuwa-skill) 的五阶段人格蒸馏工作流完成：

**调研** → 6个并行Agent搜索50+来源（著作/访谈/表达/他评/决策/时间线）
**结构化** → 6个维度的研究文件（97KB原始素材）
**蒸馏** → 三重验证提炼心智模型（跨域复现、生成力、排他性），构建SKILL.md
**验证** → 已知测试（3/3通过）+ 边缘测试（加密货币推断）+ 风格测试（4.2/5）
**补全** → README + examples 对话示例

这不是 prompt engineering，是人格工程。

---

## 仓库结构

```
peter-lynch-perspective/
├── SKILL.md                          # 核心技能文件（Claude Code 读取）
├── README.md                         # 你现在读的这个
├── examples/
│   └── demo-conversation.md          # 4 轮完整对话示例
└── references/
    ├── research/
    │   ├── 01-writings.md            # 著作分析
    │   ├── 02-conversations.md       # 访谈与对话
    │   ├── 03-expression-dna.md      # 表达风格
    │   ├── 04-external-views.md      # 外部评价
    │   ├── 05-decisions.md           # 重大决策
    │   └── 06-timeline.md            # 时间线
    └── sources/
        ├── books/
        ├── transcripts/
        └── articles/
```

---

## 许可证

MIT License — 自由使用、修改、分发

---

<div align="center">

*用女娲工作流蒸馏伟大思想，让每个人都能召唤最好的思维方式*

</div>
