# 内在认知地图 · Inner Cognitive Mapping

> 一个探索性浏览器测试：观察一个人如何报告内部经验、如何处理陌生结构、如何在变化与不同表征之间保持关系。
>
> **不是**人格测试、**不是** IQ、**不是**「视觉型／听觉型」；没有分数、没有排名、没有标准答案。

**在线测试**（约 25–45 分钟，桌面浏览器）：
https://adawndreamerflingmostry.github.io/inner-cognitive-map/

建议用 Chrome / Edge 桌面版；手机未适配。数据只保存在你的浏览器里，结束后可导出 JSON。

---

## 它是什么

测试有 6 个任务，17 步：

| 任务 | 做什么 |
| --- | --- |
| A 自由想象 | 两句短提示，记录自然出现的经验：画面、声音、词语、身体、空间、情绪、抽象意义等 |
| B 抽象概念 | 把「无限 / 阻碍 / 变化」讲给没见过这个词的人；记录形式、产出、用它推下一步 |
| C 陌生结构 | 看 8 秒图形，记录第一眼、拆分、找关系、假设、重建与几道小检查 |
| D 结构变化 | 判断若干改动是否保持结构、改变了哪些关系；记录判断标准 |
| E 跨表征迁移 | 读一个结构，换成表、图和匹配/预测；记录同构、映射与重新表示 |
| F 回忆 | 真实经历回忆 + 开头场景的受控回忆（与自评置信/生动度对照） |

入口可选 **Form A 标准** 或 **Form B 挑战**；两者不是平行卷，不能直接比分数。

结果页会生成一份**自动初稿**，每条结论带证据类型（E1–E6）、状态、条件、反例与不确定性；`human_reviewed:false` 明示未人工复核。可导出完整 JSON。

## 当前状态（先看这个）

- 当前程序 **v0.1.2**（1A 候选）。它还**不是 1A 通过版**：`docs/1A_验收记录_v0.1.2.md` 记录了 16 条验收，其中 4 通过 / 10 部分 / 2 延期。
- 只有 **1 次作者试测**（Form A，约 32.5 分钟）；**没有** 2–3 人认知访谈、没有大样本、没有信效度分析。
- **Form B 尚未真人试测**；其反常/进阶题可能过难。
- 1A 尚未完成：双浏览器/断网/缩放走查、100 种子选项测试、F2 exact/all-select 测试、E2 干扰项人类阅读测试等。
- 旧 P01 的 C1 关系题、D T4 已标为无效（旧题缺陷）；旧 18/20、6/8 只作历史记录。
- 本项目与 [`认知造影 / Cognitive Contrast`](https://github.com/adawndreamerflingmostry/cognitive-contrast) **独立开发**：不复用其装置、材料、流程；只共享证据模型思想。两者的理论结合目前只是设想，未实现。

## 它想做什么

长期目标：理解一个人独特的思维组织方式，形成一份「思维模型」，让 AI 的讲解更个性化，降低学习复杂内容的痛苦、提高效率。

当前只是第一步：**先让证据可信、可重测、能被验证**，而不是先给人贴标签。测试不承诺「画出完整的你」；它只收集一组可复核的工作假设。

## 文件

```
index.html                             当前测试（v0.1.2，1A 候选；单文件、离线可跑）
inner-cognitive-map_v0.1.2.html        同上，带版本号副本
inner-cognitive-map_v0.1.1.html        v0.1.1 留档（P01 旧数据对照）
docs/
  研究设计_v0.2.md                     完整设计：五层、E1–E6、A–F、数据模型
  研究设计_v0.3_题库与反常任务.md      Form B / 反常 / 难度 / 选项审计
  研究设计_v0.4_评审与实施交接.md      设计评审与 1A/1B 分阶段方案（未全部实现）
  1A_验收记录_v0.1.2.md               16 条 1A 验收的逐项记录
LICENSE                                MIT
```

## 本地运行

直接双击 `index.html`（Chrome / Edge 桌面版最佳；手机未适配）。不需要联网、不需要安装。

## 数据与隐私

- 测试数据只存在本机浏览器；没有服务器上传。
- 结束页可导出 JSON；导出前会确认内容包含原始回答。
- 本仓库**不包含**任何真实受测者的原始回答（作者的 P01 原始数据未发布）。
- 当前 1A：刷新或关页会丢进度（1B 才做恢复）；请一次完成，或结束时先导出。

## 参与

欢迎提 issue，尤其是：

- 哪道题读不懂、有歧义（这是最有价值的反馈）；
- 在哪一步卡住 / 想跳过；
- 浏览器或系统上的显示问题；
- 你按 `docs/1A_验收记录_v0.1.2.md` 跑了 2–3 人访谈或小试，愿意分享匿名结果。

**不建议**把设计文档里的真值/答案键给准备做测试的人看——那会让测试作废。

## 许可

MIT（见 `LICENSE`）。代码、文档与题目可自由使用、修改、转载；引用请注明来源。

## English

**Inner Cognitive Mapping** is an exploratory, unvalidated browser test (~25–45 min) about how a person reports inner experience, handles unfamiliar structures, preserves relations under change, and transfers across representations. It produces an auto-draft, evidence-tagged profile intended as **working hypotheses**, not a personality or ability label. Form A standard / Form B challenge; A and B are not parallel forms. Current version v0.1.2 (1A candidate, not fully passed). No raw participant data is published. MIT licensed.
