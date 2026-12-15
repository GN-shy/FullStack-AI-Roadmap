# Ajax 与 Axios

HTTP 请求、Ajax、Axios 配置与拦截器、Promise 和异步编程。

## 笔记索引

- **[Ajax 基础与 Axios 请求](1.%20Ajax%20%E5%9F%BA%E7%A1%80%E4%B8%8E%20Axios%20%E8%AF%B7%E6%B1%82.md)** — Ajax 概念、引入 Axios、URL 统一资源定位符、URL 查询参数与 params、地区查询与数组渲染、常用请求方法、data 请求体与注册、Axios 错误处理。
- **[HTTP 协议与接口文档](2.%20HTTP%20%E5%8D%8F%E8%AE%AE%E4%B8%8E%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3.md)** — HTTP 协议、请求报文、请求报文调试（Network）、响应报文、HTTP 状态码、接口文档。
- **[表单数据与登录案例](3.%20%E8%A1%A8%E5%8D%95%E6%95%B0%E6%8D%AE%E4%B8%8E%E7%99%BB%E5%BD%95%E6%A1%88%E4%BE%8B.md)** — 表单元素与事件、DOM 获取与输入校验、Bootstrap Alert 提示框与定时器、form-serialize 表单收集插件、登录案例：收集、校验、提交与提示。
- **[Bootstrap 弹框与图书管理](4.%20Bootstrap%20%E5%BC%B9%E6%A1%86%E4%B8%8E%E5%9B%BE%E4%B9%A6%E7%AE%A1%E7%90%86.md)** — Bootstrap Modal 弹框结构、属性控制与 JavaScript 控制、图书管理接口与数据结构、查询与渲染图书列表、新增图书、删除图书与事件委托、编辑图书：查询详情与数据回显、编辑图书：提交修改。
- **[文件上传与个人信息设置](5.%20%E6%96%87%E4%BB%B6%E4%B8%8A%E4%BC%A0%E4%B8%8E%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF%E8%AE%BE%E7%BD%AE.md)** — 文件选择与 File 对象、FormData 表单数据对象、Axios 图片上传、更换背景图片与 localStorage、个人信息设置：获取与回显、个人信息设置：头像修改、个人信息设置：保存表单、Bootstrap Toast 提示框。
- **[XMLHttpRequest 与 JSON 数据](6.%20XMLHttpRequest%20%E4%B8%8E%20JSON%20%E6%95%B0%E6%8D%AE.md)** — XMLHttpRequest 基本使用、JSON 数据转换、XHR 查询参数、URLSearchParams 与地区查询、XHR 数据提交与请求头、XHR 成功与失败判断。
- **[Promise 基础与 Axios 原理封装](7.%20Promise%20%E5%9F%BA%E7%A1%80%E4%B8%8E%20Axios%20%E5%8E%9F%E7%90%86%E5%B0%81%E8%A3%85.md)** — Promise 基本概念、Promise 状态、Promise 成功与失败处理、Promise 与 XHR 结合、封装简易 Axios：基础请求、封装简易 Axios：params 查询参数、封装简易 Axios：data 请求体与完整实现。
- **[天气预报综合案例](8.%20%E5%A4%A9%E6%B0%94%E9%A2%84%E6%8A%A5%E7%BB%BC%E5%90%88%E6%A1%88%E4%BE%8B.md)** — 项目结构与请求工具、天气接口与默认城市、天气对象与页面渲染、搜索城市列表、切换城市天气、搜索列表的显示与隐藏。
- **[异步编程与 Promise 链式调用](9.%20%E5%BC%82%E6%AD%A5%E7%BC%96%E7%A8%8B%E4%B8%8E%20Promise%20%E9%93%BE%E5%BC%8F%E8%B0%83%E7%94%A8.md)** — 同步与异步代码、回调函数地狱、Promise 链式调用、链式调用解决回调地狱、async 函数与 await、async/await 改写省市区查询、try/catch 捕获异步错误。
- **[事件循环与并发请求](10.%20%E4%BA%8B%E4%BB%B6%E5%BE%AA%E7%8E%AF%E4%B8%8E%E5%B9%B6%E5%8F%91%E8%AF%B7%E6%B1%82.md)** — JavaScript 单线程与事件循环、调用栈、宿主环境与任务队列、宏任务与微任务、事件循环综合执行顺序、Promise.all 静态方法、多城市天气并发请求、商品分类：并发获取二级分类。
- **[省市区联动与学习反馈](11.%20%E7%9C%81%E5%B8%82%E5%8C%BA%E8%81%94%E5%8A%A8%E4%B8%8E%E5%AD%A6%E4%B9%A0%E5%8F%8D%E9%A6%88.md)** — 省市区联动的页面结构、初始化省份下拉菜单、选择省份：城市列表与清空地区、选择城市：地区列表、学习反馈数据提交。
- **[接口模块化与登录认证](%E6%8E%A5%E5%8F%A3%E6%A8%A1%E5%9D%97%E5%8C%96%E4%B8%8E%E7%99%BB%E5%BD%95%E8%AE%A4%E8%AF%81.md)** — 工程目录结构、request.js 公共请求工具、API 接口函数、页面调用接口、Token 登录流程、黑马头条登录接口、退出登录与权限检查、CORS 与代理。
- **[请求配置与数据提交](%E8%AF%B7%E6%B1%82%E9%85%8D%E7%BD%AE%E4%B8%8E%E6%95%B0%E6%8D%AE%E6%8F%90%E4%BA%A4.md)** — URL 与 params 查询参数、data 请求体、headers 请求头、JSON 格式、URL 编码表单、FormData 与文件上传、timeout 超时时间、responseType 响应类型（进阶补充）、配置项归纳。
- **[响应结构与异步异常处理](%E5%93%8D%E5%BA%94%E7%BB%93%E6%9E%84%E4%B8%8E%E5%BC%82%E6%AD%A5%E5%BC%82%E5%B8%B8%E5%A4%84%E7%90%86.md)** — Axios 响应对象、result.data.data 双层结构、then、catch、finally、async 和 await、try、catch、finally 与按钮状态、HTTP 状态与业务状态、AxiosError 与错误分类、validateStatus 自定义 HTTP 成功条件（进阶补充）、Promise.all 并发请求。
- **[ajax](ajax.md)** — Ajax、浏览器、页面和 Ajax、HTTP 请求与响应、浏览器请求客户端、Axios 的配置、别名与响应结构、同源策略、CORS、代理与凭据、Token、登录状态与调试、JavaScript 与 DOM、DOM、事件与员工列表。
- **[Axios 基础与请求方式](Axios%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%AF%B7%E6%B1%82%E6%96%B9%E5%BC%8F.md)** — Axios 概念、引入 Axios、axios(config) 基本语法、GET 查询资源、POST 提交数据、PUT 与 PATCH 修改资源、DELETE 删除资源、请求别名总结。
- **[Axios 实例与请求响应拦截器](Axios%20%E5%AE%9E%E4%BE%8B%E4%B8%8E%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E6%8B%A6%E6%88%AA%E5%99%A8.md)** — 公共配置 defaults、axios.create() 独立实例、请求拦截器、响应拦截器、统一处理 401 与 403、错误继续传播、移除拦截器（进阶补充）、完整调用流程。
- **[Axios 原理封装与进阶请求控制](Axios%20%E5%8E%9F%E7%90%86%E5%B0%81%E8%A3%85%E4%B8%8E%E8%BF%9B%E9%98%B6%E8%AF%B7%E6%B1%82%E6%8E%A7%E5%88%B6.md)** — XHR 与 Promise 的关系、myAxios 支持配置对象、AbortController 取消请求（进阶补充）、防止旧请求覆盖新结果（进阶补充）、上传进度（进阶补充）、Network 调试与故障定位、请求重试原则（进阶补充）。
