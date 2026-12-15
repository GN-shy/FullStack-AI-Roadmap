# Ajax

[文件结构、运行命令和结果](#完整运行示例)

## Ajax 基础

### 浏览器、页面和 Ajax

Ajax（Asynchronous JavaScript and XML）是在当前网页发请求、读取响应并局部更新界面的方式。常用数据格式为 JSON，也可传 XML、文本或二进制。搜索联想、用户名校验、员工筛选都可以用异步请求。请求等待期间，浏览器仍能处理点击和滚动。同步 XHR 会阻塞主线程。

`http://localhost:8787/emps?name=lin` 指本机 8787 端口、路径 `/emps` 和查询参数 `name=lin`。访问该地址需要本地 HTTP 服务正在运行。查询成功但无匹配项时，响应可为 HTTP 200 和 `[]`。接口路径不存在时，通常返回 404。

```html
<button id="check" type="button">开始</button>
<output id="result">尚未开始</output>
<script>
  const button = document.querySelector('#check')
  const result = document.querySelector('#result')
  button.addEventListener('click', () => {
    result.textContent = '正在等待…'
    setTimeout(() => { result.textContent = '等待结束' }, 500)
  })
</script>
```

1. `<button>` 提供事件源，`type="button"` 可避免放进表单时触发默认提交。
2. `querySelector(selector)` 根据 CSS 选择器返回第一个 `Element`，未匹配返回 `null`。`#check` 以 ID 查找。
3. `addEventListener(type, listener, options?)` 注册函数，返回 `undefined`。箭头函数会在点击后执行。
4. `textContent` 写纯文本。`setTimeout(fn, delay)` 在延迟时间到达后安排回调执行，主线程繁忙时还会继续推迟。两次点击会注册两个定时器。等待期间可设置 `button.disabled = true`，回调执行后恢复。

## HTTP 与异步机制

当前脚本先在调用栈运行。定时器、DOM 事件与网络回调由宿主安排后续任务，Promise 的 then 回调进入微任务队列。当前任务退出后会清空相应的微任务，再处理下一个任务。

### HTTP 请求与响应

浏览器用 URL 找接口。`https://example.test:8443/api/emps?name=林#panel` 中，协议是 `https`，主机是 `example.test`，端口是 `8443`，路径是 `/api/emps`，查询参数是 `name`。片段 `#panel` 由浏览器处理，不随 HTTP 请求发送。服务端通过方法、路径、查询参数、请求头和请求体识别动作，响应提供状态码、响应头和可选响应体。HTTPS 给传输提供加密与服务端身份验证。

| 方法 | 常见语义 | 重试判断 |
| --- | --- | --- |
| GET / HEAD | 读取资源 / 只取响应头 | 安全且幂等，仍应限制次数 |
| POST | 创建或执行命令 | 通常非幂等，可由接口定义幂等键 |
| PUT / PATCH | 替换 / 部分修改 | PUT 的语义幂等，PATCH 看具体操作 |
| DELETE | 删除资源 | 语义幂等，重复时响应可不同 |
| OPTIONS | 查询通信选项，常见于 CORS 预检 | 浏览器会自动发送预检 |

| 状态 | 常见含义 | 前端处理 |
| --- | --- | --- |
| 200 / 201 / 204 | 成功 / 已创建 / 无正文 | 204 跳过 JSON 解析 |
| 304 | 条件请求资源未修改 | 由缓存机制复用响应 |
| 400 / 422 | 参数或内容校验失败 | 展示字段错误，允许修改 |
| 401 / 403 | 需认证 / 无权执行 | 重登录或提示权限不足 |
| 404 / 409 | 未找到 / 状态冲突 | 校验路径或刷新数据 |
| 429 | 限流 | 尊重 `Retry-After`，避免立即循环 |
| 500 / 502 / 503 / 504 | 服务端或网关失败 | 保留请求 ID，可控重试 |

```http
POST /api/emps HTTP/1.1
Host: localhost:8787
Accept: application/json
Content-Type: application/json
Authorization: Bearer demo-token

{"name":"林岚","gender":2,"job":2}
```

`Accept` 表示期望的响应媒体类型，`Content-Type` 声明当前消息体的编码。`Cache-Control` 控制缓存，`ETag` / `If-None-Match` 支持条件请求。浏览器自动管理某些头，例如 `Host` 与 `Cookie`。HTTP 200 仍可能包含 `{code: 0, msg:'...', data:null}` 这样的业务失败，判定条件要跟接口合同一致。

Network 面板中，`Headers` 显示 URL、方法、状态与请求/响应头，`Payload` 可查看发出的参数和正文，`Response` 是响应正文，`Preview` 通常是解析后的结构，`Timing` 显示各请求阶段耗时。

### Promise、async、await 与并发

Promise 有 pending、fulfilled、rejected 三种状态，兑现或拒绝后称为 settled。`new Promise(executor)` 会立即同步调用执行器，将 `resolve` 和 `reject` 传进去。`.then(onFulfilled, onRejected?)` 返回新 Promise，回调返回普通值时兑现，抛错时拒绝，返回 Promise 时后续等待其结果。`.catch(onRejected)` 接拒绝，若只打印后正常返回，链会转为兑现。`.finally(callback)` 可收尾，不接收值，通常保留原结果，回调抛错时会改变链的结果。

```js
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms))
async function preview() {
  console.log('开始')
  try {
    const [left, right] = await Promise.all([sleep(100).then(() => 2), sleep(200).then(() => 3)])
    return left + right
  } finally {
    console.log('结束')
  }
}
preview().then(console.log).catch(console.error)
console.log('页面继续响应')
```

1. `sleep(ms)` 返回稍后兑现的 Promise。`then(() => 2)` 产生携带数字的新 Promise。
2. `async` 函数调用总返回 Promise。`await` 暂停当前异步函数，拒绝时会在此位置抛出。ES 模块也支持顶层 `await`。
3. 两次 `sleep` 在构建数组时就启动。`Promise.all(iterable)` 按输入顺序返回值，一项拒绝即可让组合 Promise 拒绝，其余任务仍可能继续。
4. 输出顺序为「开始」「页面继续响应」「结束」「5」。Promise 回调走微任务，定时器回调走后续任务。长同步计算依然会阻塞界面。

独立任务可以并行。有前后依赖时逐项 `await`。`allSettled` 等全体结束并返回 `{status, value/reason}`，`race` 采用最先 settled 的结果，`any` 采用最先 fulfilled 的结果，全部失败时拒绝 `AggregateError`。超时用 `AbortSignal` 或适当客户端功能，`race` 单独使用不会取消底层请求。`forEach(async …)` 不等待各项，顺序用 `for…of`，并行用 `map` 再 `all`，批量任务考虑并发上限。

`try` 中的 `return await response.json()` 会在解析失败时进入当前 `catch`。`return response.json()` 直接返回 Promise，后续拒绝沿调用链传播。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `async function` 与 `await expression` | async 函数接收普通函数参数，await 等待其右侧的值或 Promise。 | 调用 async 函数立即得到 Promise，return 兑现结果，抛错或 await 到拒绝时拒绝。 | 前后请求有依赖时按序 await，彼此独立时先启动再批量等待。 |


## 原生 API 与请求库

XHR 适合了解浏览器请求事件；Fetch 原生返回 `Response`，需显式检查 `ok` 并读取响应体；Axios 默认按 `validateStatus` 判断状态，并返回包含 `data`、`status` 和 `headers` 的对象。

API 层固定参数与返回契约，UI 层分别处理加载、空数据、失败和成功，避免把网络失败显示成空列表。


`validateStatus(status)` 返回布尔值，决定某个 HTTP 状态是进入 Axios 的成功还是失败分支。它不校验响应体中的业务状态。

## 浏览器请求客户端

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 请求方式选择 | 浏览器 Ajax 局部更新 | Fetch 返回 Response，XMLHttpRequest 通过事件通知，Axios 返回含 data、status 与 headers 的 Promise 结果。 | 页面需要局部刷新时发请求，再将解析后的数据更新到视图。请求完成与业务成功需要分别判断。 |

### XMLHttpRequest 全流程

XHR 是浏览器原生请求对象，旧项目和上传进度常见。状态 `readyState` 依次是 0 UNSENT、1 OPENED、2 HEADERS_RECEIVED、3 LOADING、4 DONE。`readystatechange` 可能运行多次。`load` 代表传输完成，404 也会触发，所以读 `status`。无 HTTP 响应时常见 `status === 0`，另看 `error`、`timeout`、`abort`。

```js
function xhrJson(url, { method = 'GET', data, timeout = 4000 } = {}) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest()
    xhr.open(method, url, true)
    xhr.timeout = timeout
    xhr.onload = () => {
      if (xhr.status < 200 || xhr.status >= 300) return reject(new Error(`HTTP ${xhr.status}`))
      try { resolve(xhr.status === 204 ? null : JSON.parse(xhr.responseText)) }
      catch (error) { reject(error) }
    }
    xhr.onerror = () => reject(new Error('连接失败'))
    xhr.ontimeout = () => reject(new Error('请求超时'))
    xhr.onabort = () => reject(new DOMException('请求取消', 'AbortError'))
    if (data !== undefined) xhr.setRequestHeader('Content-Type', 'application/json')
    xhr.send(data === undefined ? null : JSON.stringify(data))
  })
}
```

1. `new XMLHttpRequest()` 得到可配置对象。`open(method, url, async = true, user?, password?)` 准备请求，返回 `undefined`。`timeout` 单位毫秒，0 表示不设超时。
2. `onload` 查看 HTTP 状态。默认文本模式可读 `responseText`，改用 `responseType = 'json'` 后读 `response`。无正文或解析失败的行为要按接口约定识别。
3. `setRequestHeader(name, value)` 要在 `open` 后、`send` 前调用。`send(body?)` 返回 `undefined`。GET/HEAD 不用正文，给 URL 加查询参数。
4. `abort()` 可取消请求。`xhr.upload.addEventListener('progress', e => …)` 用 `lengthComputable` 判断能否计算 `loaded / total`。上传事件在跨域时可能导致预检。

使用 `readystatechange` 时先判断 `xhr.readyState === XMLHttpRequest.DONE`，再处理 HTTP 状态。也可分别使用 `load`、`error`、`timeout`、`abort` 处理传输完成、网络错误、超时和取消。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `open(method, url, async?)`、`send(body?)` | method 为 HTTP 方法，url 为地址，第三个参数默认 true。GET 一般省略 body。 | open 和 send 不直接返回正文，结果通过 `load`、`error`、`timeout`、`abort` 等事件报告。 | load 也可能收到 4xx。先看 status，再读 response 或 responseText。请求头应在 open 后、send 前设置。 |

### Fetch、响应体、取消与文件

`fetch(input, init?)` 接 URL、`URL` 或 `Request`，返回 `Promise<Response>`。收到响应头后可以得到 `Response`。400/500 通常也会兑现，检查 `response.ok`（200–299）或 `response.status`。网络错误、浏览器阻止跨域或取消等情况会拒绝。响应体通常只能消费一次，`json()`、`text()`、`blob()`、`arrayBuffer()` 都返回 Promise。确实需要两路消费时，在读取前 `clone()`，并评估资源开销。

```js
async function getEmployees(name, signal) {
  const params = new URLSearchParams({ name: name.trim(), gender: '', job: '' })
  const response = await fetch(`/api/emps?${params}`, { signal })
  if (!response.ok) throw new Error(`HTTP ${response.status}`)
  if (response.status === 204) return []
  const payload = await response.json()
  if (payload.code !== 1 || !Array.isArray(payload.data.rows)) throw new Error('接口结果无效')
  return payload.data.rows
}
const controller = new AbortController()
getEmployees('林 & 周', controller.signal).then(console.log).catch(console.error)
// 点击取消时调用 controller.abort()
```

1. `URLSearchParams` 编码空格、`&` 等字符。生命周期由调用方控制，`signal` 传给 Fetch。一个被取消的 controller 不应复用。
2. `init` 可有 `method`、`headers`、`body`、`signal`、`credentials`、`cache` 等。默认方法 GET。POST JSON 用 `headers: {'Content-Type':'application/json'}` 和 `body: JSON.stringify(data)`。
3. `getEmployees` 返回员工数组。HTTP 状态、业务码、数据结构分别检查，认证请求头可在公共客户端统一写入。
4. 文件上传给 `FormData` 调 `append('file', file)`，直接作为 `body`，边界由浏览器生成。下载从 `blob()` 建 `URL.createObjectURL(blob)`，保存后清理 `URL.revokeObjectURL(url)`。

可用 `AbortSignal.timeout(ms)` 或自行设置计时器调用 `abort()` 并用 `finally` 清理计时器；开始新搜索时取消旧搜索，另外用请求序号确保过期结果不写回界面。更新请求取消后服务端可能已经执行，应刷新确认结果。

Fetch 处理 404 时先检查 `response.ok` 并记录 HTTP 状态。直接解析 404 正文可能只得到 HTML 的 JSON 解析异常，掩盖原来的 HTTP 错误。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `fetch(input, options?)` | `input` 是 URL 或 Request。常用 options 有 method、headers、body、signal。 | 返回 Promise<Response>。`response.json()` 另返回正文解析的 Promise。 | 先判断 `response.ok` 和状态，再选择读取正文的方式。响应体通常只能读一次。 |

### Axios 的配置、别名与响应结构

普通网页可用经典脚本加载 Axios 浏览器分发文件并通过 `axios` 全局变量调用。工程中安装后写 `import axios from 'axios'`。调用 `axios(config)` 或 `axios(url, config?)` 返回 Promise。`axios.get(url, config?)` 和 `axios.delete(url, config?)` 第二个参数是配置，`axios.post(url, data?, config?)`、`put`、`patch` 的第二个参数是请求体。默认接受 2xx，其余状态拒绝，可由 `validateStatus(status)` 改写。

```js
const result = await axios({ method: 'get', url: '/api/emps', params: { name: '林&周', page: 1 } })
console.log(result.status, result.data.code, result.data.data.rows)

await axios.post('/api/emps', { name: '周宁', gender: 2, job: 2 })
await axios.post('/training/update', new URLSearchParams({ id: '1' }))
```

1. `params` 放 URL 查询，`data` 放请求体，`headers` 放请求头。`baseURL` 可统一前缀，`timeout` 毫秒，`signal` 可取消，`responseType` 可切换 `blob`、`text` 等。
2. 响应对象通常含 `data`、`status`、`statusText`、`headers`、`config`、`request`，`result.data` 是响应正文。`result.data.data` 是某些接口为业务数据定义的第二层字段。
3. `axios.post(url, object)` 默认通常发送 JSON。传 `URLSearchParams` 可发送表单编码，接口需接受 `application/x-www-form-urlencoded`。也可按接口约定传已编码的字符串 `id=1`。

员工接口 `GET https://mock.apifox.cn/m1/3083103-0-default/emps/list` 用于查询，`POST https://mock.apifox.cn/m1/3083103-0-default/emps/update` 接收更新请求。`GET https://web-server.itheima.net/emps/list` 可传 `name`、`gender`、`job`。职位编号 1–5 对应班主任、讲师、学工主管、教研主管、咨询师。

```js
// 发送 form 风格的 POST，再用 then/catch 观察返回。
axios({
  url: 'https://mock.apifox.cn/m1/3083103-0-default/emps/update',
  method: 'POST',
  data: 'id=1'
}).then(result => console.log(result.data)).catch(err => console.log(err))
```

`axios.delete('/api/emps/1', { params: { dryRun: true } })` 将 `dryRun=true` 加入 URL。预演删除是否有效由该接口定义。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| Axios 响应与错误分支 | 成功对象含 data、status、headers 与 config。错误对象可能含 response 或 request。 | 默认非 2xx 进入 Axios 拒绝分支，可用 `validateStatus(status)` 改变。 | response 表示收到 HTTP 响应，request 可能表示未得到响应。业务失败仍需从正文判断。 |

## 接口封装与项目

### 同源策略、CORS、代理与凭据

同源要求协议、主机、端口完全一致。`localhost:5173` 与 `localhost:8787` 跨源，`localhost` 与 `127.0.0.1` 也是不同主机。CORS 由服务端响应头声明允许哪些网页来源读取响应。常见 GET 和符合要求的头/表单媒体类型可能只发送主请求，`Authorization`、`application/json`、多数 PUT/PATCH/DELETE 会触发 `OPTIONS` 预检。

```http
OPTIONS /api/emps HTTP/1.1
Origin: http://localhost:5173
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization,content-type
```

允许时服务端给 `Access-Control-Allow-Origin: http://localhost:5173`，并声明允许的方法和头。真实响应也要带允许来源的头。凭据请求需明确允许来源及 `Access-Control-Allow-Credentials: true`，响应因来源不同而变化时加 `Vary: Origin`。跨源读取自定义响应头还需 `Access-Control-Expose-Headers`。`credentials: 'include'` 或 Axios `withCredentials: true` 是客户端尝试带浏览器凭据，Cookie 仍受 `SameSite`、`Secure` 和浏览器限制；手动 Bearer 头依旧要允许该请求头。

开发时可请求 `/api`，让 Vite `server.proxy` 或 Vue CLI `devServer.proxy` 转发到后端。部署时由反向代理或后端处理同一路径。`mode: 'no-cors'` 可得到不可读的 opaque 响应，不能用来读取 JSON。CORS 约束浏览器脚本读响应，后端仍要逐个接口检查身份和权限。遇到跨域错误先检查 Origin、OPTIONS、主请求、凭据和服务端日志。命令行能访问只表明服务端可达。

`Access-Control-Allow-Origin: http://localhost:5173` 只允许该来源。页面地址为 `http://127.0.0.1:5173` 时，需要后端允许对应来源、统一主机名，或通过开发代理使用同源地址。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 同源与跨域请求 | 协议、主机、端口共同决定源。服务端在响应头声明允许的源、请求头和凭据策略。 | 浏览器按策略允许读取响应，必要时先发 OPTIONS 预检。 | 携带凭据时不能用通配符源。开发代理把浏览器请求转发给后端，生产环境需对应部署。 |

### 错误分层、接口封装与重试

工程中让页面调用 `listEmployees(filters, signal)`，接口函数负责路径和请求格式，`http` 模块负责基础地址、超时、凭据和异常归一化。页面管理加载、错误、空结果、成功和取消状态。错误日志保留失败阶段、方法、路由、状态和请求 ID，避免记录密码与 Token。

```js
const http = axios.create({ baseURL: '/api', timeout: 5000 })
const interceptorId = http.interceptors.request.use(config => {
  const token = getToken()
  if (token) config.headers.set('Authorization', `Bearer ${token}`)
  return config
})
http.interceptors.response.use(response => response, error => {
  if (error.response?.status === 401) clearSession()
  return Promise.reject(error)
})
async function listEmployees(filters, signal) {
  const { data: envelope } = await http.get('/emps', { params: filters, signal })
  if (envelope.code !== 1) throw new Error(envelope.msg || '业务失败')
  return envelope.data
}
// 测试或销毁临时客户端时 http.interceptors.request.eject(interceptorId)
```

1. `axios.create(config?)` 返回独立实例，避免多服务共享认证头。示例依赖调用方提供 `getToken` 和 `clearSession`。
2. `interceptors.*.use(onFulfilled, onRejected?)` 返回拦截器 ID。请求拦截器返回 config，响应拦截器统一返回响应或明确约定改为正文。`eject(id)` 移除注册项。
3. `axios.isAxiosError(error)` 区分 Axios 错误。`error.response` 表示存在响应，`error.request` 表示已尝试请求但未得到可用响应，其他可能是配置错误。`ERR_CANCELED` 和超时应走不同 UI。`axios.isCancel(error)` 可帮助识别取消。
4. `listEmployees` 只返回业务数据，统一在边界判断 `code`，调用方无需再读两层 `.data`。前端拦截器不会赋予权限。

401 清理会话或尝试刷新一次。多个并发 401 可共用一个刷新 Promise，刷新接口用单独客户端或跳过处理标记，原请求最多重新发送一次。403 通常保留登录并提示无权。网络瞬断、429、部分 5xx 可对适合重试的请求指数退避加随机抖动，限制次数并尊重取消。提交按钮禁用能改善体验，订单等写接口的防重复应由服务端幂等键支持。

拒绝拦截器只执行 `console.error(error)` 后会正常返回 `undefined`，下游进入兑现分支。用 `throw error` 或 `return Promise.reject(error)` 保持拒绝状态。

### Token、登录状态与调试

客户端提交凭据，服务端验证后可以返回 Bearer access token，也可以设置会话 Cookie。请求时浏览器或客户端按约定带凭据，服务端校验有效期和权限。JWT 的声明可供客户端展示，签名、过期、签发者、受众与权限由后端验证。客户端路由守卫控制导航。`sessionStorage` 或 `localStorage` 可被同源 JavaScript 读取。Cookie 会话要结合 `HttpOnly`、`Secure`、合适的 `SameSite` 和 CSRF 防护。凭据走 HTTPS，服务端密钥保存在服务端。

1. Console 检查脚本错误和 CORS 报错。
2. 在 Network 确认是否有请求、是否看到预检、方法及地址是否正确。
3. 看请求头、查询和正文类型。输入 `林 & 周` 验证编码，检查密码与 Token 是否出现在 URL。
4. 看 HTTP 状态和响应体，留意返回 HTML 的 SPA 错误页和服务端业务码。
5. 使用节流检查 loading，模拟空列表、取消、超时、后端断开和登录过期。写入失败后不要先从当前表格删除。

401 通常表示缺少有效凭据，需要重新认证或刷新令牌。403 通常表示当前身份无权执行操作，可保留会话并显示权限不足。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 认证与登录状态 | 请求头字段和令牌格式以服务端契约为准。令牌来自登录响应或会话初始化。 | 401 通常表示需要认证，403 表示服务器拒绝执行。 | 前端路由防护用于界面体验，真正的资源鉴权在服务器。日志应避免输出令牌。 |

### 员工接口工作台

`projects/ajax-lab` 使用原生 JavaScript，XHR、Fetch、Axios 共用一套员工接口。功能包括登录、查询、分页、新增、编辑、删除和取消请求。`projects/mock-server.mjs` 提供本地 API，重启后恢复初始数据。入口为 `http://127.0.0.1:8787/ajax/`。

```powershell
cd projects
node mock-server.mjs
```

| 方法与路径 | 入参 | 成功数据 |
| --- | --- | --- |
| POST `/api/login` | JSON `username`、`password` | `token`、`role` |
| GET `/api/emps` | 查询 `name`、`gender`、`job`、`page`、`size` | `rows`、`total` |
| POST `/api/emps` | JSON `name`、`gender`、`job` | 新员工 |
| PATCH `/api/emps/:id` | 编辑后的三个字段 | 更新后的员工 |
| DELETE `/api/emps/:id` | 路径中的 `id` | `null` |
| GET `/api/scenario` | 查询 `kind`、`ms` | HTTP 失败、业务失败或延迟响应 |

`request()` 统一处理凭据、HTTP 状态和业务码，`load()` 管理当前请求与列表状态。Node 服务校验 Bearer 凭据，按条件筛选并计算 `total`，再返回当前页。成功正文统一为 `{ code: 1, msg, data }`。

`admin / demo123` 可读写，`reader / demo123` 只读。reader 写入时服务端返回 403。取消当前请求后保留上次成功的数据，后返回的过期请求不能覆盖最新结果。

## JavaScript 与 DOM

### JavaScript 与 JSON

HTML 定义页面结构，CSS 控制样式，JavaScript 提供行为。ECMAScript 规定语言语法，`window`、`location`、`navigator` 等是浏览器接口，`document` 提供 DOM。JavaScript 和 Java 是两门语言。普通 `<script>` 可内联或通过 `src` 引入，位于 `body` 底部时前面的元素已经被解析。外部经典脚本加 `defer` 后会在 HTML 解析完后按顺序执行。`type="module"` 支持 `import` 和 `export`，默认延后执行，浏览器模块通常通过 HTTP 加载。

用 `const` 声明不会重绑的变量，用 `let` 声明需要重赋值的变量。`const` 对象的属性仍可修改。`var` 是旧的函数作用域声明，老代码中常见。标识符区分大小写，常见写法以字母、`_`、`$` 开头，后续可接数字，JavaScript 也允许 Unicode 标识符。关键字有专门用途。JavaScript 动态类型且有隐式类型转换。`alert` 会弹窗并阻塞当前脚本，`console.log` 写控制台，`document.write` 在页面加载后调用可能覆盖文档。代码可统一采用有分号或无分号风格，注意自动分号插入的边界。

原始类型有 `number`、`string`、`boolean`、`null`、`undefined`、`bigint`、`symbol`。`NaN` 属于 number，检查它用 `Number.isNaN`。`typeof null` 历史上为 `'object'`。数组是对象，用 `Array.isArray` 确认。空表单字符串 `''`、缺字段 `undefined`、明确空值 `null` 应依接口约定处理。用 `===` 避免无意的隐式转换。`if` 根据条件选分支，`for` 可按索引遍历，`for…of` 读出可迭代对象里的值。

```js
function add(a, b = 0) { return a + b }
const twice = function (n) { return n * 2 }
const formatName = name => `员工 ${name}`
const employee = { id: 1, name: '林岚', greet() { return formatName(this.name) } }
const json = JSON.stringify(employee)
const body = JSON.parse(json)
console.log(add(2), twice(3), employee.greet(), body.name)
```

1. `add` 为函数声明。调用参数缺失时通常为 `undefined`，`b = 0` 提供默认值，额外实参通常被忽略。
2. `twice` 把匿名函数赋给变量。`formatName` 是箭头函数，单表达式隐式返回，反引号和 `${}` 插入表达式结果。箭头函数捕获外层 `this`。
3. `employee` 是对象字面量。`employee.greet()` 让普通方法里的 `this` 指向 `employee`。
4. `JSON.stringify(value, replacer?, space?)` 生成 JSON 文本。对象中的函数和 `undefined` 属性会省略，环状对象和普通 `BigInt` 值会抛错。`JSON.parse(text, reviver?)` 解析，可返回数组、对象、字符串、数值、布尔或 `null`，无效文本抛 `SyntaxError`。

JSON 的属性名和字符串使用双引号，不能写注释、尾逗号或函数。`response.json()` 处理的是 HTTP 响应体流，`JSON.parse()` 处理已有字符串。解析后的结构仍需校验，例如 `Array.isArray(body.data)`。

```js
JSON.stringify({ a: undefined, b: null }) // '{"b":null}'
JSON.stringify([undefined, null])       // '[null,null]'
```

### DOM、事件与员工列表

DOM 将文档表示为树。`Document` 代表整个文档，元素、文本、注释可作为节点，元素还有属性。`document.querySelectorAll(selector)` 返回静态 `NodeList`，有 `length` 和索引，可用 `Array.from` 转为数组。`getElementById(id)` 按 ID 查找，`getElementsByTagName` 和 `getElementsByClassName` 通常返回实时集合。`document.createElement(tag)` 创建元素，`append`、`replaceChildren` 和 `remove` 更新页面。静态隔行色可用 `tbody tr:nth-child(odd)`，也可由 JS 根据索引设置。

```js
// 放在已包含 <tbody> 和 <form> 的页面底部。
const rows = document.querySelectorAll('tbody tr')
rows.forEach((row, index) => {
  const baseColor = index % 2 === 0 ? '#f2e2e2' : '#e6f7ff'
  row.style.backgroundColor = baseColor
  row.addEventListener('mouseenter', () => { row.style.backgroundColor = '#f2e2e2' })
  row.addEventListener('mouseleave', () => { row.style.backgroundColor = baseColor })
})
document.querySelector('form').addEventListener('submit', event => {
  event.preventDefault()
  console.log(Object.fromEntries(new FormData(event.currentTarget)))
})
```

1. `tbody tr` 匹配数据行。索引从 0 开始，`index % 2 === 0` 对应第 1、3、5 行。鼠标移出时恢复 `baseColor`，条纹保留。只做悬停高亮时，移出后也可统一恢复白色。
2. `mouseenter` 和 `mouseleave` 用来观察悬停，键盘可操作能力还要通过可聚焦控件保证。`click` 是点击，`keydown` / `keyup` 观察键盘，`focus` / `blur` 观察焦点，`input` 观察输入变化。
3. `submit` 绑定在 `form`。`event.preventDefault()` 取消默认页面提交。`event.target` 是原始触发目标，`event.currentTarget` 是正在处理监听器的元素。`FormData(form)` 读取有 `name` 的成功控件，复选多值用 `getAll`。
4. `onclick = fn` 槽位会被下一次赋值覆盖。`addEventListener` 可挂多个不同的函数，可配 `once`，手动移除时要保留原函数引用。`innerHTML` 会解释 HTML，插入接口数据用 `textContent`。

`utils.js` 通过 `export function printLog(message) { console.log(message) }` 导出日志函数，`eventDemo.js` 用 `import { printLog } from './utils.js'` 导入。HTML 入口是 `<script type="module" src="./js/eventDemo.js"></script>`。浏览器相对导入通常写完整扩展名。切换背景图的流程为点击按钮 → 读取主题编号 → 改写 `backgroundImage`。

```js
// 图片位于当前网页下的 img 目录，主题按钮调用 change(1) 到 change(6)。
function change(i) {
  document.body.style.backgroundImage = `url('img/bg${i}.jpg')`
}
```

## 完整运行示例

在空目录中保存两个文件，运行 `npm init -y`、`npm install axios@1`，最后运行 `node server.cjs`。浏览器打开 `http://127.0.0.1:3000`。

文件位置：

```text
server.cjs
index.html
```

### server.cjs

```javascript
const http = require('node:http')
const fs = require('node:fs')
const path = require('node:path')

const names = ['Ada', 'Linus']
http.createServer((req, res) => {
  const url = new URL(req.url, 'http://localhost')
  if (url.pathname === '/api/users') {
    const prefix = url.searchParams.get('prefix') ?? ''
    const users = names.filter(name => name.toLowerCase().startsWith(prefix.toLowerCase()))
    res.writeHead(200, { 'Content-Type': 'application/json; charset=utf-8' })
    res.end(JSON.stringify({ users }))
    return
  }
  const file = url.pathname === '/' ? 'index.html'
    : url.pathname === '/axios.js' ? 'node_modules/axios/dist/axios.min.js' : null
  if (!file) return res.writeHead(404).end('Not found')
  const mediaType = file.endsWith('.html') ? 'text/html; charset=utf-8' : 'text/javascript'
  res.writeHead(200, { 'Content-Type': mediaType })
  fs.createReadStream(path.join(__dirname, file)).pipe(res)
}).listen(3000, '127.0.0.1')
```

### index.html

```html
<!doctype html>
<html lang="zh-CN">
<meta charset="utf-8">
<title>请求练习</title>
<button id="load" type="button">查询</button>
<p id="result" aria-live="polite"></p>
<script src="/axios.js"></script>
<script>
  const result = document.querySelector('#result')
  document.querySelector('#load').addEventListener('click', async () => {
    try {
      const response = await axios.get('/api/users', { params: { prefix: 'A' } })
      result.textContent = response.data.users.join(', ')
    } catch (error) {
      result.textContent = '请求失败：' + error.message
    }
  })
</script>
</html>
```

`params` 来自页面传给 Axios 的配置对象，由 Axios 编入 URL。`response.data` 是 Axios 解析后的响应体，`users` 是服务器返回的 JSON 属性。页面和接口通过同一地址访问。

**运行结果**　点击查询，页面显示 `Ada`。Network 面板里的请求 URL 是 `/api/users?prefix=A`，响应 JSON 是 `{"users":["Ada"]}`。
