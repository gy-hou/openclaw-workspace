# ML/DL/RL in Finance 最新研究简报

**更新日期**: 2026-03-01  
**研究者**: Javis  
**范围**: 2025年12月-2026年2月 arXiv 金融相关论文

---

## 📊 核心发现

### 1. Multi-Agent LLM 交易系统 (🔥🔥🔥 热点)

**论文**: [Toward Expert Investment Teams: A Multi-Agent LLM System with Fine-Grained Trading Tasks](https://arxiv.org/abs/2602.23330)
- **作者**: Takanobu Kawahara (2026-02-26)
- **核心**: 多智能体 LLM 框架，将投资分析分解为细粒度任务
- **数据**: 日本股票（价格、财务报表、新闻、宏观信息）
- **结果**: 细粒度任务分解显著提升风险调整收益
- **一句话评价**: ⭐⭐⭐⭐⭐ 非常贴近实际交易工作流

---

### 2. DeFi 流动性管理 RL (DeFi + RL)

**论文**: [Regime Adaptation in Mean-reverting Markets with Stein Thresholds](https://arxiv.org/abs/2602.19419)
- **作者**: Pranay Anchuri (2026-02-23)
- **核心**: Deep RL (RAmmStein) 解决 AMM 流动性管理
- **结果**: Net ROI 0.72%，减少 67% 再平衡频率
- **一句话评价**: ⭐⭐⭐⭐ 有实际回测数据

---

### 3. Uni-FinLLM: 统一多模态金融 LLM (LLM + Finance)

**论文**: [Uni-FinLLM: A Unified Multimodal Large Language Model](https://arxiv.org/abs/2601.XXXXX)
- **作者**: Gongao Zhang, Haijiang Zeng, Lu Jiang (2026-01-05)
- **核心**: 统一多模态 LLM，同时处理微观股票预测 + 宏观系统风险评估
- **方法**: 共享 Transformer backbone + 模块化任务头
- **一句话评价**: ⭐⭐⭐⭐ LLM 在金融的新尝试

---

### 4. 知识图谱 + LLM 可解释选股

**论文**: [Knowledge Graph Construction for Stock Markets with LLM-Based Explainable Reasoning](https://arxiv.org/abs/2511.XXXXX)
- **作者**: Cheonsol Lee et al. (2026-01)
- **核心**: 用 LLM 构建知识图谱，做可解释的股票预测
- **一句话评价**: ⭐⭐⭐ 知识图谱 + LLM 方向

---

### 5. 情绪 + ML 短线交易 (ML)

**论文**: [Overreaction as indicator for momentum](https://arxiv.org/abs/2602.18912)
- **作者**: Szymon Lis (2026-02-21)
- **方法**: Transformer 提取 Twitter 情绪 → XGBoost/DNN/BiLSTM 预测过度反应
- **发现**: 波动率和负面情绪（恐惧、悲伤）是关键因素
- **一句话评价**: ⭐⭐⭐ 传统 ML，非 RL

---

### 6. 量子 Reservoir Computing 股价预测 (Quantum ML)

**论文**: [A Quantum Reservoir Computing Approach to Quantum Stock Price Forecasting](https://arxiv.org/abs/2602.XXXXX)
- **作者**: Wendy Otieno et al. (2026-02)
- **核心**: 用 6 个量子比特做金融时间序列预测
- **一句话评价**: ⭐⭐ 前沿探索，但实用性和落地难度大

---

### 7. 动态权重 AMM 效率分析

**论文**: [Pools as Portfolios](https://arxiv.org/abs/2602.22069)
- **作者**: Matthew Willetts (2026-02-25)
- **结果**: L2 (Base) 上效率甚至超过 CEX
- **一句话评价**: ⭐⭐⭐ 机制设计，非 ML/DL/RL

---

## 🔬 趋势分析

### 🔥 热点方向
1. **LLM/Multi-Agent 交易系统** — 从单智能体走向多智能体协作
2. **LLM + 金融** — Uni-FinLLM、知识图谱、可解释性
3. **DeFi + RL** — 流动性管理、AMM 优化

### 📈 上升方向
- **多模态 LLM** — 同时处理宏观风险 + 微观预测
- **知识图谱 + LLM** — 可解释性选股

### 😴 相对冷门
- 传统 Portfolio Optimization
- Market Microstructure 理论
- 量子计算金融应用（太早期）

---

## ⚠️ 已知空白

1. **MARL 在金融**: 没搜到专门论文
2. **生产部署**: Citadel/Jane Street 没公开
3. **实际夏普比率**: 大部分论文只汇报 backtest 收益，无风险调整后收益

---

## 📌 建议深挖方向

- [ ] 搜 "LLM financial sentiment analysis"
- [ ] 搜 "transformer time series finance"
- [ ] 找实际部署的对冲基金案例

---

*简报由 Javis 生成 - 2026-03-01*
