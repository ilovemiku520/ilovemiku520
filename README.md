<p align="center">
  <a href="https://x.com/Sanye_mitsuyo/status/2094375527863963797">
    <img src="https://raw.githubusercontent.com/ilovemiku520/ilovemiku520/main/assets/miku.webp" alt="Hatsune Miku offering a graphics card — animation by 三夜 (@Sanye_mitsuyo)" width="228">
  </a><br>
  <sub>Hatsune Miku · Animation by <a href="https://x.com/Sanye_mitsuyo/status/2094375527863963797">三夜 (@Sanye_mitsuyo)</a></sub>
</p>

<p align="center">
  <strong>模型评测 · 应用统计 · 文档智能</strong><br>
  I build tools to evaluate models, compare statistical baselines, and review documents.
</p>

## 评测中的三个问题 · Selected pull requests

**评了五道题，为什么只剩三条判定？** 在 [LiveCodeBench #178](https://github.com/LiveCodeBench/LiveCodeBench/pull/178) 的复现用例中，我先跑两题，再续跑三题。续跑时题号又从零开始，旧键 `"0"`、`"1"` 与新键 `0`、`1` 写入 JSON 后重名，读回时就丢了两条记录。提交的补丁为续跑的题目重新编号，回归测试则逐题对照分批运行与一次跑完的结果。

- [Math-Verify #110](https://github.com/huggingface/Math-Verify/pull/110) · **同一道数学题，换个哈希种子就改判？** 我提出在非严格判分时固定变量匹配顺序并同时替换符号，再用正反例检查判分是否一致。
- [nocot-bench #1](https://github.com/neelnanda-io/nocot-bench/pull/1) · **求解器停在了哪个峰？** 我用合成答题数据构造了一个多峰反例，展示原算法如何错过更高的后验峰，并提出改进的搜索方法。

## 代表项目 · Selected projects

| 项目 | 解决的问题 | 查看细节 |
| --- | --- | --- |
| [VCStockRank](https://github.com/ilovemiku520/VCStockRank) | 用同一股票池对照神经网络与 PCA 岭回归，分析换手成本和结果的不确定性。 | [实验报告](https://github.com/ilovemiku520/VCStockRank/blob/main/docs/EXPERIMENT_ANALYSIS.md) |
| [Local File Redactor](https://github.com/ilovemiku520/local-file-redactor) | 结合本地模型、OCR 和规则识别敏感信息，支持逐页复核，检查导出后的文档排版。 | [排版测试](https://github.com/ilovemiku520/local-file-redactor/blob/main/backend/tests/test_office_layout.py) |
| [Prudence Engine](https://github.com/ilovemiku520/prudence-engine) | 在客户分析原型中比较不同服务方案，观察预算和可联系人数如何影响分配。 | [分析方法](https://github.com/ilovemiku520/prudence-engine/blob/master/docs/analytics-methods.md) |
| [Codex Storage Manager](https://github.com/ilovemiku520/codex-storage-manager) | 以只读方式统计工作目录大小，用四个临时文件验证 Windows 长路径下的统计结果。 | [复现实验](https://github.com/ilovemiku520/codex-storage-manager/blob/main/docs/windows-long-paths.md) |

更多作品 · [小鲸求职助手](https://github.com/ilovemiku520/xiaojing-job-assistant) · [C# 单头注意力实现](https://github.com/ilovemiku520/csharp-attention)
