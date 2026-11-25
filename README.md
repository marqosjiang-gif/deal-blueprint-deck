<div align="center">

<img src="assets/banner.png" alt="DealBlueprint Deck｜签约蓝图" width="100%">

# DealBlueprint Deck｜签约蓝图

**酒店联盟客户成功方案 PPT 设计系统 · 一套让 AI 照着施工的深蓝蓝图**

[简体中文](README.md) | [English](README_EN.md)

![License](https://img.shields.io/badge/License-MIT-blue) ![Format](https://img.shields.io/badge/Format-PPTX_16:9-185098) ![AI Skill](https://img.shields.io/badge/Type-AI_Agent_Skill-00A8F8) ![Language](https://img.shields.io/badge/Docs-中文_/_EN-80B8E8)

</div>

---

## 这是什么

一份可以直接喂给 AI Agent（WorkBuddy / Claude 等 skill 体系）的 **PPT 视觉设计规范 skill**。它把"酒店联盟客户成功方案"这类商务提案的全套视觉决策——色板、字体、字号、骨架、组件、图标、验收标准——固化成一份唯一蓝图，让 AI 生成 PPT 时**不再跑色、不再字体混杂、不再交出不可编辑的图片拼贴**。

**适合谁**：用 AI 产出商务提案的方案团队、售前顾问、数字营销与设计运营；尤其是酒店、文旅、联盟合作类业务的客户成功与销售团队。

**为什么可信**：规范不是拍脑袋写的——色板与版式语言取自真实酒店联盟提案样例的实测参数，再经过 8 维评分 + 多轮独立子代理实测的自动化优化循环（darwin 式棘轮迭代），每条门禁都有对应的验收条款。

## 核心特性

| 特性 | 一句话说明 |
|---|---|
| 🎨 **唯一色板** | 8 色查表制：深海军蓝主色 + 青/亮蓝双强调色，禁止取色自造，废弃色零出现 |
| 🔤 **字体唯一族** | 中文默认苹方-简，跨平台分发自动切换思源黑体；MiSans 永久禁用 |
| 🔢 **整数字号档** | 标题 34–40pt / 正文 16–18pt / KPI 巨型数字 60pt + 全套唯一柔影，杜绝 26.65pt 式野字号 |
| 🧱 **四种骨架** | 结论+证据 / 非等宽数据区 / 系统关系图 / 大图案例页，按内容性质自动匹配，相邻页强制换套路 |
| 🚫 **糟粕禁止清单** | 整页图片垫底、图层堆叠、非整数字号、母版残留、脱离栅格——交付前逐条验收 |
| ✅ **可编辑门禁** | 所有应编辑对象必须可独立选择，图片永不充当整页伪底图 |
| 🔁 **反馈进化** | 用户纠错或正反馈时，主动复盘并经确认后小步更新规范 |

## 快速开始

### 安装（WorkBuddy / Claude skill 体系）

```bash
# 1. 克隆仓库
git clone https://github.com/marqosjiang-gif/deal-blueprint-deck.git

# 2. 拷贝到用户级 skills 目录（WorkBuddy）
cp -r deal-blueprint-deck ~/.workbuddy/skills/deal-blueprint-deck

# 或 Claude Code 用户级目录
cp -r deal-blueprint-deck ~/.claude/skills/deal-blueprint-deck
```

无需安装任何依赖——skill 本体是纯文档规范（SKILL.md + references/design.md），无脚本、无网络请求。

### 触发

对 AI 说任意一句：

- 「用**签约蓝图风格**做一页 KPI 数据页：签约酒店 1200 家、覆盖 86 城……」
- 「做一页**酒店联盟系统关系图**，中心是联盟平台」
- 「审计并改造这页旧 PPT」（自动逐条识别违规并给出可编辑重构方案）

完整测试题见 [`test-prompts.json`](test-prompts.json)（中英双语各 3 题，含验收预期）。

## 色板

| 色值 | 名称 | 用途 |
|---|---|---|
| `#19327E` | 深海军蓝 | 标题文字、主视觉主色 |
| `#185098` | 联盟蓝 | 次级标题、色块 |
| `#183078` | 横幅深蓝 | 深色横幅、深色块 |
| `#00D8E0` | 青色强调 | 连接线高亮、关键强调（强调色 1） |
| `#00A8F8` | 亮蓝强调 | 第二强调（强调色 2） |
| `#80B8E8` | 浅蓝 | 边框、次要线条、弱化图形 |
| `#FAFBFD` | 冰白 | 页面背景 |
| `#FFFFFF` | 纯白 | 卡片填充、反白文字 |

> 渐变仅限封面/章节页背景（`#D2EBFD→#ACDEFC→#FAFBFD`，原生矩形填充）；内容页一律纯色。

## 项目结构

```
deal-blueprint-deck/
├── SKILL.md              # 技能入口：内容边界、设计流程、检查点、验收门禁
├── references/
│   └── design.md         # 唯一视觉规范：色板/字体/字号/组件/图标/插画/工具锚点
├── agents/
│   └── openai.yaml       # Agent 接口显示名配置
├── test-prompts.json     # 3 道中英双语测试题（KPI 页/系统图/审计改造）
├── assets/
│   ├── banner.png        # 项目横幅
│   └── design-philosophy.md  # 横幅设计哲学（Blueprint Ink）
└── LICENSE               # MIT
```

## 设计哲学

一句话：**蓝图 = 可见化的承诺**。

- 每页只讲一个结论，标题直接说结论——先锁定"要签什么"，再决定怎么画
- 装饰永远排在内容后面——证据先行，高亮只给值得圈住的那一笔
- 全套纪律可验收——不靠审美自觉，靠逐条门禁：字号查档、色板查表、边界查线

## Roadmap

- [ ] 英文版触发词优化（当前 description 已含双语触发）
- [ ] 更多页面骨架模板（对比页/路线图页）
- [ ] 深色模式变体评估

## License

[MIT](LICENSE) © 2026 marqosjiang-gif
