# Axios 基础与请求方式

相应运行环境与入口见[浏览器请求与同源服务示例](ajax.md#完整运行示例)。

## Axios 概念

Axios 是基于 Promise 的第三方 HTTP 请求库，用于向服务器发送请求、获取响应。浏览器中的 Ajax 是异步交互方式，Axios 是实现这种方式的工具之一。Axios 还可在 Node.js 中使用。它不是 JavaScript 自带函数，也不是后端框架。

```js
axios({ url: '/api/emps', method: 'GET' })
  .then(response => console.log(response.data))
  .catch(error => console.error(error.message))
```

执行过程：调用 axios → 发起 HTTP 请求 → 立即得到 Promise → 服务端处理 → Axios 接收响应 → 执行成功或失败回调。后续相对地址示例均假设已引入 Axios，且接口服务与同源代理已配置。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 请求方式选择 | 浏览器 Ajax 局部更新 | Fetch 返回 Response，XMLHttpRequest 通过事件通知，Axios 返回含 data、status 与 headers 的 Promise 结果。 | 页面需要局部刷新时发请求，再将解析后的数据更新到视图。请求完成与业务成功需要分别判断。 |

## 引入 Axios

普通 HTML 可以使用本地脚本（需提前下载 Axios 浏览器分发文件），也可以使用 CDN。先加载库，再调用 axios。


GET／DELETE 的第二个实参是请求配置。查询字段写 `config.params`；只有接口要求 DELETE 请求体时才用 `config.data`。返回 Promise，兑现值通常是 AxiosResponse。

```html
<button id="btnGet" type="button">查询员工</button>
<script src="js/axios.js"></script>
<script>
  document.querySelector('#btnGet').addEventListener('click', () => {
    axios({
      url: 'https://mock.apifox.cn/m1/3083103-0-default/emps/list',
      method: 'GET'
    }).then(result => console.log(result.data))
      .catch(err => console.log(err.message))
  })
</script>
```

CDN 方式：`<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>`。工程项目更常见 npm 安装，之后由打包工具处理模块导入。

```bash
npm install axios
```

```js
import axios from 'axios'
axios.get('/api/emps').then(result => console.log(result.data))
```


## 方法参数与语义

`get(url, config)`、`delete(url, config)` 接收配置；`post(url, data, config)`、`put`、`patch` 将 `data` 放在第二个参数。若服务端明确需要 DELETE 请求体，用 `config.data`。

GET 一般用于读取，PUT 一般表示完整替换，PATCH 表示局部更新。可否重试还取决于接口是否幂等和其实际定义。

| API 或命令 | 返回或状态 | 用途 |
| --- | --- | --- |
| `get(url, config)` | `Promise<AxiosResponse>` | 查询资源，查询参数在 `config.params` |
| `post(url, data, config)` | `Promise<AxiosResponse>` | 发送请求体 |
| `put(url, data, config)` | `Promise<AxiosResponse>` | 通常用于完整更新 |
| `patch(url, data, config)` | `Promise<AxiosResponse>` | 通常用于部分更新 |
| `delete(url, config)` | `Promise<AxiosResponse>` | 删除资源，按接口契约设置必要参数 |

`axios.get(url, config?)` 和 `axios.delete(url, config?)` 的第二个参数是配置。`axios.post(url, data?, config?)`、put、patch 的第二个参数是请求体，第三个是配置。查询字段统一放 params。在删除接口需要请求体时，通过 `config.data` 传递。

## axios(config) 基本语法

`axios(config)` 接收配置对象并返回 Promise。`url` 是接口地址，`method` 是请求方法（默认 GET）。`config` 不是固定变量名，而是传给 Axios 的对象。


`then` 返回新的 Promise。回调返回普通值时传给下一步，返回 Promise 时等待它，抛出异常时进入拒绝分支。

```js
axios({
  url: 'http://hmajax.itheima.net/api/province',
  method: 'GET'
}).then(result => {
  console.log(result.data.list)
})
```

省份案例使用响应正文中的 `list` 字段。接口自身定义字段名，不能假设所有接口都有 list。HTTP 教学地址在 HTTPS 页面中可能被浏览器阻止。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `axios(config)` | `url` 是接口地址，`method` 可省略并默认 GET。`baseURL` 用于前缀，`timeout` 用毫秒。 | 返回 Promise，成功时兑现 AxiosResponse。 | 相对 URL 默认拼接 baseURL，`params` 与 `data` 分别用于查询串和请求体。 |

## GET 查询资源

`axios.get(url, config?)`：第二个参数是请求配置，不是请求体。`params` 表示 URL 查询参数。

```js
axios.get('http://hmajax.itheima.net/api/city', {
  params: { pname: '辽宁省' }
}).then(result => console.log(result.data.list))
```

等价于 `axios({url: ..., method: 'GET', params: {...}})`。GET 通常用于查询，不通过正文传参。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `axios.get(url, config?)` | `url` 是资源地址，第二个参数是配置，查询字段放 `config.params`。 | 返回 Promise，业务数据通常在结果的 `data` 上。 | GET 用于查询，地址栏、Network 面板和缓存都按完整 URL 区分请求。 |

## POST 提交数据

`axios.post(url, data?, config?)`：第二个参数是请求体，第三个参数是配置。普通对象一般会自动转为 JSON。


POST／PUT／PATCH 的第二个实参是 `data`，第三个是配置。根据接口契约选择完整替换或局部更新。成功时从响应对象的 `data` 读取接口正文。

```js
axios.post('/api/emps', {
  name: '张三', gender: 1, job: 2
}, {
  headers: { 'Content-Type': 'application/json' }
}).then(result => console.log(result.data))
```

课程更新员工接口使用表单风格的数据：

```js
axios.post('https://mock.apifox.cn/m1/3083103-0-default/emps/update',
  'id=1', {
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
  }
).then(result => console.log(result.data))
```

JSON、表单编码等具体格式必须和接口约定一致。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `axios.post(url, data?, config?)` | `data` 是待提交的数据，`config` 可设头部、超时和认证。 | 返回 Promise，成功体与 HTTP 状态分别在 `data`、`status`。 | 后端字段与编码必须符合接口契约，重复提交是否安全由服务端幂等规则决定。 |

## PUT 与 PATCH 修改资源

PUT 通常用于完整替换；PATCH 通常用于部分修改。实际接口可能有不同约定，两者第二个参数都是请求体。

```js
// 完整修改（示例接口）
axios.put('/api/emps/1', { name: '李四', gender: 1, job: 3 })
  .then(result => console.log(result.data))
// 部分修改（示例接口）
axios.patch('/api/emps/1', { name: '王五' })
  .then(result => console.log(result.data))
```

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `axios.put(url, data?, config?)` / `axios.patch(url, data?, config?)` | `url` 指向具体资源，`data` 由待修改的表单或字段构成。 | 兑现时返回 HTTP 响应对象。 | PUT 通常替换资源表示，PATCH 通常更新部分字段，提交字段按后端约定。 |

## DELETE 删除资源

`axios.delete(url, config?)` 的第二个参数是配置。资源 ID 常放在路径中；如果接口明确要求正文，可用 `config.data`。

```js
axios.delete('/api/emps/1').then(result => console.log(result.status))
```

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `axios.delete(url, config?)` | 经常把要删除的 ID 放入路径。若接口要求正文，把正文放进 `config.data`。 | 返回 Promise。HTTP 204 通常没有正文。 | 响应确认后再更新本地列表。delete 的第二个参数是配置对象。 |

## 请求别名总结

| 方法 | 语法 | 参数位置 |
|---|---|---|
| GET | `axios.get(url, config?)` | 配置在第二位 |
| POST | `axios.post(url, data?, config?)` | 正文第二位、配置第三位 |
| PUT | `axios.put(url, data?, config?)` | 同 POST |
| PATCH | `axios.patch(url, data?, config?)` | 同 POST |
| DELETE | `axios.delete(url, config?)` | 配置在第二位 |
| HEAD | `axios.head(url, config?)` | 配置在第二位 |
| OPTIONS | `axios.options(url, config?)` | 配置在第二位 |

```js
axios.get('/api/emps', { params: { name: '林' } })
axios.post('/api/emps', { name: '林' }, { timeout: 5000 })
```

最重要的是区分配置对象和数据对象，避免把 GET 的 params 或 POST 的 data 放错位置。
