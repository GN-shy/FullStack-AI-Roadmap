# Axios 基础与请求方式

相应运行环境与入口见[浏览器请求与同源服务示例](ajax.md#完整运行示例)。

## Axios 概念

Axios 是基于 Promise 的第三方 HTTP 请求库，用于向服务器发送请求、获取响应。浏览器中的 Ajax 是异步交互方式，Axios 是实现这种方式的工具之一。Axios 还可在 Node.js 中使用。它不是 JavaScript 自带函数，也不是后端框架。

成功后从 `response.data` 读取接口正文，HTTP 状态码在 `response.status` 中。

```js
axios({ url: '/api/emps', method: 'GET' })
  .then(response => console.log(response.data))
  .catch(error => console.error(error.message))
```

执行过程：调用 axios → 发起 HTTP 请求 → 立即得到 Promise → 服务端处理 → Axios 接收响应 → 执行成功或失败回调。后续相对地址示例均假设已引入 Axios，且接口服务与同源代理已配置。


## 引入 Axios

普通 HTML 可以使用本地脚本（需提前下载 Axios 浏览器分发文件），也可以使用 CDN。先加载库，再调用 axios。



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


## axios(config) 基本语法

`axios(config)` 接收配置对象并返回 Promise。`url` 是接口地址，`method` 是请求方法（默认 GET）。`config` 不是固定变量名，而是传给 Axios 的对象。



`params` 写入查询串，`data` 用作请求体。相对地址可用 `baseURL` 补齐，`timeout` 以毫秒计。

例如 `axios({ url: "/api/emps", method: "GET" })`。圆括号里传了一个实参，花括号把 `url` 和 `method` 合成同一个配置对象。每项中冒号左边是配置名，右边是值。

```js
axios({
  url: 'http://hmajax.itheima.net/api/province',
  method: 'GET'
}).then(result => {
  console.log(result.data.list)
})
```

省份案例使用响应正文中的 `list` 字段。接口自身定义字段名，不能假设所有接口都有 list。HTTP 教学地址在 HTTPS 页面中可能被浏览器阻止。


## GET 查询资源

`axios.get(url, config?)` 用于查询资源。查询字段放在第二个参数的 `params` 中，请求成功后从 `response.data` 读正文。


```js
axios.get('http://hmajax.itheima.net/api/city', {
  params: { pname: '辽宁省' }
}).then(result => console.log(result.data.list))
```

等价于 `axios({url: ..., method: 'GET', params: {...}})`。GET 通常用于查询，不通过正文传参。


## POST 提交数据

`axios.post(url, data?, config?)` 的第二个参数是请求体，第三个是请求配置。Axios 通常把普通对象编码成 JSON，表单接口则按约定使用对应的编码。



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



## PUT 与 PATCH 修改资源

`axios.put(url, data?, config?)` 通常用于完整替换，`axios.patch(url, data?, config?)` 通常用于部分修改。`url` 指向要改的资源，`data` 提供要提交的字段。


```js
// 完整修改（示例接口）
axios.put('/api/emps/1', { name: '李四', gender: 1, job: 3 })
  .then(result => console.log(result.data))
// 部分修改（示例接口）
axios.patch('/api/emps/1', { name: '王五' })
  .then(result => console.log(result.data))
```


## DELETE 删除资源

`axios.delete(url, config?)` 的第二个参数是配置。资源 ID 常放在路径中；如果接口明确要求正文，可用 `config.data`。

成功返回 204 时可以直接处理删除结果，正文通常为空。

```js
axios.delete('/api/emps/1').then(result => console.log(result.status))
```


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
