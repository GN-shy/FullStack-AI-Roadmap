# Vue 2

[文件结构、运行命令和结果](#完整运行示例)

## Vue 实例与模板

### Vue 2、版本与启动

Vue 根据状态渲染界面，通过组件拆分页面。Vue 2 已于 2023 年 12 月 31 日结束官方维护，最后一个官方版本为 2.7.16。常见搭配为 Vue Router 3、Vuex 3、Vue CLI/webpack 和 Element UI 2。Vue 2.7 支持部分组合式 API，旧项目常用 Options API。浏览器完整构建可以编译页面模板，工程可由构建工具预编译 `.vue` 模板并使用运行时构建。

```html
<!-- index.html，vue.js 为 Vue 2 的浏览器完整构建 -->
<div id="app"><button @click="increment">{{ count }}</button></div>
<script src="./vue.js"></script>
<script>
  const vm = new Vue({
    el: '#app',
    data: { count: 0 },
    methods: { increment() { this.count++ } }
  })
</script>
```

`new Vue(options)` 创建实例；`el` 可为 CSS 选择器或 DOM 元素，也可稍后用 `vm.$mount('#app')`，后者返回实例。根实例允许 `data` 对象，复用组件的 `data()` 返回每个实例独立的对象。`{{ count }}` 输出为文本。`@click` 是 `v-on:click` 的简写。`methods` 用普通方法拿到组件 `this`，箭头函数捕获外层 `this`。页面按钮初值是 0，点击一次后显示 1。

### 属性、事件、条件、循环与表单

| 写法 | 作用 | 行为 |
| --- | --- | --- |
| `{{ name }}` / `v-text` | 更新文本 | 数据按文本显示 |
| `v-html="content"` | 渲染 HTML | 只用可信且经过适当处理的内容 |
| `:src="person.image"` | 属性绑定 | 可绑定对象或数组形式的 class/style |
| `v-if` / `v-else-if` / `v-else` | 按分支创建、移除 | 分支元素连续；重建会重置局部状态 |
| `v-show="visible"` | 切换 CSS `display` | 元素一直被创建，适合频繁显隐 |
| `v-for="(person, i) in people"` | 渲染每一项 | `:key="person.id"` 采用稳定、唯一标识 |
| `@submit.prevent="search"` | 事件和修饰符 | `.prevent` 阻止默认行为，`.stop` 停止冒泡 |
| `v-model.trim="name"` | 表单双向绑定 | `.number` 尝试数值转换，`.lazy` 监听 change |

```html
<form @submit.prevent="search">
  <input v-model.trim="keyword" placeholder="姓名">
  <select v-model="gender"><option value="">全部</option><option :value="2">女</option></select>
  <button>查询</button>
</form>
<ul v-if="visible">
  <li v-for="person in people" :key="person.id">{{ person.name }}</li>
</ul>
```

`keyword`、`gender`、`visible`、`people` 先在 `data()` 声明，`search` 后续由 `methods` 实现。`value="2"` 是字符串，`:value="2"` 给数值。文本输入的 `v-model` 约等于 `:value="keyword" @input="keyword = $event.target.value"`。同一元素上同时写 `v-for` 和 `v-if` 时 Vue 2 的 `v-for` 优先，Vue 3 的 `v-if` 优先。用计算属性先过滤或拆一层容器，两代写法更容易读。

## 响应式、派生值与生命周期

计算属性用来从已有状态得到新值。Getter 返回计算结果，Vue 按响应式依赖缓存它。Vue 3 组合式 API 在脚本中通过 `.value` 读取计算结果。

初始请求可在状态可用时发起，需要读取渲染 DOM 的操作放 mounted/onMounted。缓存组件另有激活与停用钩子。由运行时在对应阶段调用，用户不用手动调用生命周期。

### 响应式追踪与变更边界

Vue 2 初始化时对已存在属性定义 getter/setter。渲染读取数据时收集依赖，写入时通知相关 watcher，组件随后批量更新。已有属性连续改几次，一般会在同一轮更新合并。Vue 2 的对象新增/删除属性和直接按下标赋数组元素有检测限制。预先声明根字段，给嵌套已有响应式对象加字段可用 `this.$set`，删除可用 `this.$delete`。

```js
// 在 Vue 2 组件方法中，profile 和 rows 已在 data() 声明。
this.$set(this.profile, 'nickname', '小林')
this.rows.splice(0, 1, { id: 1, name: '林岚' })
await this.$nextTick()
console.log(this.$refs.firstRow)
```

`Vue.set(target, key, value)` / `$set` 返回赋的值。替换已声明的整个对象、`splice`、`push` 等能触发更新。`this.rows[0] = …` 与 `this.rows.length = 0` 应改用 `splice` 或替换数组。`nextTick(callback?)` 等当前 Vue 更新批次，省略回调时支持 Promise 的环境可 `await`。`$refs` 要等挂载或相应节点创建后才有引用。

### methods、computed 与 watch

`methods` 适合事件、命令和普通函数。`computed` 适合从状态推导结果，读取时使用缓存，依赖变了才重新求值。`watch` 适合根据变化做副作用，如请求、保存、同步参数。普通 watch 回调给出 `(newValue, oldValue)`。监听嵌套变化可用 `deep: true`，原地修改时新旧对象可能同一引用。`immediate: true` 注册后先执行。`vm.$watch(expOrFn, callback, options?)` 返回注销函数。

```js
export default {
  data() { return { keyword: '', employees: [] } },
  computed: {
    filtered() { return this.employees.filter(row => row.name.includes(this.keyword)) }
  },
  watch: {
    keyword(newValue) { console.log('筛选关键词', newValue) }
  }
}
```

`filter(predicate)` 返回新数组。模板使用 `filtered`，不用调用。计算属性中避免发请求或改其他状态。项目搜索可以 watch 后加防抖、取消和过期结果保护，也可在表单提交时明确请求，便于控制页码重置。

### 生命周期

| 钩子 | 可做的事 |
| --- | --- |
| `beforeCreate`、`created` | `created` 可读数据和方法，可预取与 DOM 无关的数据 |
| `beforeMount`、`mounted` | `mounted` 访问当前组件 DOM，或首次查询 |
| `beforeUpdate`、`updated` | 观察更新前后，避免在 `updated` 无条件改响应式数据 |
| `beforeDestroy`、`destroyed` | 停计时器、取消请求、注销全局监听 |
| `activated`、`deactivated` | `<keep-alive>` 缓存组件的激活与停用 |

```js
export default {
  mounted() { this.timer = setInterval(this.refreshClock, 1000) },
  beforeDestroy() { clearInterval(this.timer) },
  methods: { refreshClock() { console.log(new Date().toLocaleTimeString()) } }
}
```

组件挂载和浏览器整页资源加载是不同事件。工程中可以先在 `data` 声明 `timer: null`，异步加载也要在销毁时清理。Vue 3 生命周期把 destroy 改为 unmount。

## Vue 2 常用 API 边界

Vue 2 对已声明的 data 属性建立响应式访问。对象新增字段可用 `Vue.set(target, key, value)`。修改状态后，如果必须立即读新 DOM，可用 `this.$nextTick()` 等待渲染队列处理完。

`Vue.set`、`Vue.delete` 用于 Vue 2 对象属性变更，`vm.$nextTick` 等待 DOM 更新，`vm.$emit` 将事件向父组件传递。

项目组合按 Vue 2、Vue Router 3、Vuex 3 阅读。组件 `v-model` 默认 value/input，生命周期销毁钩子为 beforeDestroy/destroyed。

Vue 2 原生控件由 v-model 协调值和事件；自定义组件默认使用 `value` 与 `input`。`.sync` 的更新通过 `update:属性名` 事件传给父组件。

## 组件化与通信

组件定义包含模板和状态逻辑。局部注册写入使用方 components。Vue 2 全局用 Vue.component，Vue 3 用 app.component。在注册范围内的模板标签可渲染对应组件实例。

### 单文件组件、注册和 Props

`.vue` 单文件组件的 `<template>` 描述结构，`<script>` 导出组件选项，`<style scoped>` 生成带作用域限制的选择器。Vue 2 模板需要一个根节点。组件可用 `Vue.component(name, options)` 全局注册，或通过 `components: { EmployeeRow }` 局部注册。浏览器 DOM 模板中的标签和事件名采用 kebab-case。

```vue
<!-- EmployeeRow.vue -->
<template>
  <div><slot :employee="employee">{{ employee.name }}</slot><button @click="$emit('edit', employee.id)">编辑</button></div>
</template>
<script>
export default { props: { employee: { type: Object, required: true } } }
</script>
```

父组件用 `<EmployeeRow :employee="row" @edit="openEditor" />` 传数据和监听事件。`props` 描述类型、必填、默认值和验证；对象/数组默认值使用工厂函数。子组件通过 `$emit(name, ...args)` 通知父组件，父侧可接 `id`；组件自定义事件不会沿整个组件树冒泡。表单子组件通常将 prop 映射到本地草稿或事件，直接改 prop 或嵌套对象会破坏数据归属。

### 插槽、自定义 v-model、深层通信

父组件 `<template #default="{ employee }">{{ employee.name.toUpperCase() }}</template>` 消费子组件插槽传出的参数。`<slot name="footer">` 给命名区块，父组件写 `#footer`。Vue 2.6 起可用 `v-slot`，旧工程常有 `slot-scope`。插槽内容运行在父作用域，子方要显式把所需值作为 slot prop 提供。

```vue
<!-- SearchBox.vue -->
<template><input :value="value" @input="$emit('input', $event.target.value)"></template>
<script>
export default { props: { value: { type: String, default: '' } } }
</script>
```

父端 `<SearchBox v-model="keyword" />` 默认展开为 `:value="keyword" @input="keyword = $event"`。`model: { prop, event }` 可改约定。`.sync` 对应 `update:propName`。`provide`/`inject` 给深层后代共享依赖，Vue 2 的注入绑定本身没有自动反应性；传入已被观测的对象可保留其属性响应性。跨页面状态用 store，旧 Event Bus 读到 `bus.$on` 时检查相应的 `$off`，迁移时拆清事件来源。

## Vue Router 3 与 Vuex 3

Router 负责根据 URL 选页面，Vuex 负责跨组件共享状态。Vue 2 工程分别安装对应主版本，入口把 router 和 store 实例传给根 Vue，组件才能访问 `$route`、`$router` 和 `$store`。

`state` 保存共享状态，getter 读取派生值。用 `commit(type, payload?)` 提交同步修改，用 `dispatch(type, payload?)` 调用 action。

### 路由配置、参数和守卫

路由把 URL 映射到组件。`<router-link>` 生成导航，`<router-view>` 渲染当前路由组件。组件用 `$route` 读位置，用 `$router` 控制导航。`params` 来自 `/emps/:id` 等路径模板，`query` 来自 `?page=2`。命名路由适合传 `params`，传 `path` 时自行构造路径。

```js
import Vue from 'vue'
import VueRouter from 'vue-router'
import Login from './views/Login.vue'
import Employees from './views/Employees.vue'
Vue.use(VueRouter)
const router = new VueRouter({
  mode: 'hash',
  routes: [
    { path: '/login', name: 'login', component: Login },
    { path: '/emps', name: 'employees', component: Employees, meta: { auth: true } }
  ]
})
router.beforeEach((to, from, next) => {
  if (to.matched.some(record => record.meta.auth) && !sessionStorage.getItem('demo-token')) {
    next({ name: 'login', query: { redirect: to.fullPath } })
  } else { next() }
})
export default router
```

`new VueRouter({ routes, mode, base })` 创建路由实例，传给 `new Vue({ router })`。`next()` 放行，`next(false)` 中止，`next(location)` 重定向，每条逻辑路径调用一次。`router.push(location)` 增加历史记录，`replace` 替换，Router 3 较新版本无回调时返回 Promise，处理导航失败时按实际版本 API 区分。`history` 模式部署要提供 SPA 回退，Hash 的 `#` 后路径由浏览器处理。嵌套路由配置 `children` 并在父组件放第二个 `<router-view>`；同组件切换 ID 时监听 `$route.params.id` 或用 `beforeRouteUpdate`。

### Vuex 3 的 state、getters、mutations 和 actions

跨页面共享登录、用户权限等状态时用 store。`state` 保存数据，`getters` 派生状态，`mutations` 同步修改，`actions` 组织异步工作并提交 mutation。`dispatch(type, payload?)` 返回 Promise，`commit(type, payload?)` 触发 mutation。组件可用 `mapState`、`mapGetters`、`mapMutations`、`mapActions` 减少重复访问。

```js
import Vue from 'vue'
import Vuex from 'vuex'
import { signIn } from './api'
Vue.use(Vuex)
export default new Vuex.Store({
  state: { role: '', token: '' },
  getters: { canWrite: state => state.role === 'admin' },
  mutations: { session(state, value) { Object.assign(state, value) } },
  actions: { async login({ commit }, payload) { commit('session', await signIn(payload)) } }
})
```

页面用 `await this.$store.dispatch('login', form)` 等登录完成，异常由组件展示。列表加载状态属于当前页面。大型 store 按业务拆 `modules`，设置 `namespaced: true` 后以 `dispatch('auth/login', payload)` 调用对应模块。严格模式可发现 mutation 外部的状态修改。会话恢复由前后端共同约定，`sessionStorage` 和 `localStorage` 中的值可被同源脚本读取。

## Vue CLI、webpack 与 Element UI

依赖由 package.json 和锁文件定义。开发命令走项目 scripts，base 或 publicPath 对齐实际部署路径。开发服务便于调试，构建输出静态文件供部署。

### 构建链和依赖

Node.js 运行本机开发工具，npm 安装、锁定依赖并执行 `package.json` 的 `scripts`。Vue CLI 已进入维护模式，旧工程常用 `@vue/cli-service` 驱动 webpack。webpack 依据入口和 import 构建依赖图，`vue-loader` 编译 SFC，Babel 处理 JavaScript 目标兼容，CSS loader/插件处理样式和提取资源。Vue 2 旧工程常需保证 `vue-template-compiler` 与 `vue` 一致，核对 Vue 2.7 与 vue-loader 的编译器配置。

```powershell
node -v
npm -v
# 在带 package-lock.json 的旧项目目录执行
npm ci
npm run serve
npm run build
```

`npm ci` 严格依锁文件安装，`npm install` 更新依赖时可能修改锁文件。`npm run serve` 在 Vue CLI 项目启动开发热更新，`npm run build` 生成 `dist/`。入口 `public/index.html` → `src/main.js` → `src/App.vue` → 路由视图。不要把 `.vue` 当成浏览器原生可执行文件。`vue.config.js` 是项目配置，`devServer.proxy` 用于开发，`publicPath` 配部署路径。`process.env.NODE_ENV` 与 `VUE_APP_*` 有构建注入规则，客户端内容可以被用户读到。

```js
// vue.config.js
module.exports = {
  devServer: { proxy: { '/api': { target: 'http://127.0.0.1:8787', changeOrigin: true } } }
}
```

上线把 `dist/` 放静态服务。开发代理下有效的 `/api`，上线要由实机代理或服务端提供相同地址。历史模式要在 API 路由之外配置 `index.html` 回退，静态文件缺失可保留 404。调试入口看 Console、Network、Vue Devtools，再查构建配置和环境变量。

### Element UI 2 的安装、表格、表单与分页

```js
// src/main.js
import Vue from 'vue'
import ElementUI from 'element-ui'
import 'element-ui/lib/theme-chalk/index.css'
Vue.use(ElementUI)
```

```vue
<template>
  <section>
    <el-table :data="rows" row-key="id"><el-table-column prop="name" label="姓名" /></el-table>
    <el-pagination :current-page.sync="page" :page-size="size" :total="total" @current-change="load" />
    <el-dialog title="编辑员工" :visible.sync="open">
      <el-form ref="form" :model="draft" :rules="rules">
        <el-form-item label="姓名" prop="name"><el-input v-model.trim="draft.name" /></el-form-item>
      </el-form>
    </el-dialog>
  </section>
</template>
```

`data` 是行数组，`prop` 选择列字段，复杂单元格用作用域插槽。`total` 是全部符合条件的记录数，`page-size` 是页容量。`current-change` 传新页码，修改筛选要重置为第一页。对话框的 `.sync` 与 `visible` 属于 Element UI 写法。输入校验靠 `el-form` 的 `model`/`rules` 与 `el-form-item` 的 `prop`，`this.$refs.form.validate(valid => …)` 中确认通过再提交。慢请求期间禁止重复提交，校验前后捕获后端业务错误。

## 员工管理工程与迁移

### 员工管理后台

```text
vue2-admin/
  public/index.html        挂载点
  src/main.js             装配 Vue、Element UI、路由与状态
  src/App.vue             站点入口和 router-view
  src/router.js           登录与员工页面的映射、路由守卫
  src/store.js            会话状态及权限 getter
  src/api.js              Axios 实例与员工服务
  src/views/Login.vue     登录表单
  src/views/Employees.vue 筛选、表格、分页和编辑弹窗
  vue.config.js           开发代理与端口
```

- 登录表单 → Axios → 服务端返回角色与 Token → Vuex mutation 写入会话。路由守卫从 store 判断登录状态，401 清理会话并跳转 `/login`。
- `mounted` 首次查询。筛选条件放入 `params`，表格取 `rows`，分页取 `total`。读取失败保留上一次成功的数据。连续查询仅使用最新响应，离开组件时取消请求。
- 编辑弹窗使用独立 `draft`，新增与编辑共用字段校验。保存后重新请求，删除当前页最后一项时回到有数据的页。界面按角色显示编辑入口，服务端每次写入时校验权限。

`projects/mock-server.mjs` 提供本地 API。`admin / demo123` 可读写，`reader / demo123` 只读。

```powershell
# 终端 1
cd projects
node mock-server.mjs

# 终端 2，从根目录运行
cd projects/vue2-admin
npm ci
npm run serve
# 生产构建输出 dist/
npm run build
```

### Vue 2 到 Vue 3 的迁移差异

| 范围 | Vue 2 | Vue 3 |
| --- | --- | --- |
| 启动与插件 | `new Vue`、`Vue.use` | `createApp`、`app.use` |
| 响应式 | getter/setter、`Vue.set` | Proxy 对象与 ref，多数新增字段可直接赋值 |
| 组件 `v-model` | `value` / `input` | `modelValue` / `update:modelValue`，可带参数 |
| 组件卸载 | `beforeDestroy` / `destroyed` | `beforeUnmount` / `unmounted` |
| 全局事件、过滤器 | 有实例事件总线和 filters | 移除这些接口，改组件事件、store、普通函数 |
| 插槽与根节点 | `$scopedSlots`、单根 | 插槽函数统一，多根需注意属性继承 |
| 路由与状态 | Router 3、Vuex 3 | Router 4 或兼容的后续版本，Pinia / Vuex 4 |
| UI 组件 | Element UI 2 | Element Plus，逐项查看改名、插槽和交互差异 |

迁移从锁定旧版本和回归用例开始，核对第三方库兼容性后再更新入口、组件通信、路由和组件库。改完回归登录、筛选、分页和保存。`@vue/compat` 可在兼容阶段暴露警告，清理完迁移项后移除。Vue 3 支持 Options API，改写 Composition API 可以单独完成。

## 完整运行示例

在空目录运行 `npm init -y`、`npm install vue@2.7.16`，创建 `index.html` 后用浏览器打开。

### index.html

```html
<!doctype html>
<html lang="zh-CN">
<meta charset="utf-8">
<title>Vue 2 计数器</title>
<div id="app">
  <button type="button" @click="increment">计数：{{ count }}</button>
</div>
<script src="./node_modules/vue/dist/vue.js"></script>
<script>
  new Vue({
    el: '#app',
    data: { count: 0 },
    methods: {
      increment() { this.count += 1 }
    }
  })
</script>
</html>
```

`el` 指向挂载元素，`data.count` 是模板读取的响应式值，`@click` 调用 `methods.increment`。这里使用包含模板编译器的 Vue 2 浏览器构建。

**运行结果**　按钮从 `计数：0` 开始，每点击一次加 1。
