# 姜霖钢 · Jiang Lingang

**AI Agent / LLM 应用方向 · 长江大学 2024 级本科（2028 届）**

我关注 LLM Agent 的工具调用、上下文管理、RAG 与评测，喜欢把原型做成可运行、可测试、能讲清楚取舍的系统。

**求职方向：** 大模型应用 / Agent 开发实习生（北京）  
**到岗时间：** 2027.01.15–02.26 可到京线下（6 周）；之后可远程；每周 4–5 天，可连续 6 个月以上

---

## Selected Projects

### 1. AI 辩论竞技场｜多角色辩论 Agent

每个辩手是一个基于 **Function Calling + ReAct** 的 Agent，自主决定检索资料库或联网搜索；支持流式拼接 `tool_calls`、步数上限、最后一步强制 `tool_choice=none`、工具错误回传，保证流程稳定收敛。

检索侧自建资料库，按 300 字切块，用中文 bigram BM25 检索；发言用 `[S编号]` 标注来源，系统对照资料库识别模型编造的引用编号。前端用 SSE 实时展示搜索步骤、工具调用和逐 token 发言。项目包含 15 个自动化测试和无需 API Key 的离线演示模式。

`Node.js` · `Express` · `React` · `Function Calling` · `RAG / BM25` · `SSE`  
→ [代码与 README](https://github.com/WSZSD-Debug/debate-arena)

### 2. 多源固废低碳转化工艺智能设计系统｜智能配伍 Agent

把配比推荐、强度预测、碳排核算、知识检索等能力封装为工具，由 **Function Calling** 编排；系统约束模型不直接产出数值，无 API Key 时降级为规则解析。知识库包含 104 条来源（专利 80、论文 24）、97 个工艺参数、152 条原子事实，逐条记录出处与复核状态。

团队获“挑战杯”揭榜挂帅专项赛 **特等奖 · 擂主（第一名）**；负责平台与 Agent 开发、软件著作权申请及补正材料。

`Python` · `Streamlit` · `SQLite` · `scikit-learn` · `Function Calling`  
→ [代码与 README](https://github.com/WSZSD-Debug/solid-waste-platform-demo)

### 3. 短期光伏功率概率预测｜项目负责人

用光伏电站一年的 15 分钟级数据（约 2.8 万条样本）预测未来 15/30/60 分钟功率与置信区间。使用滞后、滚动统计和周期编码特征训练 LightGBM；在严格因果条件下，nRMSE 较持续性基线降低 **9.5% / 18.3% / 30.0%**。使用分位数回归 + Conformal 校准，并用滚动窗口在线校准把覆盖率提升到 **0.91 / 0.91 / 0.91**；另完成 36 个候选特征的泄漏审计与三轨因果对照。

`Python` · `pandas` · `LightGBM` · `分位数回归` · `Conformal Prediction`  
→ [代码仓库](https://github.com/WSZSD-Debug/pv-power-forecast)（原始数据与论文稿不公开）

---

## What I Work With

- **Programming:** Python（pandas / NumPy / scikit-learn / LightGBM）、JavaScript / Node.js、SQL（SQLite）、Git
- **LLM / Agent:** OpenAI 兼容 API、Function Calling、ReAct 工具调用、RAG（BM25）、引用校验、SSE
- **AI-assisted development:** Claude Code / Codex 辅助开发；通过测试、离线演示和对照实验验证生成结果

---

## Contact

- Email: [jlgszsd@outlook.com](mailto:jlgszsd@outlook.com)
- GitHub: [@WSZSD-Debug](https://github.com/WSZSD-Debug)

如果你正在招聘 AI Agent / LLM 应用方向的实习生，欢迎联系我。
