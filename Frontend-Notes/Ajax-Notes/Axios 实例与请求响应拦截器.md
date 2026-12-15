# Axios 实例与请求响应拦截器

相应运行环境与入口见[浏览器请求与同源服务示例](ajax.md#完整运行示例)。

## 公共配置 defaults

一个项目往往有多个接口，共用服务器地址、超时及认证配置。`axios.defaults` 修改默认配置，后续全局 axios 请求使用这些默认值。黑马头条项目统一使用 baseURL。


GET／DELETE 的第二个实参是请求配置。查询字段写 `config.params`；只有接口要求 DELETE 请求体时才用 `config.data`。返回 Promise，兑现值通常是 AxiosResponse。

```js
import axios from 'axios'
axios.defaults.baseURL = 'http://geek.itheima.net'
axios.defaults.timeout = 5000
axios.get('/v1_0/user/profile').then(result => console.log(result.data))
```

请求默认配置可被单次请求覆盖。全局修改可能影响其他模块，不同服务宜使用独立实例。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `axios.create(config?)` | 传入实例级 baseURL、timeout、headers 等默认配置。 | 返回可重复调用的独立实例。 | 多个服务可用不同实例隔离配置。每次请求可按 Axios 合并规则覆盖实例默认值。 |
| `axios(config)` | `url` 是接口地址，`method` 可省略并默认 GET。`baseURL` 用于前缀，`timeout` 用毫秒。 | 返回 Promise，成功时兑现 AxiosResponse。 | 相对 URL 默认拼接 baseURL，`params` 与 `data` 分别用于查询串和请求体。 |

## axios.create() 独立实例

`axios.create(config?)` 返回一个新的 Axios 实例。它同样具有 get、post 等请求方法及自己的拦截器。

```js
import axios from 'axios'
const http = axios.create({ baseURL: '/api', timeout: 5000 })
http.get('/emps').then(result => console.log(result.data))
```

请求目标为 `/api/emps`。不要又写 `/api/emps` 导致前缀重复。默认绝对 URL 可以覆盖 baseURL，因此带认证的实例仅应使用可信接口地址。



`axios.create(config)` 返回独立实例。`baseURL` 用于相对请求路径，`timeout` 以毫秒计；未被此实例发出的调用不会使用其配置或拦截器。

## 拦截器与返回契约

`axios.create(config)` 返回独立实例。`interceptors.request.use(onFulfilled, onRejected)` 返回拦截器 ID，`eject(id)` 可解除注册。请求拦截器必须返回配置，响应拦截器返回的值决定调用方收到什么。

错误分支返回 `Promise.reject(error)` 保持失败语义；若响应拦截器返回 `response.data`，调用方就不再读取一层 Axios `data`。

```javascript
// 依赖 axios；代码位于前端 ES 模块
import axios from 'axios'
const api = axios.create({ baseURL: '/api', timeout: 5000 })
const handlerId = api.interceptors.response.use(
  response => response.data,
  error => Promise.reject(error)
)
export function readUsers() {
  return api.get('/users')
}
export function removeResponseHandler() {
  api.interceptors.response.eject(handlerId)
}
```

调用 readUsers 获得接口响应体，而非完整 AxiosResponse。handlerId 由 use 返回，用于取消注册。

Axios 外层响应的 data 是响应正文。第二个 data 是部分接口定义的业务字段。请求层在拦截器中返回整个响应或正文中的一个固定层级，调用方根据这个约定读取数据。

## 请求拦截器

`instance.interceptors.request.use(onFulfilled, onRejected?)` 注册拦截器，请求真正发送前处理配置对象。典型用途是统一添加 Token、设置公共请求头。必须返回 config，使请求链继续。


请求拦截器接收即将发送的配置，添加请求头后要返回配置。拦截器注册时返回 ID，可以用 `eject(id)` 解绑。

```js
http.interceptors.request.use(config => {
  const token = localStorage.getItem('token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
}, error => Promise.reject(error))
```

`config` 是 Axios 传入的请求配置，不是 HTTP 响应。Bearer 与 Token 之间留一个空格。localStorage 只是课程演示的凭据保存方式，不能防止 XSS 读取 Token。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `instance.interceptors.request.use(onFulfilled, onRejected?)` | 成功回调接收配置，错误回调接收配置阶段异常。 | 注册时返回拦截器 ID，调用 Eject 可移除。 | 处理完请求头后返回 config 或兑现 config 的 Promise。 |

## 响应拦截器

`instance.interceptors.response.use(onFulfilled, onRejected?)` 注册响应拦截器。默认 HTTP 2xx 进入成功回调，其他状态或网络异常进入错误处理链。可统一提取正文或保持完整响应。


响应拦截器的返回值成为调用端拿到的值。返回 `response.data` 后调用端不再多取一次 `data`；错误分支需 `throw` 或 `Promise.reject` 才会保留失败状态。

```js
http.interceptors.response.use(response => {
  return response.data
}, error => {
  return Promise.reject(error)
})
```

配置前：`const response = await http.get('/emps')`，使用 `response.data` 读正文。
配置后：`const body = await http.get('/emps')`，body 已是正文。不能再无条件取一次 `.data`。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `instance.interceptors.response.use(onFulfilled, onRejected?)` / `eject(id)` | 成功回调接收响应，失败回调接收错误。`id` 来自 use。 | use 返回 ID，成功回调返回的值成为调用端的兑现值。 | 统一返回 response 或 response.data，调用端的类型要与契约一致。失败返回拒绝或抛错。 |

## 统一处理 401 与 403

401 通常需要重新认证；403 表示服务器拒绝当前请求。权限由服务端验证。以下是独立实例的通用示例，对应黑马头条项目的登录失效处理思想。

```js
http.interceptors.response.use(response => response.data, error => {
  const status = error.response?.status
  if (status === 401) {
    localStorage.removeItem('token')
    if (location.pathname !== '/login.html') location.href = '/login.html'
  }
  if (status === 403) console.error('没有操作权限')
  return Promise.reject(error)
})
```

以上与上一节响应拦截器是两种独立配置示例，不要重复注册两套提取正文的拦截器。登录接口本身的认证失败应按项目约定单独处理，防止重复跳转。黑马头条的登录页路径为 `../login/index.html`。

401 通常表示请求缺少有效身份，可按应用规则重新认证。403 表示服务端拒绝访问当前操作。拦截器提示之后应保留错误传播，避免调用方把失败当成正常结果。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 认证与登录状态 | 请求头字段和令牌格式以服务端契约为准。令牌来自登录响应或会话初始化。 | 401 通常表示需要认证，403 表示服务器拒绝执行。 | 前端路由防护用于界面体验，真正的资源鉴权在服务器。日志应避免输出令牌。 |

## 错误继续传播

拦截器错误回调若只打印错误并正常返回，会将 Promise 恢复为兑现状态。使用 throw 或 Promise.reject 保持拒绝，让页面捕获。

```js
const id = http.interceptors.response.use(response => response, error => {
  console.error(error.message)
  return Promise.reject(error)
})
```

`try` 内捕获同步抛错及其中 await 的拒绝。catch 中取得异常值，可按状态提示后重新抛出，让上游继续处理。finally 执行恢复按钮或结束加载的收尾操作，避免在其中返回值覆盖原结果。

## 移除拦截器（进阶补充）

`use()` 返回拦截器 ID；`eject(id)` 移除该注册项。避免在每次点击或组件重复挂载时注册相同拦截器。

```js
const interceptorId = http.interceptors.request.use(config => config)
http.interceptors.request.eject(interceptorId)
```

`interceptors.request.use(fn)` 或 response.use 返回拦截器 ID。用相同实例和同一类型的 `eject(id)` 移除。适合卸载组件绑定的拦截器，避免重复注册。

## 完整调用流程

页面调用接口函数 → 合并实例默认配置与单次配置 → 请求拦截器 → 发送 HTTP 请求 → 接收响应并转换 → 响应拦截器 → 页面 then/await 或 catch。以下使用一个全新的独立实例演示：


`then` 返回新的 Promise。回调返回普通值时传给下一步，返回 Promise 时等待它，抛出异常时进入拒绝分支。

```js
const client = axios.create({ baseURL: '/api', timeout: 5000 })
client.interceptors.request.use(config => {
  console.log(config.method, config.url)
  return config
})
client.interceptors.response.use(response => response.data,
  error => Promise.reject(error))
client.get('/emps').then(body => console.log(body)).catch(console.error)
```
