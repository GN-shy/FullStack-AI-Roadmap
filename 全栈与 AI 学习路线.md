# 我的全栈与 AI 学习路线

[仓库简介](README.md)

**前端与 Java 全栈**　[01 前端开发](#01-前端开发) · [02 Java SE](#02-java-se) · [03 MySQL](#03-mysql-与数据建模) · [04 Java 全栈](#04-spring-boot-与-java-全栈)

**AI 入门、Agent 与 AI 全栈**　[05 Python 与 FastAPI](#05-python-与-fastapi) · [06 AI 入门](#06-ai-入门) · [07 AI Agent 开发训练营](#07-ai-agent-开发训练营) · [08 AI 全栈开发进阶](#08-ai-全栈开发进阶)

**算法与模型开发**　[09 数据、算法与数学](#09-数据处理数据结构与数学) · [10 机器学习](#10-机器学习与模型评估) · [11 深度学习与 NLP](#11-pytorch深度学习与-nlp) · [12 大模型训练与部署](#12-大模型预训练微调与部署) · [13 多模态与 AI 进阶](#13-多模态与-ai-进阶方向)

## 01 前端开发

1. **HTML**　文档结构 → 语义标签 → 链接、图片、列表、表格 → 表单与原生校验 → 键盘焦点、标签关联和替代文本。
2. **CSS**　选择器、层叠与继承 → 盒模型、文档流和定位 → Flexbox、Grid → 媒体查询与移动适配 → CSS 变量、过渡和动画。
3. **JavaScript**　类型、条件、循环 → 数组、对象、函数 → 作用域、闭包、`this`、原型 → ES 模块 → DOM、事件委托、表单和本地存储。
4. **HTTP 与异步请求**　URL、方法、状态码、请求头、JSON → Promise、事件循环、`async/await` → Fetch、Axios、拦截器、错误处理、取消请求、CORS → DevTools 网络排查。
5. **TypeScript**　基础类型、对象和函数 → 接口、联合类型、类型收窄 → 泛型 → API 响应、组件 Props 与事件类型。
6. **Vue 3**　模板与指令 → `ref`、`reactive`、`computed`、`watch` → Props、事件、插槽、生命周期 → Vue Router、Pinia → Composables。Vue 2 版本差异与旧项目阅读。
7. **前端工程化**　Git 分支与合并 → Node.js、npm → Vite、代理、环境变量、构建与部署 → 组件测试、端到端测试 → Webpack 入口、Loader、Plugin。

## 02 Java SE

1. **Java 基础**　JDK、IDE、编译与调试 → 类型、流程控制、数组、字符串、方法 → `StringBuilder`、日期时间和常用 API。
2. **面向对象**　类与构造方法 → 封装、继承、多态 → 抽象类、接口、组合 → `equals` 与 `hashCode`。
3. **集合与泛型**　`List`、`Set`、`Map` → `ArrayList`、`HashMap` → 泛型、枚举、注解 → Lambda、Stream。
4. **异常与 I/O**　异常分类与堆栈 → 文件和编码 → 字节流、字符流 → NIO、网络 I/O 基础。
5. **并发与 JVM**　线程、同步、线程池 → 栈、堆、类加载与垃圾回收 → 线程栈、内存和耗时排查。

## 03 MySQL 与数据建模

1. **SQL**　数据类型、建表与约束 → 增删改查 → 条件、排序与分页 → 聚合、分组 → 联表、子查询、窗口函数。
2. **表设计**　实体和关系 → 主键、外键、唯一约束 → 范式与数据完整性。
3. **索引优化**　B+ 树、联合索引、覆盖索引和回表 → `EXPLAIN` → 慢查询分析。
4. **事务与维护**　ACID、隔离级别 → MVCC、锁、死锁 → 备份与恢复。

## 04 Spring Boot 与 Java 全栈

1. **Maven 与 Spring**　依赖、构建、测试 → IoC、依赖注入、AOP 基础 → Spring Boot 配置与自动配置。
2. **Spring MVC 与 REST API**　路由、请求响应、DTO → 参数校验、统一异常处理 → OpenAPI 文档。
3. **持久层与事务**　JDBC、连接池 → MyBatis、分页、映射 → 业务层事务 → JPA 基础。
4. **Spring Security**　认证、授权与密码哈希 → Session/Cookie → Token、JWT → 接口与资源权限。
5. **全栈联调**　Vue、Spring Boot 与 MySQL → 表单、分页、登录、权限 → JUnit、Mockito、集成测试 → 请求日志与故障定位。
6. **部署与服务架构**　Linux、环境变量、Docker Compose → Nginx、HTTPS、CI 与回滚 → Redis 缓存、消息队列 → 服务拆分、网关、Spring Cloud。

## 05 Python 与 FastAPI

1. **环境与语法**　解释器、`venv`、包管理 → 基本类型、输入输出、条件、循环 → 列表、元组、字典、集合 → 函数、参数、作用域、推导式。
2. **Python 进阶**　对象与继承 → 文件、编码、异常、模块和包 → 迭代器、生成器、装饰器、上下文管理器、类型注解与正则表达式。
3. **服务开发基础**　HTTP 客户端、JSON、CSV、环境变量 → 日志、`pytest` → `async/await`、线程与进程。
4. **FastAPI**　路由 → Pydantic 参数校验 → 依赖注入与异常处理 → 文件上传、数据库访问、接口测试与流式响应。

## 06 AI 入门

1. **AI 基本概念**　机器学习、深度学习与大模型 → 文本模型、嵌入模型、图像与语音模型 → 训练、推理与应用接入。
2. **LLM 基础**　Token、上下文窗口、消息角色、采样参数、输出长度 → 单轮与多轮对话 → 用量、延迟和成本。
3. **基本模型调用**　模型 API 与密钥管理 → Python 发起请求 → 读取结构化 JSON → 超时、异常与重试 → Ollama 本地模型接口。
4. **最小应用链路**　Vue 输入 → FastAPI 参数校验 → 模型接口 → 单次返回与 SSE 流式输出。

## 07 AI Agent 开发训练营

[极客时间《AI Agent 全栈工程师训练营》](https://u.geekbang.com/subject/35) · 第 1–7 章按顺序学习。

1. **第 1 章 · 模型调用与结构化输出**　LLM API → 流式输出、Schema 校验 → 统一模型服务、路由与调用日志。
2. **第 2 章 · 工具调用与 MCP**　Function Calling、工具参数和结果 → Tool Runtime → MCP 客户端、服务端与工具接入。
3. **第 3 章 · Agent 循环与状态机**　工具选择、执行和退出 → 多步任务与状态管理 → 面向代码库的 Agent。
4. **第 4 章 · 上下文与记忆**　任务上下文、会话状态与记忆 → 检索代码库 → 把检索结果交给 Agent。
5. **第 5 章 · 多 Agent 与评估**　子任务分工与交接 → Skills → 任务完成率、工具调用与回归评估。
6. **第 6 章 · 工程化与部署**　打包部署 → 日志、指标与调用链 → 故障排查和回退。
7. **第 7 章 · 综合交付**　把交互界面、任务执行、工具调用、检索、评估和部署连接成可用的应用。

## 08 AI 全栈开发进阶

1. **低代码工作流（Coze／扣子、Dify）**　Coze 的输入输出、节点和变量 → 模型、插件和知识库节点 → 条件、循环、并行、代码节点与错误分支 → 试跑、日志与发布。再用 Dify 对照同类流程及 API 接入。
2. **LangChain 与代码式工作流**　模型适配包、消息对象、`init_chat_model` → `invoke`、`stream`、`batch` → Pydantic 和 `with_structured_output` → 组件组合、`bind_tools`、`create_agent` → LangGraph 状态、节点、路由、检查点和人工确认。
3. **文档与知识库 RAG**　PDF、DOCX、网页、OCR → `Document`、加载器与切分器 → Embedding、向量库与 Retriever → pgvector 或 Milvus → BM25、混合检索、重排与引用 → 增量索引、权限过滤。
4. **实用 AI 功能**　问答、摘要、分类、结构化抽取、文本生成 → 图像理解、文档识别、语音识别与合成 → 多模态输入、文件存储和结果呈现。
5. **AI 前端与后端**　Vue 对话、上传、引用、工具审批和任务进度 → FastAPI、登录授权、会话与数据库 → SSE、异步队列、取消、失败恢复与幂等。
6. **质量与运行**　固定测试集 → RAG 的 Recall@K、引用和拒答 → Agent 的任务完成率和工具正确率 → Ragas、Langfuse 或 LangSmith → 版本管理、限流、隐私、成本和可观测性。
7. **完整 AI 全栈交付**　Vue + FastAPI + 模型接口 + 知识库 + Agent 工具 → Docker、CI、日志与监控 → 上线、用户反馈和回滚。

## 09 数据处理、数据结构与数学

1. **NumPy**　`ndarray`、形状、数据类型和索引 → 广播、向量化 → 点积和矩阵乘法。
2. **pandas 与 Matplotlib**　Jupyter、`Series`、`DataFrame` → CSV、Excel 和 SQL → 筛选、排序、缺失值、去重、类型转换 → `merge`、`concat`、`groupby`、透视表和时间序列 → 图表与数据质量记录。
3. **数据结构与算法**　时间和空间复杂度 → 数组、哈希表、链表、栈、队列 → 排序、二分、双指针和滑动窗口 → 树、堆、图、BFS/DFS → 回溯、贪心和动态规划。
4. **线性代数**　向量、矩阵、点积、范数 → 线性变换 → 特征值、特征向量与降维基础。
5. **微积分、概率与统计**　导数、偏导、链式法则、梯度 → 梯度下降与最小二乘 → 条件概率、期望、方差、常见分布、抽样与假设检验。

## 10 机器学习与模型评估

1. **scikit-learn 数据流程**　目标定义与基线 → 训练、验证、测试集 → 编码、标准化、特征工程、Pipeline → 交叉验证、调参与防止数据泄漏。
2. **监督学习**　线性回归、逻辑回归 → KNN、朴素贝叶斯、SVM → 决策树、随机森林、梯度提升。
3. **无监督学习**　K-means、距离度量和特征尺度 → PCA 降维 → 聚类效果与信息损失。
4. **评估与误差分析**　MAE、RMSE → 混淆矩阵、精确率、召回率、F1、PR 曲线 → 类别不平衡、阈值、过拟合、特征贡献与错误样本分析。

## 11 PyTorch、深度学习与 NLP

1. **PyTorch**　张量、设备 → Dataset、DataLoader → `nn.Module`、损失函数和自动求导 → 优化器 → 训练、验证、保存权重与加载。
2. **神经网络**　感知机、MLP、激活函数、反向传播 → 初始化、学习率、Adam、Dropout、正则化和早停 → CNN、RNN、LSTM、GRU 与 Seq2Seq。
3. **传统 NLP**　分词、n-gram、TF-IDF → Word2Vec（CBOW、Skip-gram）、FastText → 文本分类、词性标注、命名实体识别。
4. **Transformer**　子词分词、Token ID、嵌入与位置表示 → Q/K/V、softmax、多头注意力和掩码 → 残差、归一化、前馈层 → BERT、GPT 与编码器—解码器。

## 12 大模型预训练、微调与部署

1. **小模型预训练**　Hugging Face Tokenizers、Datasets、Transformers → 自回归目标、交叉熵 → 小语料训练、验证损失、困惑度与生成评估（BLEU、ROUGE）。
2. **训练数据**　采集、清洗、去重、标注、格式化 → 数据比例、质量、许可 → 数据版本与训练、验证、测试隔离。
3. **迁移学习与微调**　全量微调 → SFT → PEFT、Adapter、LoRA、QLoRA → 微调前后固定评估 → 模型蒸馏。
4. **对齐与模型架构**　偏好数据、奖励模型、DPO → RLHF、PPO、GRPO → MoE 与公开模型技术报告。
5. **推理与服务化**　半精度、量化、GPTQ → KV Cache、预填充与解码 → FlashAttention、连续批处理、vLLM → 首 Token 延迟、吞吐、显存和质量测量。
6. **训练工程与模型维护**　GPU 显存、混合精度、梯度累积和检查点 → 数据并行、FSDP、DeepSpeed/ZeRO → MLflow、模型版本、灰度发布、漂移监测与回滚。

## 13 多模态与 AI 进阶方向

1. **计算机视觉**　图像预处理、数据增强 → CNN、ResNet → 分类、检测、分割 → YOLO、Vision Transformer → 准确率、IoU、mAP。
2. **图文与语音**　CLIP 图文对齐 → 视觉语言模型、图像问答、文档理解 → 扩散模型、前向加噪、反向去噪与 Stable Diffusion → 语音识别和语音合成。
3. **搜索与推荐**　倒排索引、召回、排序、重排 → 内容推荐与协同过滤 → 向量召回 → 离线指标、A/B 测试和反馈偏差。
4. **时间序列**　趋势、季节性、滑动窗口与时间切分 → 统计基线 → 树模型和深度模型。
5. **强化学习**　马尔可夫决策过程、奖励与价值函数 → Q-learning、DQN → 策略梯度、Actor-Critic、PPO。
6. **AI 基础设施**　数据管道、批处理、任务调度 → 数据与模型版本 → 服务监控、GPU 管理 → Kubernetes 与分布式数据处理。
