# Axios 原理封装与进阶请求控制

相应运行环境与入口见[浏览器请求与同源服务示例](ajax.md#完整运行示例)。

## XHR 与 Promise 的关系

浏览器原生 XMLHttpRequest 通过 open、send 与事件回调进行请求。Promise 可以把回调形式转换为统一的成功与失败处理。Axios 的实际实现远比下面的教学模拟复杂，还包含适配器、配置、拦截器等。


`open(method,url)` 初始化请求，`send(body)` 发出请求。`load` 代表收到完整响应，404 也可能触发；按 `status` 判断 HTTP 成功，并处理网络错误和超时。

```js
function getJSON(url) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest()
    xhr.open('GET', url)
    xhr.onload = () => {
      if (xhr.status < 200 || xhr.status >= 300) {
        reject(new Error(`HTTP ${xhr.status}`))
        return
      }
      try { resolve(JSON.parse(xhr.responseText)) }
      catch (error) { reject(error) }
    }
    xhr.onerror = () => reject(new Error('网络错误'))
    xhr.send()
  })
}
getJSON('/api/emps').then(console.log).catch(console.error)
```

`resolve` 和 `reject` 由 Promise 执行器自动获得。resolve 传入的正文是 then 的参数。XHR 的 send 返回 undefined，不能直接 await send 获得响应。

下游依赖上游结果时，从 then 回调返回值或返回 Promise。返回 Promise 时，后续回调等待其兑现或拒绝。包装 XHR 时以实际 HTTP 状态决定 resolve 或 reject，并处理网络错误、超时和取消。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `open(method, url, async?)`、`send(body?)` | method 为 HTTP 方法，url 为地址，第三个参数默认 true。GET 一般省略 body。 | open 和 send 不直接返回正文，结果通过 `load`、`error`、`timeout`、`abort` 等事件报告。 | load 也可能收到 4xx。先看 status，再读 response 或 responseText。请求头应在 open 后、send 前设置。 |

## myAxios 支持配置对象

仿照 Axios 接收 `config`，用 method 决定请求方法，用 params 构造查询字符串，用 data 构造 JSON 请求体。以下是课程简易封装的加强版，只支持普通 JSON 请求。

```js
function myAxios(config) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest()
    const url = new URL(config.url, location.href)
    if (config.params) {
      for (const [key, value] of new URLSearchParams(config.params)) {
        url.searchParams.append(key, value)
      }
    }
    xhr.open(config.method || 'GET', url.href)
    xhr.timeout = config.timeout || 0
    xhr.onload = () => {
      if (xhr.status < 200 || xhr.status >= 300) {
        reject(new Error(`HTTP ${xhr.status}: ${xhr.responseText}`))
        return
      }
      try { resolve(xhr.status === 204 ? null : JSON.parse(xhr.responseText)) }
      catch (error) { reject(error) }
    }
    xhr.onerror = () => reject(new Error('网络错误'))
    xhr.ontimeout = () => reject(new Error('请求超时'))
    xhr.onabort = () => reject(new Error('请求取消'))
    if (config.data !== undefined) {
      xhr.setRequestHeader('Content-Type', 'application/json')
      xhr.send(JSON.stringify(config.data))
    } else {
      xhr.send()
    }
  })
}
myAxios({ url: 'http://hmajax.itheima.net/api/city', params: { pname: '辽宁省' } })
  .then(body => console.log(body.list)).catch(console.error)
```

此函数直接 resolve 解析后的正文，真正的 Axios 默认返回包装后的响应对象。不可将 myAxios 当作生产环境完整替代品；它没有实现全部配置、上传类型、拦截器或完整响应结构。


## 取消和进度

`AbortController.signal` 传给 `config.signal`，`abort()` 触发取消。一次 controller 取消后应新建实例。前端可将主动取消与真实网络失败分别处理。

`onUploadProgress` 的 `total` 可能缺失；只有 `total > 0` 时才计算百分比。上传进度完成指传输完成，业务是否成功仍看服务端响应。


`new AbortController()` 生成 `signal`，发请求时传入 signal，取消时调用 `abort()`。同一个已取消的 signal 不能复用给下次请求。

## AbortController 取消请求（进阶补充）

Axios 支持 `signal`。`AbortController` 是浏览器自带对象，`abort()` 发出取消信号。已经取消的 controller 不再复用。取消前端等待不代表后端回滚。


GET／DELETE 的第二个实参是请求配置。查询字段写 `config.params`；只有接口要求 DELETE 请求体时才用 `config.data`。返回 Promise，兑现值通常是 AxiosResponse。

```js
const controller = new AbortController()
axios.get('/api/emps', { signal: controller.signal, timeout: 5000 })
  .then(result => console.log(result.data))
  .catch(error => {
    if (axios.isCancel(error)) console.log('主动取消')
    else console.error(error.message)
  })
// 用户点击取消时：controller.abort()
```

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `new AbortController()`、`abort(reason?)` | 构造器不需要参数。将 signal 传给请求，reason 可省略。 | 返回控制器实例，abort 触发 signal 取消。 | 一次取消后的 signal 不可重用。重试前判断幂等性，并排除主动取消。 |

## 防止旧请求覆盖新结果（进阶补充）

连续搜索时，新请求可能先返回。取消上一请求，同时使用递增序号判断响应是否属于最新一次请求。


`await` 暂停当前 async 函数的后续执行。上一步失败时会抛到相应的 `catch`；没有依赖关系的请求可以一起发出后再等待。

```js
let controller
let latest = 0
async function search(name) {
  controller?.abort()
  controller = new AbortController()
  const current = ++latest
  try {
    const response = await axios.get('/api/emps', {
      params: { name }, signal: controller.signal
    })
    if (current === latest) console.log(response.data)
  } catch (error) {
    if (current === latest && !axios.isCancel(error)) console.error(error.message)
  }
}
```

## 上传进度（进阶补充）

`onUploadProgress` 接收进度事件，实际触发频率和字段取决于运行环境。若无法确定总大小，不应直接计算百分比。


POST／PUT／PATCH 的第二个实参是 `data`，第三个是配置。根据接口契约选择完整替换或局部更新。成功时从响应对象的 `data` 读取接口正文。

```js
async function upload(file) {
  const fd = new FormData()
  fd.append('file', file)
  return axios.post('/api/upload', fd, {
    onUploadProgress: event => {
      if (event.total > 0) console.log(Math.round(event.loaded / event.total * 100) + '%')
    }
  })
}
```

上传传输完成不一定表示服务器业务处理完成，还应等待最终响应。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `onUploadProgress(event)` | 由 Axios 传入进度事件，loaded 表示已上传字节，total 可能无法取得。 | 回调更新界面，不决定上传是否成功。 | 仅有正数 total 时计算百分比。仍需处理最终 HTTP 和业务结果。 |

## Network 调试与故障定位

在开发者工具 Network 查看 URL、Method、Status、Headers、Payload、Response 和 Timing。先定位地址与参数，再判断 HTTP 状态、业务码和响应结构。以下片段适用于浏览器控制台（需已引入 Axios）。

```js
axios.get('/api/emps', { params: { name: '林 & 周' }, timeout: 5000 })
  .then(response => console.log(response.status, response.data))
  .catch(error => console.log(error.code, error.response?.status, error.message))
```

| 现象 | 优先检查 |
|---|---|
| 没有请求 | 脚本报错、事件未绑定、Axios 未引入 |
| 404 | baseURL、路径、端口、代理 |
| 400/422 | 参数名、参数类型、正文格式 |
| 401/403 | 凭据、权限、过期 |
| CORS | Origin、OPTIONS、服务端响应头 |
| 200 但页面无数据 | 业务码、data 层级、渲染逻辑 |
| 重复数据 | 重复提交、重复监听、后端幂等设计 |

Network 的 Headers 区域提供方法、地址、状态和头部，Payload 显示查询串和请求体，Response 显示正文，Timing 用于区分排队、连接与响应等待。需要观察跳转之前的请求时保留日志。

## 请求重试原则（进阶补充）

仅对适合重试的请求处理暂时性故障，限制重试次数。GET 一般可以有限重试；POST 新增等操作可能重复执行，不能无条件重试。以下为仅重试一次的 GET 示例，不处理 429 Retry-After 等复杂情况。

```js
async function getWithRetry(url) {
  try { return await axios.get(url, { timeout: 5000 }) }
  catch (error) {
    const status = error.response?.status
    if (!axios.isAxiosError(error) || axios.isCancel(error) || ![502, 503, 504].includes(status)) throw error
    await new Promise(resolve => setTimeout(resolve, 1000))
    return axios.get(url, { timeout: 5000 })
  }
}
```

生产项目还需根据 Retry-After、请求取消、幂等键和接口规则决定重试。重试不应记录密码、Token 等敏感信息。

重试前判断请求是否可以重复执行、失败原因能否通过重试恢复，并限定次数与间隔。读取类请求可在暂时网络错误后尝试，写入类操作需要依赖服务端幂等约定，避免产生两次提交。
