# 我的全栈与 AI 学习路线

**前端与 Java 全栈 → Python 与 AI 入门 → AI Agent 开发训练营 → AI 全栈开发 → 算法与模型开发**

## 01 前端开发

1. **HTML**　文档结构 → 语义标签 → 链接、图片、列表、表格 → 表单与校验 → 键盘焦点与无障碍。
2. **CSS**　选择器、层叠、继承 → 盒模型、文档流、定位 → Flexbox → Grid → 响应式布局 → 过渡和动画。
3. **JavaScript**　变量与类型 → 数组和对象 → 函数、作用域、闭包 → `this`、原型、ES 模块 → DOM、事件委托和本地存储。
4. **HTTP 与网络请求**　请求方法、状态码、请求头、JSON → Promise、事件循环、`async/await` → Fetch、Axios、请求拦截、错误处理、取消请求、CORS。
5. **TypeScript**　基础类型 → 接口、联合类型和类型收窄 → 泛型 → API 数据与组件类型。
6. **Vue**　Vue 3 与 Vite → 模板与指令 → 响应式 → 生命周期 → 组件通信与插槽 → Composables → Vue Router 4 → Pinia → TypeScript 与工程化 → Vue 2 基础（旧项目识读）。
7. **前端工程化**　Git、Node.js、npm → Vite、环境变量、开发代理与构建 → DevTools → 组件测试与端到端测试 → Webpack 基础。

## 02 Java SE

1. **基础语法**　JDK、IDE、调试 → 数据类型、流程控制、数组、方法 → 字符串、日期和常用 API。
2. **面向对象**　类与构造方法 → 封装、继承、多态 → 抽象类、接口、组合 → `equals` 和 `hashCode`。
3. **集合与泛型**　`List`、`Set`、`Map` → `ArrayList`、`HashMap` → 泛型、枚举、注解 → Lambda、Stream。
4. **I/O 与并发**　异常处理 → 文件与编码 → 字节流、字符流、NIO → 线程、同步与线程池。
5. **JVM**　栈、堆、类加载、垃圾回收 → 线程、内存与耗时排查。

## 03 MySQL 与数据建模

1. **SQL**　建表、约束、增删改查 → 条件、排序与分页 → 聚合、分组 → 联表、子查询、窗口函数。
2. **表设计**　实体关系 → 主键、外键、唯一约束 → 范式与数据完整性。
3. **索引**　B+ 树 → 联合索引、覆盖索引与回表 → `EXPLAIN` 与慢查询。
4. **事务**　ACID、隔离级别 → MVCC、锁、死锁 → 备份与恢复。

## 04 Spring Boot 与 Java 全栈

1. **Spring 基础**　Maven → IoC、依赖注入、AOP → Spring Boot 配置与自动配置。
2. **REST API**　Spring MVC 路由 → DTO、请求校验和统一异常处理 → OpenAPI 文档。
3. **数据访问**　JDBC、连接池 → MyBatis、映射与分页 → 业务事务 → JPA 基础。
4. **登录与权限**　Spring Security → 密码哈希、Session、Cookie → JWT → 接口权限与资源权限。
5. **全栈联调**　Vue + Spring Boot + MySQL → 表单、分页和登录 → JUnit、Mockito 与集成测试。
6. **部署与服务架构**　Linux、Docker Compose、Nginx、HTTPS → CI 与回滚 → Redis、消息队列 → 网关、服务拆分和 Spring Cloud。

## 05 Python 与 FastAPI

1. **Python 基础**　虚拟环境和包管理 → 类型、条件、循环 → 列表、元组、字典、集合 → 函数、作用域与推导式。
2. **Python 进阶**　面向对象 → 模块、包、文件和异常 → 迭代器、生成器、装饰器、上下文管理器 → 类型注解与正则表达式。
3. **服务开发**　HTTP 客户端、JSON、CSV、环境变量 → 日志、`pytest` → `async/await`、线程和进程。
4. **FastAPI**　路由 → Pydantic 校验 → 依赖注入与异常处理 → 文件上传、数据库访问、接口测试与流式响应。

## 06 AI 入门

1. **基本概念**　机器学习、深度学习、大模型 → 文本模型、嵌入模型、视觉与语音模型 → 训练、推理和应用接入。
2. **LLM 基础**　Token、上下文窗口、消息角色、采样参数 → 单轮与多轮对话 → 用量、延迟和成本。
3. **模型调用**　API 与密钥管理 → Python 调用 → 结构化 JSON → 超时与重试 → Ollama 本地模型接口。
4. **应用链路**　Vue 输入 → FastAPI 校验 → 模型接口 → 单次响应与 SSE 流式返回。

## 07 AI Agent 开发

