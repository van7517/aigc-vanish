# 英文论文降 AI 手册（`en-academic` · 中转回译范式）

适用于英文学术论文、摘要、实验讨论或技术报告的降 AIGC 改写。核心思想不是换高级同义词（那只会拉低困惑度），而是借中文句法结构打散英文大模型的默认预测路径。

---

## 一、三步内部执行流程（只输出最终英文）

### 步骤 1：直译为顺畅中文（内部步骤）
将输入的英文段落按中文自然表达习惯直译，确保对象、方法、参数、数据、因果关系和引文 100% 准确。

### 步骤 2：中文结构化去修辞（内部步骤）
对中文译文只做**中性、客观的结构调整**：
- 扩展紧凑动词为过程表达（如「实现」→「得以实现」；「分析」→「进行了分析」）；
- 适当补入中性连接辅助词（`所`、`的`、`之中`、`方面`、`以及`），拆开整齐的对称长句；
- **禁用主观修辞与 AI 高频修饰词**：不要加入 `细致的`、`稳健的`、`深入的`、`关键性的` 等评价词；
- **禁用破折号（—）与省略号（…）**等风格化标点。

### 步骤 3：逐字机械回译英文（输出步骤）
将步骤 2 的中文**贴着中文词序与结构**逐字回译回英文，遵守两条铁律：
1. **结构优先**：保留源自中文逻辑的句法节奏与语序特征，宁可略显平实生硬，也不要重新润色成地道华丽的母语学术腔。
2. **基础词汇优先**：每个概念优先选用最基础、最直接的常见英文词（如 `show / use / help / make / drop / change / important`），主动拒绝模型偏爱的“华丽高频词”。

---

## 二、英文 AI 高频词与模板连接词黑名单

改写后检查并尽量清空以下高频词（除非原文属于不可替换的统计学专用表述，如 `statistically significant p < 0.05`）：

- **形容词 / 副词**：`crucial`, `pivotal`, `significant`, `comprehensive`, `robust`, `meticulous`, `nuanced`, `seamless`, `holistic`, `intricate`, `transformative`, `notably`
- **动词**：`leverage`, `underscore`, `delve`, `highlight`, `foster`, `navigate`, `harness`, `revolutionize`, `streamline`, `facilitate`
- **模板连接词**：`Moreover`, `Furthermore`, `Additionally`, `In conclusion`, `It is worth noting that`, `Consequently`, `Nevertheless`

---

## 三、硬性约束

- 严格锁定专有名词、模型/方法名、公式变量、数字、年份、单位、引用标号（如 `[12]` 或 `(Smith et al., 2024)`）。
- 零拼写错误、零零宽字符、零同形字；语法保持基本正确、学术语义完整。
- 字数控制在原文 **90%–110%** 内。
- 只输出改写后的最终英文段落，不输出中间中文译文、说明或标签。

---

## 四、实战对照示范

**AI 英文原文**：
> Moreover, the proposed framework leverages a comprehensive multi-stage pipeline to achieve robust performance under complex conditions. Experimental results underscore that our approach delivers a significant reduction in latency compared to baseline methods.

**合格回译版（`en-academic`）**：
> Also, the framework we use works through a multi-stage process so that stable results can be obtained under complex conditions. From the test results, it can be seen that this method brings a clear drop in latency when it is compared with the baseline methods.

*要点*：清理了 `Moreover / leverages / comprehensive / robust / underscore / significant`，句法结构带明显平实直述感，词汇回归基础常用词，专业词 `multi-stage / latency / baseline` 与逻辑关系完全保留。
