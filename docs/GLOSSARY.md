# Glossary

这是项目术语表。状态为 `draft` 的术语可在样章阶段调整；状态为 `locked` 的术语只有在全局替换计划下才能修改。

| English | 简体中文 | Status | Notes |
| --- | --- | --- | --- |
| Action | 动作 | locked | RL 语境，不译“行动” |
| Action space | 动作空间 | locked |  |
| Action-value function | 动作价值函数 | locked | Q 函数语境 |
| Actor-Critic | actor-critic 方法 | locked | 避免译为“演员-评论家” |
| Agent | 智能体 | locked | 避免译为“代理”，除非是 proxy 语境 |
| Agentic AI | 智能体式 AI | locked | 项目工作译法 |
| Agentic system | 智能体式系统 | locked |  |
| Agent orchestration | 智能体编排 | draft | 也可按上下文写“编排” |
| Agent-to-Agent Communication | 智能体间通信 | draft | 保留 A2A |
| Alignment | 对齐 | locked | LLM alignment 语境 |
| Attention head | 注意力头 | draft | Transformer 语境，可按上下文保留 head |
| Attention sink | attention sink | draft | 可解释为“注意力倾倒位置”；技术名首次保留英文 |
| Advantage | 优势 | locked | RL/PPO 语境 |
| Advantage function | 优势函数 | locked |  |
| Autonomous agent | 自主智能体 | draft |  |
| Baseline | 基线 | locked | RL 方差降低语境 |
| Bellman equations | Bellman 方程 | locked | 保留 Bellman，不译“贝尔曼” |
| Best-of-N | Best-of-N | draft | 保留英文，必要时解释为“从 N 个候选中择优” |
| Bias-variance tradeoff | 偏差-方差权衡 | locked |  |
| Bradley-Terry model | Bradley-Terry 模型 | draft | 偏好建模语境 |
| Bootstrapping | 自举 | draft | RL 中指用估计更新估计，必要时解释 |
| Chain-of-thought | 思维链 | draft | 可保留 CoT |
| Chosen response | 被选中响应 | draft | 偏好数据中的 preferred / winning response |
| Clipped objective | 裁剪目标 | draft | PPO 语境 |
| Clipped surrogate objective | 裁剪替代目标 | draft | PPO 语境 |
| Collective communication | collective communication | draft | 分布式训练原语，必要时解释为“集合通信” |
| Constrained decoding | constrained decoding | draft | 结构化输出语境；也可写 guided decoding |
| Continuous batching | 连续批处理 | draft | vLLM / serving 语境 |
| Context window | 上下文窗口 | draft |  |
| CUDA core | CUDA core | draft | GPU 硬件术语，保留英文 |
| Deep Q-Networks | 深度 Q 网络 | locked | DQN |
| Direct Preference Optimization | 直接偏好优化 | draft | DPO |
| Discount factor | 折扣因子 | locked |  |
| Entropy bonus | 熵奖励项 | draft | PPO 损失中的探索项 |
| Environment | 环境 | locked | RL 语境 |
| Episode | 回合 | draft | RL episode |
| Exact Optimization | 精确优化 | draft | EXO |
| Experience replay | 经验回放 | locked |  |
| f-divergence | f-散度 | draft | f-DPO 语境 |
| Fine-tuning | 微调 | draft |  |
| Fertility | 分词膨胀率 | draft | tokenization 语境，指 tokens-per-word |
| Forward KL | 正向 KL | draft | mode-covering 语境 |
| Foundation model | 基础模型 | draft | 与 base model 译法后续统一 |
| GPU memory hierarchy | GPU 内存层次结构 | draft |  |
| Generalized Advantage Estimation | 广义优势估计 | locked | GAE |
| Generation | 生成 | draft |  |
| Group-relative normalization | 组相对归一化 | draft | GRPO / RLVR 语境 |
| Gradient | 梯度 | draft |  |
| Group Relative Policy Optimization | 组相对策略优化 | draft | GRPO |
| Grouped-query attention | grouped-query attention | draft | 保留 GQA，必要时解释为“分组查询注意力” |
| Hallucination | 幻觉 | draft |  |
| Harness | 运行框架 | locked | 智能体系统中可写“智能体运行框架” |
| Human-in-the-loop | human-in-the-loop | draft | 保留英文，必要时解释为“人在回路中” |
| In-context learning | 上下文内学习 | draft |  |
| Identity Preference Optimization | 恒等偏好优化 | draft | IPO |
| Implicit reward | 隐式奖励 | draft | DPO / preference optimization 语境 |
| Inference | 模型推理 | locked | 需要和 reasoning 区分时使用 |
| Importance sampling | 重要性采样 | draft | PPO / off-policy correction 语境 |
| Jensen-Shannon divergence | Jensen-Shannon 散度 | draft | 可保留 JS divergence |
| Knowledge distillation | 知识蒸馏 | draft | LLM 压缩语境 |
| KV cache | KV cache | draft | 保留英文，必要时解释为 key/value 缓存 |
| Large language model | 大语言模型 | draft | LLM |
| Label noise | 标签噪声 | draft | 偏好标注质量语境 |
| LambdaRank | LambdaRank | draft | 排序学习方法，保留英文 |
| Length bias | 长度偏差 | draft | 奖励模型常见偏差 |
| Likelihood collapse | 似然坍缩 | draft | DPO 失效模式 |
| ListMLE | ListMLE | draft | listwise 排序损失 |
| ListNet | ListNet | draft | listwise 排序损失 |
| Listwise reward model | listwise 奖励模型 | draft | 从完整排序中学习奖励 |
| Log-derivative trick | 对数导数技巧 | draft | 可首次保留英文 |
| Markov Decision Process | 马尔可夫决策过程 | locked | 首次写“马尔可夫决策过程（MDP）” |
| Markov property | 马尔可夫性质 | locked |  |
| Memory | 记忆 | draft | 智能体 memory 语境 |
| Model-based | 基于模型 | locked | RL 方法分类 |
| Model Context Protocol | 模型上下文协议 | locked | 首次写“模型上下文协议（Model Context Protocol，MCP）” |
| Model-free | 无模型 | locked | RL 方法分类 |
| Monte Carlo | 蒙特卡洛 | locked | 可保留 MC |
| Multi-agent system | 多智能体系统 | draft |  |
| Multi-head latent attention | multi-head latent attention | draft | 保留 MLA，必要时解释低秩潜空间 KV 压缩 |
| Mixture of Experts | 专家混合模型 | draft | MoE |
| NDCG | NDCG | draft | 排序指标，保留英文 |
| Noise-Contrastive Alignment | 噪声对比对齐 | draft | NCA |
| Off-policy | 离策略 | locked | 不用“异策略” |
| On-policy | 同策略 | locked |  |
| PagedAttention | PagedAttention | draft | vLLM 核心机制，保留英文 |
| Parameter-efficient fine-tuning | 参数高效微调 | draft | PEFT |
| Low-Rank Adaptation | 低秩适配 | draft | LoRA，标题或算法名可保留英文 |
| Policy | 策略 | locked | RL 语境 |
| Policy gradient | 策略梯度 | draft |  |
| Plackett-Luce model | Plackett-Luce 模型 | draft | Bradley-Terry 的 listwise 扩展 |
| Preference optimization | 偏好优化 | draft |  |
| Prefix caching | 前缀缓存 | draft | vLLM serving 语境 |
| Probability ratio | 概率比率 | draft | PPO 中 $r_t(\theta)$ |
| Proximal Policy Optimization | 近端策略优化 | draft | PPO |
| Pipeline | 流程 | draft | 标题中可写“开发流程”，避免滥用“管线” |
| Post-training | 后训练 | draft |  |
| Q-Learning | Q-learning | locked | 标题和正文统一用 Q-learning |
| Quantization | 量化 | draft | 模型压缩和模型推理语境 |
| QLoRA | QLoRA | draft | 保留英文，必要时解释为量化 LoRA |
| KL constraint | KL 约束 | draft | LLM RL 语境 |
| KL anchoring | KL 锚定 | draft | 保持接近参考策略，防止奖励黑客 |
| Kahneman-Tversky Optimization | Kahneman-Tversky 优化 | draft | KTO |
| Odds ratio | 胜算比 | draft | ORPO 语境 |
| Odds Ratio Preference Optimization | 胜算比偏好优化 | draft | ORPO |
| Offline DPO | Offline DPO | draft | 也可解释为“离线 DPO” |
| Online DPO | Online DPO | draft | 也可解释为“在线 DPO” |
| Reasoning | 推理能力 / 推理过程 | locked | 按语境选择 |
| Reference-free | 无参考 | draft | 偏好优化语境，指不使用参考模型 |
| Rejected response | 被拒绝响应 | draft | 偏好数据中的 non-preferred / losing response |
| Rejection Sampling Fine-Tuning | 拒绝采样微调 | draft | RFT |
| Reinforcement learning | 强化学习 | locked | 首次写“强化学习（Reinforcement Learning，RL）” |
| Reinforcement learning from human feedback | 基于人类反馈的强化学习 | draft | RLHF |
| Reverse KL | 反向 KL | draft | mode-seeking 语境 |
| Robust DPO | 鲁棒 DPO | draft | 偏好标签噪声场景 |
| Rotary positional embedding | 旋转位置嵌入 | draft | RoPE，首次可写“旋转位置嵌入（RoPE）” |
| Replay buffer | 回放缓冲区 | locked | 不译“重放缓冲区” |
| Retrieval-augmented generation | 检索增强生成 | draft | RAG |
| Return | 回报 | locked | cumulative discounted reward 译“累积折扣回报” |
| Reward | 奖励 | locked | 与 reward model 区分 |
| Reward function | 奖励函数 | locked |  |
| Reward hacking | 奖励黑客 | locked |  |
| Reward model | 奖励模型 | draft |  |
| Rule-based reward | 基于规则的奖励 | draft | RLVR 中常见 |
| RankNet | RankNet | draft | 排序学习方法，保留英文 |
| Reward shaping | 奖励塑形 | locked |  |
| RMSNorm | RMSNorm | draft | 保留英文，必要时解释为 root mean square normalization |
| Outcome reward | 结果奖励 | draft | 与 process reward 区分 |
| Process reward | 过程奖励 | draft | 与 outcome reward 区分 |
| Potential-Based Reward Shaping | 基于势函数的奖励塑形 | draft | PBRS |
| Reference policy | 参考策略 | draft | LLM RL 中通常指 SFT/reference model |
| Reinforcement learning with verifiable rewards | 基于可验证奖励的 RL | draft | RLVR |
| Rollout | rollout | draft | 必要时解释为“采样轨迹” |
| Rollout buffer | rollout 缓冲区 | draft | PPO / GRPO，同策略短期数据缓冲区 |
| State | 状态 | locked | RL 语境 |
| State space | 状态空间 | locked |  |
| Simple Preference Optimization | 简单偏好优化 | draft | SimPO |
| Sequence Likelihood Calibration | 序列似然校准 | draft | SLiC-HF |
| Speculative decoding | 推测解码 | draft | 模型推理加速方法 |
| Supervised fine-tuning | 监督微调 | draft | SFT |
| SwiGLU | SwiGLU | draft | 保留英文，前馈网络激活函数 |
| Surrogate objective | 替代目标 | draft | PPO/TRPO 语境 |
| Target network | 目标网络 | locked | DQN 语境 |
| TD error | TD 误差 | locked | 不译“TD 错误” |
| TD target | TD 目标 | locked |  |
| Temporal Difference Learning | 时序差分学习 | locked | 首次写“时序差分（TD）学习” |
| Tensor Core | Tensor Core | draft | GPU 硬件术语，保留英文 |
| Test-time scaling | 测试时扩展 | draft | 也可讨论“测试时缩放”是否更合适 |
| Tool use | 工具使用 | draft |  |
| Trajectory | 轨迹 | draft | RL/agent 语境 |
| Transition function | 转移函数 | draft | $P(s'\|s,a)$ 保持公式不变 |
| Transformer | Transformer | draft | 保留英文 |
| Token | token | draft | 不强译为“词元”，除非解释 tokenization |
| Tokenization | 分词 | draft | 必要时写“token 化” |
| Trust region | 信任域 | draft | TRPO/PPO 语境 |
| Trust Region DPO | 信任域 DPO | draft | TR-DPO |
| Trust Region Policy Optimization | 信任域策略优化 | draft | TRPO |
| Value head | 价值头 | draft | PPO critic / scalar value output |
| Value function | 价值函数 | locked |  |

## 补充术语

下列术语在全书翻译和术语统一过程中确认或新增。未注明者状态为 `draft`。

| English | 简体中文 | Status | Notes |
| --- | --- | --- | --- |
| Constrained generation | 约束生成 | draft | 与 constrained decoding 区分；ch25 已统一 |
| Distribution shift | 分布偏移 | draft | 不译“分布漂移”；ch08 已统一 |
| Embedding | embedding | draft | 保留英文，首次可括注“嵌入”；ch16 仍有“嵌入/embedding”混用，待统一 |
| Episodic memory | 情节记忆 | draft | 不译“情景记忆”；ch28 已统一 |
| Guardrails | 护栏 | draft | 也作“安全护栏”；ch15 仍用“安全护栏”，待统一 |
| Observation | 观测 | draft | RL/环境形式化语境用“观测”（与状态/动作配套）；ReAct 的 Observe 步骤可作“观察”；ch20 仍用“观察”，待定 |
| Replay buffer | 回放缓冲区 | locked | 不译“重放缓冲区”；ch11 残留英文已统一为“回放缓冲区” |
| Self-correction | 自我纠错 | draft | 也作“自我纠正”；ch12 仍用“自我纠正”，待统一 |
| Stigmergy | 间接协作（Stigmergy） | draft | ch24 多智能体协调机制 |

补充确认：Action 在 RL 和智能体动作语境中统一译为“动作”；ReAct 模式名中的 “Reason + Act” 可按语境译为“推理 + 行动”。

### 待定术语决策

- **Test-time scaling**：词表 draft 值为“测试时扩展”，但 ch13（深入章节）正文统一用“测试时缩放”。二者均可，需二选一定稿——建议统一为“测试时缩放”（与 ch13 现状一致、改动最小），或保留“测试时扩展”（词表现值）后改 ch13。