**完整学习 [极客时间《AI Agent 全栈工程师训练营》](https://u.geekbang.com/subject/35) 第 1–7 章。**

1. **模型调用**　LLM API、流式响应、结构化输出、模型路由与调用日志。
2. **工具调用**　Function Calling、参数校验、Tool Runtime、MCP。
3. **Agent 循环**　工具选择与执行、退出条件、多步任务、状态机、代码库 Agent。
4. **上下文与记忆**　任务上下文、会话状态、长期记忆、代码库 RAG。
5. **多 Agent**　任务分工、路由与交接、Skills、Agent Eval。
6. **生产部署**　服务部署、日志、指标、链路追踪、故障排查与回退。
7. **综合交付**　交互界面、任务执行、工具、检索、评估和部署。

## 08 AI 全栈开发进阶

1. **Coze（扣子）与 Dify**　节点、变量和输入输出 → 模型、插件与知识库 → 分支、循环、并行、代码节点 → 调试、错误分支、发布与 API 接入。
2. **LangChain**　模型适配、消息对象、`init_chat_model` → `invoke`、`stream`、`batch` → Pydantic 与结构化输出 → 组件组合 → `bind_tools`、`create_agent`。
3. **LangGraph**　State、节点、边和条件路由 → 并行、循环和子图 → 检查点、任务恢复与人工审批。
4. **RAG 知识库**　PDF、DOCX、网页与 OCR → 文档加载、切分、元数据与 Embedding → 向量库和 Retriever → pgvector 或 Milvus → BM25、混合检索、重排、引用与增量索引。
5. **AI 应用能力**　问答、摘要、分类、结构化抽取 → 图像理解、文档识别、语音识别与合成 → 多模态输入与结果呈现。
6. **AI 前后端**　Vue 对话、上传、引用、任务进度和工具审批 → FastAPI 登录、权限、会话和数据库 → SSE、异步队列、取消、幂等和失败恢复。
7. **评估与交付**　固定测试集 → Recall@K、引用准确性和拒答 → Agent 任务成功率与工具正确率 → Ragas、Langfuse 或 LangSmith → 隐私、限流、成本、监控与回滚。

## 09 数据处理、数据结构与数学

1. **NumPy**　数组、形状、索引、广播和向量化 → 点积与矩阵乘法。
2. **pandas 与 Matplotlib**　Jupyter、CSV、Excel、SQL → 缺失值、去重、类型转换 → 合并、分组、透视表、时间序列与可视化。
3. **数据结构与算法**　复杂度 → 数组、哈希表、链表、栈、队列 → 排序、二分、双指针、滑动窗口 → 树、堆、图、BFS、DFS → 回溯、贪心、动态规划。
4. **数学**　向量、矩阵、范数、特征值 → 导数、偏导、链式法则和梯度下降 → 条件概率、期望、方差、抽样与假设检验。

## 10 机器学习与模型评估

1. **scikit-learn**　任务、基线 → 训练集、验证集、测试集 → 特征工程、预处理、Pipeline → 交叉验证、调参与数据泄漏检查。
2. **监督学习**　线性回归、逻辑回归 → KNN、朴素贝叶斯、SVM → 决策树、随机森林、梯度提升。
3. **无监督学习**　距离度量、K-means → PCA 降维。
4. **评估**　MAE、RMSE → 混淆矩阵、精确率、召回率、F1、PR 曲线 → 类别不平衡、过拟合、阈值和误差分析。

## 11 PyTorch、深度学习与 NLP

1. **PyTorch**　张量与设备 → Dataset、DataLoader → `nn.Module`、损失、自动求导、优化器 → 训练、验证和权重保存。
2. **神经网络**　感知机、MLP、激活函数、反向传播 → 正则化、学习率和早停 → CNN、RNN、LSTM、GRU 与 Seq2Seq。
3. **NLP 基础**　分词、n-gram、TF-IDF、Word2Vec 和 FastText → 文本分类、词性标注、命名实体识别。
4. **Transformer**　子词分词、嵌入、位置表示 → Q/K/V、注意力、掩码 → 残差、归一化和前馈层 → BERT、GPT 与编码器—解码器。

## 12 大模型预训练、微调与部署

1. **小模型预训练**　Hugging Face Tokenizers、Datasets、Transformers → 自回归训练、交叉熵 → 小语料训练、验证损失和困惑度。
2. **训练数据与评估**　清洗、去重、标注、格式化与数据许可 → 训练与评估隔离 → 固定评估集、生成质量与人工抽查。
3. **微调与蒸馏**　全量微调 → SFT → PEFT、Adapter、LoRA、QLoRA → 微调前后评估 → 蒸馏。
4. **模型对齐**　偏好数据与奖励模型 → DPO、RLHF、PPO、GRPO → MoE 与模型技术报告。
5. **推理与部署**　半精度、量化、GPTQ → KV Cache、预填充与解码 → FlashAttention、连续批处理、vLLM → 首 Token 延迟、吞吐、显存和质量。
6. **训练工程**　GPU 显存、混合精度、梯度累积、检查点 → 数据并行、FSDP、DeepSpeed／ZeRO → MLflow、模型版本、灰度发布与回滚。

## 13 多模态与 AI 进阶

1. **计算机视觉**　图像增强 → CNN、ResNet → 分类、检测、分割 → YOLO、ViT → IoU、mAP。
2. **多模态模型**　CLIP、视觉语言模型、文档理解 → 扩散模型、Stable Diffusion → 语音识别与合成。
3. **搜索与推荐**　倒排索引、召回、排序和重排 → 协同过滤、向量召回 → 离线指标与 A/B 测试。
4. **时间序列**　趋势、季节性、滑动窗口和时间切分 → 统计基线 → 树模型与深度模型。
5. **强化学习**　马尔可夫决策过程、奖励和价值函数 → Q-learning、DQN → 策略梯度、Actor-Critic、PPO。
6. **AI 基础设施**　数据管道、批处理、任务调度 → 数据和模型版本 → GPU 管理、服务监控、Kubernetes 与分布式数据处理。
