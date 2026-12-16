# 前端测试

## 测试范围

| 类型 | 检查对象 | 示例 |
| --- | --- | --- |
| 单元测试 | 一个函数或一段独立逻辑 | 根据商品数量计算总价 |
| 组件测试 | 组件渲染和用户交互 | 点击按钮后更新计数 |
| 接口模拟测试 | 前端收到不同接口结果后的行为 | 请求成功显示列表，请求失败显示提示 |
| 端到端测试 | 浏览器中的完整用户流程 | 登录后进入列表页，提交搜索并显示结果 |

回归测试用于在修改后重新验证已有行为。适合把曾经出错的输入、交互和预期结果写成可重复执行的断言。

## Vitest 单元测试

在已有的 Vite 项目根目录安装 Vitest。所用 Node.js 版本应满足项目锁文件中 Vite 和 Vitest 的要求。可先运行 `node -v` 和 `npm -v` 查看环境版本。

```bash
npm install -D vitest
npx vitest --version
```

```text
项目根目录/
├── package.json
└── src/
    ├── cart.js
    └── cart.test.js
```

**src/cart.js**

```javascript
export function subtotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0)
}
```

**src/cart.test.js**

```javascript
import { expect, test } from 'vitest'
import { subtotal } from './cart.js'

test('累加金额和数量的乘积', () => {
  expect(subtotal([{ price: 12, quantity: 2 }])).toBe(24)
})

test('空购物车的合计为零', () => {
  expect(subtotal([])).toBe(0)
})
```

| 写法 | 作用 |
| --- | --- |
| `test(name, fn)` | 注册测试。第一个参数是测试名称，第二个参数是测试运行时调用的函数 |
| `expect(actual).toBe(expected)` | 检查计算值与预期值是否相同 |
| `expect(actual).toEqual(expected)` | 比较数组或对象的内容 |
| `vi.fn(implementation?)` | 创建能记录调用的模拟函数，可提供模拟实现 |
| `mockResolvedValue(value)` | 让模拟函数返回一个以 `value` 兑现的 Promise |

在项目根目录执行 `npx vitest run`，期望两个测试通过。 `npx vitest` 可用于开发时持续监听，按 `Ctrl+C` 结束。异步测试需要等待 Promise，再断言最终结果。

## Vue 组件测试

Vue 3 项目可用 Vue Test Utils 2 挂载组件，并使用 jsdom 提供测试需要的 DOM。沿用项目已有的 Vue 插件配置。

```bash
npm install -D @vue/test-utils@2 jsdom
npx vitest run --environment jsdom
```

```javascript
import { mount } from '@vue/test-utils'
import { expect, test } from 'vitest'
import { defineComponent, h } from 'vue'

const Counter = defineComponent({
  data: () => ({ count: 0 }),
  render() {
    return h('button', { onClick: () => { this.count++ } }, String(this.count))
  }
})

test('点击后按钮显示新的计数', async () => {
  const wrapper = mount(Counter)
  await wrapper.get('button').trigger('click')
  expect(wrapper.get('button').text()).toBe('1')
  wrapper.unmount()
})
```

把示例保存为 `src/Counter.test.js`。 `mount(Component, options?)` 返回组件包装器，可通过 `options.props` 传入属性。 `get(selector)` 找不到元素时会抛错，适合用于应存在的元素。 `trigger('click')` 触发事件，等待它完成后再读取更新后的文本。

## 模拟接口

将请求函数作为参数传入，可以在测试中控制服务的返回内容，并验证查询字段是否按接口约定传递。

```javascript
import { expect, test, vi } from 'vitest'

async function loadBooks(request, search) {
  const result = await request({ search })
  return result.items
}

test('将搜索词交给接口，并读取返回的图书列表', async () => {
  const request = vi.fn().mockResolvedValue({ items: ['JavaScript'] })
  await expect(loadBooks(request, 'JS')).resolves.toEqual(['JavaScript'])
  expect(request).toHaveBeenCalledWith({ search: 'JS' })
})
```

可将示例保存为 `src/books.test.js`。 `mockRejectedValue(new Error('请求失败'))` 可用于构造失败分支。组件存在异步加载时，应等待相应状态出现，再检查列表、空状态或错误提示。

## Playwright 端到端测试

在已有前端项目的根目录执行 `npm init playwright@latest`，按项目选择 JavaScript 或 TypeScript，再执行 `npx playwright install chromium` 安装浏览器。测试脚本和配置文件会保存在项目中。

下面的测试适用于已有“搜索图书”输入框的页面。开发服务在 `127.0.0.1:5173` 监听，提交表单后调用同源的 `/api/books`。项目可以在另一个终端启动服务，也可以在 Playwright 配置中用 `webServer` 启动。

```javascript
import { expect, test } from '@playwright/test'

test('搜索后显示接口返回的图书', async ({ page }) => {
  await page.route('**/api/books?*', route => route.fulfill({
    json: { items: ['JavaScript'] }
  }))
  await page.goto('http://127.0.0.1:5173/')
  const search = page.getByRole('textbox', { name: '搜索图书' })
  await search.fill('JS')
  await search.press('Enter')
  await expect(page.getByText('JavaScript', { exact: true })).toBeVisible()
})
```

`page.route()` 在访问页面前注册，让匹配的请求收到固定测试数据。 `page.getByRole()` 按用户可见的控件角色和名称定位。 `toBeVisible()` 会等待预期状态，不需要额外插入固定延时。

在项目根目录运行 `npx playwright test` 执行测试，运行 `npx playwright show-report` 查看已生成的 HTML 报告。手动启动的开发服务可在对应终端用 `Ctrl+C` 关闭。

[Vitest](https://vitest.dev/guide/) · [Vue Test Utils](https://test-utils.vuejs.org/guide/) · [Playwright](https://playwright.dev/docs/intro)

[前端开发](../README.md) · [学习路线 · 第 01 阶段](../../%E5%85%A8%E6%A0%88%E4%B8%8E%20AI%20%E5%AD%A6%E4%B9%A0%E8%B7%AF%E7%BA%BF.md)
