# aigc-vanish

![License](https://img.shields.io/badge/license-MIT-blue)
![Modes](https://img.shields.io/badge/modes-5-emerald)
![Target](https://img.shields.io/badge/target-Zhuque%20%7C%20CNKI%20%7C%20Dual-orange)

一个结构干净、**语体严格隔离**的多文件 Agent Skill，专为降低中文与英文文本的 AIGC 检测率设计，覆盖 **腾讯朱雀检测**、**知网（CNKI）AIGC 检测** 以及 **双平台叠加检测**。

---

## 为什么做成多文件 Skill？

市面上很多降 AI 提示词把“自媒体口语”“论文老派腔”“故意写错别字”全塞进同一段 Prompt，实际用起来有两个致命问题：

1. **语体串味**：写公众号时模型看到了老派教材词，写着写着就变呆板；改论文时模型看到了错别字规则，学术规范直接崩盘。
2. **检测器对抗错位**：腾讯朱雀和知网的敏感点不完全一样——朱雀对“规整标点与模板节奏”极敏感，知网还带有 **250–350 字跨段 / 跨表滑窗连坐**，只靠一套禁用词表很难两头通吃。

`aigc-vanish` 采用 Agent Skill 的**渐进披露（Progressive Disclosure）**结构：主文件 `SKILL.md` 只保留核心路由与纯过朱雀可读版（零老派词污染）；涉及知网、双检叠加或英文论文时，才按需加载对应的 `references/*.md` 手册。

---

## 模式一览

| 模式 | 适用场景 | 核心机制 | 语体与合规红线 |
| :--- | :--- | :--- | :--- |
| **`zhuque`（默认）** | 公众号、自媒体、通用文章 | 口语去模板 + 消括号 + 笨拙直白防流畅陷阱 + **四维反检测库（标点/语法/结构/字词）L1（每200字2~3处） / L2（每100字4~5处） / L3（标红段定点）** | 禁老派教材腔；禁过度错别字毁可读性 |
| **`cnki`** | 中文论文、课题报告、正式公文 | 1985–2005 老派教材 6 构件 + 双黑名单 + **防 250–350 字跨段/跨表滑窗连坐** | **零口语、零错别字、零半角标点** |
| **`dual-academic`** | 论文 / 正式稿件同时过知网 + 朱雀 | `cnki` 基座 + 长短句不规则交替 + 拆对称排比 + 顽固段**事实卡片三路重排** | **零口语、零错别字、零半角标点** |
| **`dual-general`** | 非论文技术长文 / 白皮书双检 | `zhuque` 一二层 + 克制过程化连接 + 零伤害停顿微调 | 禁满篇死板老派腔；禁错别字与半角标点 |
| **`en-academic`** | 英文论文 / 技术报告摘要 | 中转直译 → 中文结构化去修辞 → 逐字机械回译（基础词汇优先） | 禁华丽高频 AI 词与花哨标点 |

---

## 目录结构

```text
aigc-vanish/
├── SKILL.md                        # 主入口：模式路由 + 全局硬约束 + 纯朱雀可读版
├── references/
│   ├── zhuque-playbook.md          # 朱雀词表（含优雅陷阱词）、消括号、L1/L2/L3 与完整示范
│   ├── cnki-oldschool.md           # 知网老派教材 7 规范、表格分级降 AI、双黑名单与对照示范
│   ├── dual-and-escape.md          # 知网+朱雀双检叠加 + 顽固标红段「事实卡片三路重排」
│   └── en-academic.md              # 英文论文中转回译范式与高频词黑名单
├── README.md
├── LICENSE
└── .gitignore
```

---

## 安装与使用

### 1. 作为 Agent Skill 安装

将整个 `aigc-vanish` 目录复制到你所用工具的 Skills 目录即可（例如全局目录或项目 `.agents/skills/`）：

```bash
# 示例：克隆到本地后放入你的 skills 目录
git clone https://github.com/van7517/aigc-vanish.git
```

安装后可直接用自然语言触发，也可以显式指定模式：

- `帮我用 aigc-vanish 过一下朱雀检测，保持公众号口吻` → 自动走 `zhuque`（L1 默认）
- `朱雀还是标红了第 2、4 段，锁定其他段，帮我升 L2/L3 定点改` → 定点加码或触发重排
- `这段是毕业论文，帮我按 cnki 模式降知网 AIGC` → 按需加载 `cnki-oldschool.md`
- `这段论文要同时过知网和朱雀，走 dual-academic` → 加载 `cnki-oldschool.md` + `dual-and-escape.md`
- `这段英文 Abstract 走 en-academic 降 AI` → 加载 `en-academic.md`

### 2. 手动投喂（无 Skill 框架环境）

- **过朱雀**：直接复制 `SKILL.md` + `references/zhuque-playbook.md` 作为系统提示词，然后发正文（建议每次 **500–1200 字**）。
- **过知网**：直接复制 `references/cnki-oldschool.md` 作为系统提示词，按小节投喂 **500–1200 字**；注意同步处理短过渡句与文字总结大表。
- **双检 / 顽固段**：在对应基座后补充 `references/dual-and-escape.md` 的策略段落即可。

---

## 方法来源与致谢

本仓库为原创重构与工程化整合，思路综合借鉴并致谢以下三个公开项目与社区讨论：

1. **[mengxizhuo/fuckAIGC](https://github.com/mengxizhuo/fuckAIGC)** — 知网 AIGC 逆向校准、老派教科书低概率语法构件、现代优雅润色陷阱词双黑名单，以及 250–350 字跨段 / 跨表滑窗防连坐思路。
2. **[mumu-0922/GankAIGC](https://github.com/mumu-0922/GankAIGC)** — 消括号无缝融入正文、顽固段「事实卡片三路重排」逃逸策略、英文论文中转机械回译范式，以及锁定已通过段的安全护栏思路。
3. **[LINUX DO 主题帖 #3246071](https://linux.do/t/topic/3246071)**（含高赞 [#17 楼](https://linux.do/t/topic/3246071/17)） — 新版腾讯朱雀对规范标点过拟合的实测观察，以及「标点格式 / 语法句法 / 结构风格 / 字词微瑕」四维反检测特征库与跨维度随机克制组合经验。

---

## 免责声明与合规说明

- 本项目仅用于**写作风格自然化、消除机器润色腔与降低 AIGC 检测系统的误判风险**，严禁用于抄袭、代写或其他学术不端行为。
- 改写结果必须由作者本人逐字核对，确保事实、数据、引用及学术结论准确无误；不同检测平台算法持续更新，请结合实际复测结果与所在机构规范合理使用。

---

## License

[MIT](./LICENSE)
