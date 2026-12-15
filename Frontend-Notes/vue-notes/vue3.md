# Vue 3

[文件结构、运行命令和结果](#完整运行示例)

## 从静态页面到数据驱动

### Vue、应用实例与 Options API

Vue 是渐进式界面框架。小页面可只接管某个容器，大应用同时使用组件、路由、状态管理、构建工具。原生 DOM 写法需要手动查元素和改内容，Vue 模板表达数据与界面的对应关系。把模板、状态和事件组织好后，修改状态即可更新相应节点。

全局浏览器构建通过 `Vue.createApp` 启动，ESM 浏览器构建用 `import { createApp }` 导入。浏览器 ESM 通常通过 HTTP 服务加载，Vite 项目从 `vue` 包导入。多个插值可以读取同一个状态字段，更新该字段时，相关显示会同步更新。

```html
<div id="app"><h1>{{ message }}</h1><button @click="change">更改</button></div>
<script type="module">
  import { createApp } from './vue.esm-browser.js'
  const app = createApp({
    data() { return { message: 'Hello Vue' } },
    methods: { change() { this.message = '第一次更新' } }
  })
  app.mount('#app')
</script>
```

`createApp(rootComponent, rootProps?)` 返回应用对象，可注册插件与组件。`mount(container)` 接选择器或元素并返回根组件实例。`data()` 返回状态对象，`methods` 中的普通方法通过实例 `this` 访问数据。`{{ }}` 将值作为文本输出。直接在 HTML 中使用模板需要带编译器的构建。工程中的 `.vue` 模板由插件预编译。

### 指令、表达式与员工表单

| 用法 | 输入与效果 |
| --- | --- |
| `v-bind:src="row.image"` / `:src="row.image"` | 求值后绑定属性，也常用于 `:class` / `:style` |
| `v-for="(row, index) in rows" :key="row.id"` | 渲染每个员工，索引从 0 开始，key 关联稳定身份 |
| `v-if`、`v-else-if`、`v-else` | 按条件分别挂载和卸载，分支相邻 |
| `v-show="open"` | 改 `display`，保留 DOM，适合经常切换 |
| `v-model.trim="filters.name"` | 输入与状态同步，可加 `.number`、`.lazy` |
| `v-on:click="edit(row.id)"` / `@click="edit(row.id)"` | 绑定监听器，可用 `$event` 传原始事件 |
| `v-text` / `v-html` | 纯文本 / 解析 HTML，未信任的数据使用文本 |

```vue
<template>
  <form @submit.prevent="search">
    <input v-model.trim="filters.name" placeholder="姓名">
    <select v-model="filters.gender"><option value="">不限</option><option :value="1">男</option><option :value="2">女</option></select>
    <button>查询</button><button type="button" @click="reset">清空</button>
  </form>
  <table><tbody><tr v-for="row in rows" :key="row.id">
    <td><img v-if="row.image" :src="row.image" width="30" :alt="row.name"></td>
    <td>{{ row.name }}</td><td>{{ jobNames[row.job] ?? '未知' }}</td>
  </tr></tbody></table>
</template>
```

模板里的 `filters`、`rows`、`jobNames` 和回调来自组件逻辑。职位编号使用 `{1:'班主任',2:'讲师',3:'学工主管',4:'教研主管',5:'咨询师'}`，性别可用 `v-if`/`v-else-if`/`v-else` 或字典。原生 `select` 的 `value="1"` 是字符串，`:value="1"` 是数字。模板使用表达式，避免写完整 JS 语句和复杂分支。`@submit.prevent` 阻止表单提交刷新整页。`v-if` 和 `v-for` 写同一元素时 `v-if` 优先，无法使用该元素循环变量，可使用列表计算属性或在 `<template v-for>` 上放 key。

## 两种 API 风格与响应式

### Options API、setup() 与 script setup

Options API 将逻辑按 `data`、`methods`、`computed`、`watch`、`mounted` 等分类，通过组件实例访问。Composition API 把相关行为按功能放在一起，用导入的函数读写状态。普通 `setup(props, context)` 在组件 Options 生命周期之前运行，返回对象可暴露给模板，`context` 提供 `emit`、`slots`、`attrs`、`expose`。`<script setup>` 是编译语法，顶层绑定可直接用于模板，不通过组件 `this`。同一组件通常选择一种主要组织方式。

```vue
<script setup>
import { ref, onMounted } from 'vue'
const count = ref(0)
function increment() { count.value++ }
onMounted(() => { console.log('组件已挂载') })
</script>
<template><button @click="increment">count: {{ count }}</button></template>
```

用 Options API 实现同一按钮时，把 `count` 放 `data()`，`increment()` 放 `methods` 并写 `this.count++`，把 `onMounted` 内部逻辑移到 `mounted()`。`<script setup>` 每个组件实例执行一次，模块中共享的状态可显式放在外部模块。默认组件对父组件的模板 ref 不暴露内部绑定，必要时用 `defineExpose` 提供少量公共方法。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `createApp(Root).mount(target)` 与 `setup` | Root 是根组件，target 是选择器或元素。普通 setup 由 Vue 传入 props 和 context。 | createApp 返回 App，mount 挂载根组件。普通 setup 返回需暴露给模板的绑定或渲染函数。 | `<script setup>` 中模板可使用顶层绑定。setup 执行时不要依赖 Options API 的 this。 |

### ref、reactive 与解包规则

`ref(value)` 返回 Ref，JavaScript 中用 `.value` 读写；对象会做深层响应式转换。模板对顶层 Ref 自动解包。`reactive(target)` 需要对象或数组，返回 Proxy。原对象引用与代理不同，后续从代理访问。直接解构一份基本类型值只得到当时的值。`toRef(object, key)` 返回连接属性的 Ref，`toRefs(object)` 把当前可枚举属性转换为 Ref 集合。

```js
import { ref, reactive, toRef } from 'vue'
const rows = ref([])
const filters = reactive({ name: '', gender: '', job: '' })
const name = toRef(filters, 'name')
name.value = '林岚'                 // filters.name 同时更新
rows.value = [{ id: 1, name: '林岚' }]
Object.assign(filters, { name: '', gender: '', job: '' })
```

整体替换对象或数组时 `ref` 方便；稳定的一组字段可用 `reactive`。替换 `reactive` 变量会让使用旧 Proxy 的代码继续连着旧对象，可原地更新，或从一开始用 `ref` 包装。在深层 `reactive` 对象属性中通常解包 Ref，数组索引、Map 等集合访问仍要按 Ref 规则取 `.value`。`readonly` 返回只读代理，`shallowRef` 只跟踪 `.value` 替换，适用于明确手动替换的大型数据或外部状态。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| `ref`、`reactive` 与响应式连接 | ref 接收任意值，reactive 接收对象，toRef 可将对象的某个键连接为 Ref。 | ref 返回含 value 的引用，reactive 返回代理，unref 取 Ref 的 value 或直接返回传入值。 | 模板通常解包 Ref，脚本访问 `.value`。从 reactive 解构基本值时，用 toRef 或 toRefs 保持关联。 |

### computed、watch 与 watchEffect

| API | 参数 | 返回值与特征 |
| --- | --- | --- |
| `computed(getter)` | 纯同步推导函数 | 只读 computed Ref，依赖未变可使用缓存 |
| `computed({get, set})` | 读取、写入方法 | 可写 computed Ref，将赋值转换为源状态更新 |
| `watch(source, callback, options?)` | Ref、getter、响应式对象或数组来源 | 停止函数式句柄。默认等待变化，回调接新值、旧值与清理注册函数 |
| `watchEffect(effect, options?)` | 同步读取依赖的副作用函数 | 停止函数式句柄。立即执行并自动收集同步阶段读到的依赖 |

```js
import { ref, computed, watch, watchEffect } from 'vue'
const query = ref('')
const rows = ref([{ id: 1, name: '林岚' }])
const matches = computed(() => rows.value.filter(row => row.name.includes(query.value)))
watch(query, (value, previous) => console.log(previous, '→', value))
const stop = watchEffect(() => { document.title = `结果 ${matches.value.length}` })
// 不再需要手工注册的监听时调用 stop()
```

监听 `reactive` 的单个字符串字段要传 `() => filters.name`。`watch(filters, cb)` 直接监听响应式对象时默认深度跟踪，原地修改新旧对象可能指向同一对象。`immediate: true` 先运行一次，`flush: 'post'` 可在组件 DOM 更新后运行，`flush: 'sync'` 会立即触发，需要控制成本。`watchEffect(async () => …)` 自动追踪只发生于第一次 `await` 之前的同步部分。监听请求用 `onCleanup(() => controller.abort())`，Vue 3.5+ 的 `onWatcherCleanup` 必须同步注册。组合异步操作时仍可用序号忽略旧结果。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 侦听清理、调度与取消 | watch 的 callback 第三个参数可接收 cleanup 注册函数。Vue 3 watchEffect 在同步执行时追踪响应式读取。 | 来源变化或停止侦听时清理旧副作用。flush: post 在组件 DOM 更新后执行回调。 | 异步请求可在清理函数中取消，避免旧请求覆盖最新状态。 |
| 计算属性 `computed(getter)` 或 Options 的 computed | getter 读取基础状态并返回派生值。Vue 3 也接受包含 get、set 的对象。Vue 2 Options 中可为计算属性声明 get 和 set。 | 根据响应式依赖缓存。Vue 3 调用 computed() 得到 Ref，脚本读 `.value`。 | getter 保持纯计算，网络请求、计时器等副作用放 watcher 或事件处理。 |

### 依赖追踪、批处理与 nextTick

读取 Proxy 属性或 `ref.value` 时，Vue 记录当前渲染/计算/监听依赖。写入时触发受影响的工作，Vue 把渲染调度到队列，避免连续写多次就真实更新多次 DOM。模板会编译成渲染函数，组件生成虚拟节点树，更新时比较并修改对应真实节点。`key` 用于匹配可复用节点与组件状态。访问变更后的 DOM 时 `await nextTick()`，等待 Vue 完成当前 DOM 更新批次；请求完成仍需单独 `await`。

```js
import { nextTick } from 'vue'
async function showEditor() {
  editorOpen.value = true
  await nextTick()
  editorInput.value?.focus()
}
```

`editorOpen` 是布尔 Ref，`editorInput` 是绑定到可条件渲染输入框的模板 Ref。`?.` 在尚无节点时跳过调用。Vue 3.5+ 可用 `useTemplateRef('editorInput')`，早期 Vue 3 用同名 `ref(null)`。性能排查先看响应式范围、更新次数和列表规模，再考虑 `shallowRef`、虚拟列表或组件懒加载。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 模板引用与 DOM 更新时机 | ref 给节点或组件命名。Vue 2 通过 $refs，Vue 3 可用 Ref 或 useTemplateRef。nextTick 可收回调，也可等待 Promise。 | 挂载后引用指向 DOM 或组件公开实例，nextTick 完成时已处理当前队列中的 DOM 更新。 | v-if 销毁节点时引用可能为空。只有需要读取更新后的 DOM 时才等待。 |


## Vue 3 响应式与生态

`ref` 支持原始值和对象，`reactive` 面向对象；`toRef` 保留单个属性的连接，`toRefs` 批量转换响应式对象，`unref` 返回 ref 内部值或原值。

使用 Vue Router 4、Pinia 和 Vite 时区分导航、全局状态和资源构建。组件表单默认 `modelValue`／`update:modelValue`，宏能力随 Vue 小版本变化。


Vue 3 默认组件模型传入 `modelValue`，以 `update:modelValue` 发出变更。Vue 3.4+ 的 defineModel 将这一协议包装成可读写的引用。

## 单文件组件、通信与组合逻辑

### SFC、Props、emits 与插槽

`.vue` 文件把 `<script>`（逻辑）、`<template>`（DOM 结构）、`<style>`（样式）放在一起。`scoped` 将选择器转换为组件作用域，必要时用 `:deep()` 影响子组件内部，通常优先使用公开可配置的组件样式。文件名和组件名使用清晰的多词名；`<script setup>` 导入的组件可以直接渲染。

```vue
<!-- EmployeeRow.vue -->
<script setup>
defineProps({ row: { type: Object, required: true } })
const emit = defineEmits(['edit'])
</script>
<template>
  <div><slot :row="row">{{ row.name }}</slot><button @click="emit('edit', row.id)">编辑</button></div>
</template>
```

父端可用 `<EmployeeRow :row="person" @edit="openEditor"><template #default="{ row }">{{ row.name }}</template></EmployeeRow>`。Props 是父到子的输入，子发事件通知父方。`defineProps()`、`defineEmits()` 是编译宏，在 `<script setup>` 无需导入。宏支持运行时声明或 TypeScript 类型声明。子方不应改 props，复杂对象也应区分独立草稿。组件自定义事件不会跨多层自动冒泡。命名插槽 `<slot name="footer">` 对应父端 `#footer`，作用域插槽可传行对象、索引及操作函数。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| Props、事件和单向数据流 | 父组件传属性，子组件声明类型、required 和默认值。事件 payload 由子组件构造。 | Props 更新来自父组件。子组件用 emit 把变更意图交给父组件处理。 | 对象或数组默认值使用工厂。不要在子组件直接更新父级的状态对象。 |
| 默认插槽、具名插槽与作用域数据 | 子组件通过 slot 留内容区域，name 指定区域。传给 slot 的属性在父组件通过 v-slot 接收。 | 调用方可以提供内容并读取子组件公开的数据。 | 插槽模板默认在提供内容的一方作用域求值，子组件数据要显式作为插槽属性暴露。 |

### 组件 v-model 与依赖注入

默认 `v-model` 约定 `modelValue` 和 `update:modelValue`。`v-model:page` 对应 `page` 和 `update:page`。Vue 3.4+ `defineModel()` 返回可写 Ref 并生成对应声明。父侧已有来源时，避免子侧单设默认值导致两边初始值不一致。

```vue
<script setup>
const keyword = defineModel({ type: String, required: true })
</script>
<template><input v-model.trim="keyword"></template>
```

`provide(key, value)` 向后代发布依赖，`inject(key, defaultValue?)` 在后代取最近值；同名冲突可用导出的 `Symbol` 作为 key。传入响应式 Ref 可保留响应关系，推荐提供 `readonly(state)` 与显式动作函数。只在父子之间通信时优先 Props/事件。跨多个页面共享的业务状态适合 Pinia。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| Vue 3 组件 v-model | 默认传入 modelValue，并监听 update:modelValue。具名模型如 `v-model:title` 对应 title 与 update:title。 | 子组件通过事件提交新值，由父组件更新绑定状态。 | Vue 2 默认 value/input，两代代码不要混用。 |

### 生命周期与 Composables

| 阶段 | Options API | Composition API |
| --- | --- | --- |
| 创建 | `beforeCreate`、`created` | `setup()` 或 `<script setup>` 内初始化 |
| 挂载 | `beforeMount`、`mounted` | `onBeforeMount`、`onMounted` |
| 更新 | `beforeUpdate`、`updated` | `onBeforeUpdate`、`onUpdated` |
| 卸载 | `beforeUnmount`、`unmounted` | `onBeforeUnmount`、`onUnmounted` |
| 缓存活跃 | `activated`、`deactivated` | `onActivated`、`onDeactivated` |

注册钩子如 `onMounted(callback, target?)` 通常在组件 setup 同步调用，回调安排在相应阶段。`mounted` 可做首次员工查询，`unmounted` 取消请求、移除监听。`onUpdated` 不可无条件写回依赖。`onErrorCaptured` 可处理后代异常，`app.config.errorHandler` 可集中记录。

```js
// composables/useOnline.js
import { ref, onMounted, onUnmounted } from 'vue'
export function useOnline() {
  const online = ref(true)
  function update() { online.value = navigator.onLine }
  onMounted(() => {
    update()
    window.addEventListener('online', update)
    window.addEventListener('offline', update)
  })
  onUnmounted(() => {
    window.removeEventListener('online', update)
    window.removeEventListener('offline', update)
  })
  return { online }
}
```

组合式函数把有状态的逻辑和生命周期一起复用，变量声明在函数体内使每次调用独立。返回各自 Ref，使 `const { online } = useOnline()` 仍可响应。`navigator.onLine` 只能描述浏览器网络提示，接口是否可达还要实际请求。动态组件用 `<component :is="CurrentView">`，切换要缓存可包 `<KeepAlive>`；`Teleport` 可把弹层渲染到 `body` 并保留组件逻辑关系。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 挂载、更新与卸载钩子 | 初始请求可在状态可用时发起，需要读取渲染 DOM 的操作放 mounted/onMounted。缓存组件另有激活与停用钩子。 | 由运行时在对应阶段调用，用户不用手动调用生命周期。 | 监听器、计时器和外部实例需清理。Vue 2 销毁钩子和 Vue 3 卸载钩子名称不同。 |

## Node.js、npm、Vite 与 TypeScript

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 开发启动、构建与部署路径 | 依赖由 package.json 和锁文件定义。开发命令走项目 scripts，base 或 publicPath 对齐实际部署路径。 | 开发服务便于调试，构建输出静态文件供部署。 | 把项目根目录作为终端位置，先检查脚手架版本与 Node 环境，再运行脚本。 |

### 工程化与初始化

工程化覆盖模块化、组件化、规范化、自动化。模块隔离请求和工具函数，组件复用界面，目录和 lint 统一团队规则，脚本贯穿开发、测试、打包和上线。Node.js 是运行时，npm 是包管理器，`create-vue` 是脚手架，Vite 是开发和构建工具，承担不同工作。

```powershell
node -v
npm -v
npm create vue@latest
cd my-vue-app
npm install
npm run dev
npm run build
npm run preview
```

Node 版本需符合所用 Vite 版本的要求。`create-vue` 可配置 TypeScript、JSX、Router、Pinia、Vitest、端到端测试和 ESLint。`npm create vue@3.3.4` 选择脚手架版本，Vue 运行库版本由生成的 `package.json` 决定。`npm install` 用于安装或调整依赖，`npm ci` 按锁文件安装。Vite 默认开发端口为 5173，端口被占用时以终端显示为准。

```text
index.html               浏览器入口和 #app
src/main.js              创建应用并安装插件
src/App.vue              根组件
src/assets/              由 import 进入依赖图的资源
src/components/          通用组件
src/views/               路由页面
public/                  原样提供的静态文件
vite.config.js           Vue 插件、端口、代理、构建选项
package.json             依赖、脚本、项目元数据
package-lock.json        可复现安装的依赖版本
node_modules/            安装的依赖
dist/                    生产构建结果
```

Vite 开发时按需提供模块与 HMR，Vue 插件转换 SFC；生产构建优化并输出静态资源和拆分的 JS。`npm run preview` 用于本地预览 `dist`。模块名如 `'vue'` 由构建工具映射，浏览器原生模块不直接认识该包名，除非配 import map 等解析规则。项目中安装 Axios 用 `npm install axios`，锁文件随源码提交。

### 环境变量、代理、部署与调试

```js
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
export default defineConfig({
  plugins: [vue()],
  server: { proxy: { '/api': { target: 'http://127.0.0.1:8787', changeOrigin: true } } }
})
```

用 `import.meta.env.MODE`、`DEV`、`PROD`、`BASE_URL` 读取构建环境。`VITE_*` 客户端可读，公开配置例如 `VITE_API_BASE=/api`，密钥交给服务端。`.env.[mode]` 为指定模式提供值，加载后变更需重启 dev server。部署 `dist` 时为 `/api` 配反向代理，`createWebHistory` 需要页面路由回退到 `index.html`。部署到子目录时，Vite `base` 与 Router base 一致。API 查错看 Network，响应式和组件树看 Vue Devtools。

### TypeScript 最小集成

```vue
<script setup lang="ts">
import { ref } from 'vue'
type Employee = { id: number; name: string; gender: 1 | 2; job: number }
const props = defineProps<{ initialRows: Employee[] }>()
const selected = ref<Employee | null>(null)
const emit = defineEmits<{ select: [row: Employee] }>()
function select(row: Employee) { selected.value = row; emit('select', row) }
</script>
<template><button v-for="row in props.initialRows" :key="row.id" @click="select(row)">{{ row.name }}</button></template>
```

类型给编辑器和编译检查使用，运行时仍要验证后端 JSON。新增项目可直接选择 TS；既有 JS 项目分文件引入。`tsconfig` 决定类型检查规则，Vue SFC 可跑 `vue-tsc --noEmit`，Vite 的 TS 转译不会自动等同类型检查。重要接口应结合字段校验和 Vitest。端到端测试从浏览器验证登录、筛选和编辑链路。

## 客户端路由与状态管理

### Vue Router 4

```js
import { createRouter, createWebHashHistory } from 'vue-router'
const router = createRouter({
  history: createWebHashHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/login', name: 'login', component: () => import('./views/Login.vue') },
    { path: '/emps/:id?', name: 'employees', component: () => import('./views/Employees.vue'), meta: { auth: true } }
  ]
})
router.beforeEach(to => {
  if (to.meta.auth && !sessionStorage.getItem('demo-token')) return { name: 'login', query: { redirect: to.fullPath } }
})
```

主入口 `app.use(router)`，根组件放 `<RouterView />`。`RouterLink` 生成链接。组件用 `useRoute()` 取当前路由，`useRouter()` 取控制实例。`router.push(to)` / `replace(to)` 返回 Promise，`push({ name:'employees', params:{id:1}, query:{page:2} })` 依命名路由生成地址。导航守卫可以返回 `false` 取消、位置对象重定向、空值放行。守卫读取 store 前要确保安装 Pinia。路由参数变更可能复用同一个实例，需监听参数或用 `onBeforeRouteUpdate`。授权最终由接口做，前端守卫和菜单控制解决体验问题。登录返回路径应限制为应用内白名单/可信路由。

### Pinia store、storeToRefs 与会话

```js
// stores/session.js
import { defineStore } from 'pinia'
export const useSession = defineStore('session', {
  state: () => ({ token: '', role: '' }),
  getters: { canWrite: state => state.role === 'admin' },
  actions: { setSession(data) { this.$patch({ token: data.token, role: data.role }) } }
})
```

`createPinia()` 创建插件，入口 `app.use(pinia)`，`defineStore(id, optionsOrSetup)` 返回 `useStore` 函数。`useSession()` 得到当前 Pinia 的 store。组件可直接 `store.canWrite`，解构 state/getters 用 `storeToRefs(store)`，actions 可直接解构。Options Store 的 `$reset()` 重新取 state，Setup Store 自行写 reset。`$patch` 可一次改多字段，`$subscribe` 可观察状态，持久化需要显式实现。表单草稿和表格加载状态留给页面，跨页面共享登录和权限。Ajax 的 401 用统一会话入口清除并引导登录，403 保留登录并提示。

`storeToRefs(store)` 返回 store 的响应式状态和 getter 对应的 ref，便于解构后继续追踪更新。action 直接从 store 调用。脚本中用 .value 访问 ref，模板中的顶层 ref 可自动解包。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| Pinia 的 store、派生值与更新 | defineStore 接收稳定 ID 及 options 或 setup，useStore 获取实例，storeToRefs 提取响应式属性。 | state/getters 保持关联，actions 返回其实际结果。$patch 支持对象或函数形式。 | 持久化需插件或订阅实现。直接解构响应式属性可能使值与 store 断开。 |

## Element Plus 与员工管理

通过应用安装组件库或按需注册组件。表格与表单分别接收数据、校验规则和绑定状态。事件参数取决于组件接口。上传完成后读取实际响应或提供的文件对象，再更新预览地址与提交值。

### 接入、按钮、表格、分页、弹窗与表单

```js
// src/main.js
import { createApp } from 'vue'
import ElementPlus from 'element-plus'
import zhCn from 'element-plus/es/locale/lang/zh-cn'
import 'element-plus/dist/index.css'
import App from './App.vue'
createApp(App).use(ElementPlus, { locale: zhCn }).mount('#app')
```

`npm install element-plus` 安装组件库，业务工程可根据体积按需引入。`el-button` 的 `type` 有 `primary`、`success`、`info`、`warning`、`danger` 等，`plain` 为朴素风格。表格 `:data` 绑定多行数据，`prop` 对应字段，`#default="{ row }"` 自定义头像、性别、职位列。数据时间值可先标准化，再按本地格式展示。`el-pagination` 的 `v-model:current-page` 和 `v-model:page-size` 绑定数字，`total` 由服务端筛选后的总数提供，页长/筛选变化先重置页码。使用同一入口触发加载，避免同时由多个回调重复发送。

```vue
<template>
  <el-table :data="rows" row-key="id" border>
    <el-table-column prop="name" label="姓名" />
    <el-table-column label="职位"><template #default="{ row }">{{ jobNames[row.job] }}</template></el-table-column>
  </el-table>
  <el-pagination v-model:current-page="page" :page-size="size" :total="total" layout="prev, pager, next, total" @current-change="load" />
  <el-dialog v-model="dialogOpen" title="员工信息" width="460px">
    <el-form ref="formRef" :model="form" :rules="rules">
      <el-form-item label="姓名" prop="name"><el-input v-model.trim="form.name" /></el-form-item>
    </el-form>
    <template #footer><el-button type="primary" :loading="saving" @click="save">保存</el-button></template>
  </el-dialog>
</template>
```

`el-dialog v-model` 接布尔值，Element UI 2 的 `:visible.sync` 不适用于这个接口。`el-form` 的 `model` 是表单对象，`rules.name` 对应 `prop="name"`，可用 `await formRef.value.validate()`，失败需捕获。`resetFields()` 以组件初始值为基准，编辑和新增切换时可先重建草稿再 `clearValidate()`。表单还可用 `el-select`、`el-radio-group`、`el-checkbox-group`、`el-date-picker`；日期传输明确时区或使用 `value-format="YYYY-MM-DD"` 保留纯日期。

| 用法 | 参数、配置或条件 | 返回值或执行效果 | 使用要点 |
| --- | --- | --- | --- |
| 列表请求、分页和更新 | 请求参数由关键字、筛选和页码提供，删除或编辑使用业务 ID，不能用表格下标代替。 | 响应行用于页面渲染，分页信息由接口提供。 | 修改筛选条件时通常从第一页开始，旧请求结果需防止覆盖新筛选。 |

### 员工筛选与列表加载

- 浏览器页用 `createApp({ data, methods, mounted })`，初始表格绑定 `empList`，表单绑定 `name`、`gender`、`job`，查询和清空由按钮事件触发。
- `mounted` 或 `onMounted(load)` 首次加载。Axios 的 `get(url, { params: filters })` 将条件放入 URL，结果从 `result.data.data` 取出。
- `EmpList.vue` 中用 `ref` 保存表单和列表，Element Plus 表单读取筛选条件，表格使用 `:data` 绑定响应数组。若接口按页返回 `{ rows, total }`，表格绑定 `rows`，分页组件绑定 `total`。

```js
// 员工筛选参数与列表结果
const { data } = await axios.get('https://web-server.itheima.net/emps/list', {
  params: { name: filters.name, gender: filters.gender, job: filters.job }
})
if (data.code === 1 && Array.isArray(data.data)) rows.value = data.data
```

员工字段可包含 `id`、`name`、`image`、`gender`、`job`、`entrydate`、`updatetime`。日期格式、业务码和错误结构取决于接口合同。Axios 实例统一负责会话与错误处理，页面负责加载、错误、空列表和成功状态。

### 员工管理后台

- `src/main.js` 装配 Vue、Pinia、Router 和 Element Plus。`src/router.js` 配置登录与员工列表，未登录访问受保护页面时跳转 `/login`。
- `src/stores/session.js` 存放会话，`src/api.js` 封装 Axios 和认证请求头。登录成功保存会话，401 清理并重新登录，403 显示权限不足。
- `src/views/Employees.vue` 绑定筛选、表格、分页及编辑弹窗。`src/composables/useEmployees.js` 管理取消与加载顺序。修改页长时重置页码，空列表单独展示。编辑使用草稿，提交成功再刷新。写权限由服务端校验。

`projects/mock-server.mjs` 提供 `/api`。`admin / demo123` 可读写，`reader / demo123` 只读。

```powershell
# 终端 1
cd projects
node mock-server.mjs

# 终端 2，从根目录运行
cd projects/vue3-admin
npm ci
npm run dev
# 构建输出 dist/
npm run build
```

### Vue 2 工程迁移

迁移项包括 `new Vue`、全局插件、`.sync` / `v-model`、过滤器、Event Bus、插槽、根节点、卸载钩子、路由和 UI。Vue Router 4 使用 `createRouter({ history })`。Pinia 的 action 可直接更新状态。Element Plus 组件需要核对属性与事件。先保留 Options API 完成兼容迁移，Composition API 重构可单独进行。响应式回归包括 Vue 2 新增属性与数组索引修改、Vue 3 解构后响应性丢失。

## 完整运行示例

使用 Node.js 22.12 或更新版本。在空目录运行 `npm init -y`、`npm install vue@3.5` 和 `npm install -D vite@7 @vitejs/plugin-vue@6`。按路径保存文件，运行 `npx vite` 做开发验证，运行 `npx vite build` 生成产物，再运行 `npx vite preview` 检查构建结果。

文件位置：

```text
index.html
vite.config.mjs
src/main.js
src/App.vue
```

### index.html

```html
<!doctype html>
<html lang="zh-CN">
<meta charset="utf-8">
<title>Vue 3 计数器</title>
<div id="app"></div>
<script type="module" src="/src/main.js"></script>
</html>
```

### vite.config.mjs

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({ plugins: [vue()] })
```

### src/main.js

```javascript
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

### src/App.vue

```vue
<script setup>
import { ref } from 'vue'
const count = ref(0)
function increment() { count.value += 1 }
</script>

<template>
  <button type="button" @click="increment">计数：{{ count }}</button>
</template>
```

`createApp` 创建应用并挂载根组件。`ref` 的值在脚本中用 `.value` 修改，模板里会自动解包。Vite 的 Vue 插件负责把单文件组件编译进产物。

**运行结果**　开发页和预览页均能点击计数按钮，`dist/` 内有 `index.html` 和打包后的 JavaScript。
