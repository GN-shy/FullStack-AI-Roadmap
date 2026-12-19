# Webpack 5 

# 一、Webpack 基础与项目搭建

## 1. Webpack 是什么

Webpack 是一个前端模块打包工具（Module Bundler）。

在前端项目中，通常包含 HTML、CSS、JavaScript、图片、字体以及各种第三方依赖。Webpack 可以根据模块之间的依赖关系，对这些资源进行分析、处理、转换和打包，最终生成浏览器可以使用的文件。

### 主要作用

- 模块化管理：分析 JavaScript 模块之间的依赖关系。
- 资源处理：处理 CSS、Less、图片、字体等资源。
- 代码转换：通过 Loader 转换不同类型的文件。
- 功能扩展：通过 Plugin 扩展构建能力。
- 代码优化：压缩代码、删除无用代码、拆分公共模块。
- 项目构建：生成可以部署上线的生产环境文件。

### 开发目录与打包目录

开发阶段：

```
project/
├── src/
│   ├── index.js
│   ├── utils/
│   │   └── check.js
│   ├── css/
│   │   └── index.css
│   └── assets/
│       └── logo.png
├── public/
│   └── index.html
├── package.json
└── webpack.config.cjs
```

打包后：

```
dist/
├── index.html
├── js/
│   └── main.js
├── css/
│   └── main.css
└── assets/
    └── logo.png
```

## 2. Webpack 与其他技术的关系

| 技术       | 本质                | 作用                    |
| ---------- | ------------------- | ----------------------- |
| HTML       | 标记语言            | 构建网页结构            |
| CSS        | 样式语言            | 设置网页样式            |
| JavaScript | 编程语言            | 实现网页交互            |
| ES6        | JavaScript 语言标准 | 提供模块化等语法        |
| Node.js    | JavaScript 运行环境 | 运行 Webpack 等开发工具 |
| npm        | 包管理工具          | 安装和管理依赖          |
| Webpack    | 构建工具            | 处理和打包前端项目      |
| Express    | 后端框架            | 提供 HTTP 接口          |
| Axios      | 请求库              | 发送 HTTP 请求          |
| 浏览器     | 前端运行环境        | 运行打包后的代码        |

Webpack 在 Node.js 环境中运行，打包后的前端代码通常在浏览器中运行。

## 3. Webpack 工作流程

```
开发者编写源代码
       ↓
Webpack 读取配置
       ↓
找到入口文件 Entry
       ↓
分析模块之间的依赖
       ↓
建立依赖关系图
       ↓
使用 Loader 处理资源
       ↓
使用 Plugin 扩展构建功能
       ↓
执行代码优化
       ↓
生成构建产物 Output
       ↓
部署上线
```

## 4. Webpack 核心概念

| 概念         | 中文       | 作用                   |
| ------------ | ---------- | ---------------------- |
| Entry        | 入口       | 指定从哪个文件开始打包 |
| Output       | 出口       | 指定打包结果输出位置   |
| Loader       | 加载器     | 处理不同类型的文件     |
| Plugin       | 插件       | 扩展 Webpack 功能      |
| Mode         | 模式       | 设置开发或生产环境     |
| DevServer    | 开发服务器 | 提供本地开发环境       |
| Resolve      | 模块解析   | 设置模块查找规则       |
| Optimization | 优化       | 控制打包优化           |

# 二、项目初始化与环境搭建

## 1. 创建项目目录

```
mkdir "E:\开发环境\webpack-project"

cd "E:\开发环境\webpack-project"
```

## 2. 初始化 npm 项目

```
npm init -y
```

生成：

```
webpack-project/
└── package.json
```

`package.json` 是项目配置文件，主要记录：

- 项目名称。
- 项目版本。
- 项目依赖。
- 项目运行命令。
- 其他项目信息。

## 3. 安装 Webpack

```
npm install -D webpack@5 webpack-cli@5
```

| 依赖        | 作用                 |
| ----------- | -------------------- |
| webpack     | Webpack 核心打包工具 |
| webpack-cli | 提供命令行操作       |

`-D` 表示安装为开发依赖，等价于 `--save-dev`。

## 4. 安装开发服务器

```
npm install -D webpack-dev-server@4
```

作用：

- 启动本地开发服务器。
- 监听代码变化。
- 自动重新编译。
- 支持热更新。

## 5. 安装常用 Loader 和 Plugin

```
npm install -D html-webpack-plugin@5 css-loader@6 style-loader@3 less@4 less-loader@11 mini-css-extract-plugin@2 css-minimizer-webpack-plugin@5 cross-env@7
```

| 依赖                         | 作用                 |
| ---------------------------- | -------------------- |
| html-webpack-plugin          | 自动生成 HTML        |
| css-loader                   | 解析 CSS             |
| style-loader                 | 将 CSS 注入页面      |
| less                         | Less 编译器          |
| less-loader                  | 让 Webpack 处理 Less |
| mini-css-extract-plugin      | 提取独立 CSS         |
| css-minimizer-webpack-plugin | 压缩 CSS             |
| cross-env                    | 跨平台设置环境变量   |

## 6. 安装 Axios

```
npm install axios
```

Axios 属于业务依赖，通常放在 `dependencies` 中。

## 7. 查看安装结果

```
npm ls --depth=0
```

查看 Webpack 版本：

```
npx webpack -v
```

查看开发服务器命令：

```
npx webpack serve --help
```

## 8. 项目初始化后的目录

```
webpack-project/
├── node_modules/
├── package.json
└── package-lock.json
```

| 文件              | 作用                       |
| ----------------- | -------------------------- |
| node_modules      | 存放实际安装的依赖         |
| package.json      | 声明项目依赖及运行脚本     |
| package-lock.json | 锁定具体依赖版本及依赖关系 |

# 三、ES6 模块化与第一次打包

## 1. 创建项目结构

```
webpack-project/
├── src/
│   ├── index.js
│   └── utils/
│       └── check.js
├── package.json
└── package-lock.json
```

`src` 是 source 的缩写，表示源代码目录。

## 2. ES Module 模块导出

`src/utils/check.js`

```
export function checkPhone(phone) {
    return /^1\d{10}$/.test(phone)
}

export function checkCode(code) {
    return /^\d{6}$/.test(code)
}
```

常见模块化语法：

| 语法            | 作用           |
| --------------- | -------------- |
| export          | 导出模块内容   |
| import          | 导入模块内容   |
| export default  | 默认导出       |
| import ... from | 从指定模块导入 |

## 3. ES Module 模块导入

`src/index.js`

```
import { checkPhone, checkCode } from './utils/check.js'

console.log(checkPhone('13812345678'))

console.log(checkCode('123456'))
```

`index.js` 依赖 `check.js`，Webpack 从入口文件开始分析依赖关系。

## 4. 第一次打包

```
npx webpack --mode development
```

默认配置：

| 配置            | 默认值           |
| --------------- | ---------------- |
| Entry           | `./src/index.js` |
| Output Path     | `./dist`         |
| Output Filename | `main.js`        |

生成：

```
dist/
└── main.js
```

## 5. 浏览器运行打包结果

创建 HTML：

```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>Webpack 学习</title>
</head>
<body>

    <h1>Webpack 第一次打包</h1>

    <script src="./dist/main.js"></script>

</body>
</html>
```

运行结果：

```
true
true
```

浏览器运行的是打包后的 `dist/main.js`。

# 四、Webpack 配置文件

## 1. webpack.config.cjs

Webpack 配置文件用于统一管理项目的构建规则。

在项目根目录创建：

```
webpack.config.cjs
```

使用 `.cjs` 表示该配置文件采用 CommonJS 模块化规范。

## 2. 基础配置

```
const path = require('path')

module.exports = {
    mode: 'development',

    entry: './src/index.js',

    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'main.js',
        clean: true
    }
}
```

## 3. mode

用于指定 Webpack 的构建模式。

```
mode: 'development'
```

| 模式        | 作用                         |
| ----------- | ---------------------------- |
| development | 开发模式，方便调试           |
| production  | 生产模式，启用默认优化       |
| none        | 不启用上述两种模式的默认优化 |

## 4. entry

指定打包入口。

```
entry: './src/index.js'
```

Webpack 从该文件开始分析模块依赖。

## 5. output

指定打包结果的输出配置。

```
output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'main.js',
    clean: true
}
```

| 配置     | 作用                     |
| -------- | ------------------------ |
| path     | 输出目录，必须是绝对路径 |
| filename | 输出文件名称             |
| clean    | 构建前清理旧的输出文件   |

## 6. path.resolve()

`path` 是 Node.js 内置模块，用于处理文件路径。

```
const path = require('path')

path.resolve(__dirname, 'dist')
```

假设项目目录为：

```
E:\开发环境\webpack-project
```

最终得到：

```
E:\开发环境\webpack-project\dist
```

| 属性             | 作用                       |
| ---------------- | -------------------------- |
| `__dirname`      | 当前 CommonJS 文件所在目录 |
| `path.resolve()` | 将路径解析为绝对路径       |

## 7. module.exports

```
module.exports = {
    mode: 'development',
    entry: './src/index.js'
}
```

`module.exports` 用于导出 CommonJS 模块内容。

Webpack 通过读取导出的配置对象获取构建规则。

## 8. npm scripts

在 `package.json` 中配置：

```
{
    "scripts": {
        "build": "webpack --mode production",
        "build:dev": "webpack --mode development"
    }
}
```

执行：

```
npm run build
```

相当于：

```
webpack --mode production
```

npm scripts 会自动查找项目的 `node_modules/.bin`。

# 五、HTML 自动生成

## 1. HtmlWebpackPlugin

HtmlWebpackPlugin 是 Webpack 插件，用于自动生成 HTML 文件，并自动引入打包后的 JS 和 CSS 资源。

解决的问题：

- 不需要手动创建最终 HTML。
- 不需要手动引入打包后的 JS。
- 文件名变化时自动更新资源引用。

## 2. 安装

```
npm install -D html-webpack-plugin@5
```

## 3. 创建 HTML 模板

`public/index.html`

```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>Webpack 项目</title>
</head>
<body>

    <h1>登录页面</h1>

    <input id="phone" placeholder="请输入手机号">

    <button id="loginBtn">登录</button>

    <p id="message"></p>

</body>
</html>
```

## 4. 配置插件

```
const path = require('path')

const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
    mode: 'development',

    entry: './src/index.js',

    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'main.js',
        clean: true
    },

    plugins: [
        new HtmlWebpackPlugin({
            template: './public/index.html',
            filename: 'index.html'
        })
    ]
}
```

## 5. 常用配置

| 配置     | 作用                           |
| -------- | ------------------------------ |
| plugins  | 配置插件                       |
| template | 指定 HTML 模板                 |
| filename | 指定生成的 HTML 文件名         |
| chunks   | 指定当前 HTML 需要引入的 Chunk |

`new` 用于创建插件实例。

生成：

```
dist/
├── index.html
└── main.js
```

HTML 会自动引入打包后的 JS。

# 六、Loader 与 CSS 处理

## 1. Loader 是什么

Loader 是 Webpack 的文件转换工具。

Webpack 需要通过 Loader 处理 CSS、Less 等非 JavaScript 资源。

例如：

```
import './css/index.css'
```

Webpack 遇到 CSS 文件时，需要使用相应的 Loader 进行处理。

## 2. CSS Loader

安装：

```
npm install -D css-loader@6 style-loader@3
```

| Loader       | 作用                  |
| ------------ | --------------------- |
| css-loader   | 解析 CSS 文件及其依赖 |
| style-loader | 将 CSS 注入页面       |

## 3. 编写 CSS

`src/css/index.css`

```
body {
    background-color: #f5f5f5;
    font-family: Arial, sans-serif;
}

input {
    width: 240px;
    padding: 10px;
}

button {
    padding: 10px 20px;
    background-color: #1677ff;
    color: white;
    border: none;
    cursor: pointer;
}
```

## 4. 在 JavaScript 中导入 CSS

```
import './css/index.css'
```

## 5. 配置 CSS Loader

```
module: {
    rules: [
        {
            test: /\.css$/i,
            use: ['style-loader', 'css-loader']
        }
    ]
}
```

| 配置   | 作用               |
| ------ | ------------------ |
| module | 模块处理配置       |
| rules  | 文件处理规则       |
| test   | 匹配需要处理的文件 |
| use    | 指定使用的 Loader  |

## 6. Loader 执行顺序

```
use: ['style-loader', 'css-loader']
```

普通 Loader 的转换阶段通常从右向左执行。

```
CSS 文件
   ↓
css-loader
   ↓
style-loader
   ↓
浏览器
   ↓
页面显示样式
```

# 七、Less 处理

## 1. Less 是什么

Less 是 CSS 预处理语言，可以使用变量、嵌套、运算和混合等功能。

例如：

```
@primary-color: #1677ff;

.login {
    padding: 20px;

    button {
        background-color: @primary-color;
    }
}
```

浏览器不能直接将 Less 当作普通 CSS 使用，需要先编译。

## 2. 安装

```
npm install -D less@4 less-loader@11
```

## 3. 配置 Less Loader

```
module: {
    rules: [
        {
            test: /\.css$/i,
            use: ['style-loader', 'css-loader']
        },

        {
            test: /\.less$/i,
            use: [
                'style-loader',
                'css-loader',
                'less-loader'
            ]
        }
    ]
}
```

执行顺序：

```
Less
 ↓
less-loader
 ↓
css-loader
 ↓
style-loader
 ↓
浏览器
```

## 4. 使用 Less

`src/css/login.less`

```
@primary: #1677ff;

.login {
    width: 300px;
    margin: 100px auto;

    button {
        background-color: @primary;
        color: white;
    }
}
```

入口导入：

```
import './css/login.less'
```

# 八、图片、字体与静态资源处理

## 1. Asset Modules

Webpack 5 内置 Asset Modules，可以处理图片、字体等静态资源。

常见资源：

- PNG
- JPG
- SVG
- GIF
- WebP
- 字体文件

不需要额外安装传统的 file-loader 和 url-loader。

## 2. 四种资源类型

| 类型           | 作用                         |
| -------------- | ---------------------------- |
| asset/resource | 输出独立文件                 |
| asset/inline   | 转换为 Data URL              |
| asset/source   | 导出原始文本                 |
| asset          | 根据文件大小自动选择处理方式 |

## 3. 配置图片处理

```
module: {
    rules: [
        {
            test: /\.(png|jpg|jpeg|gif|svg|webp)$/i,

            type: 'asset',

            parser: {
                dataUrlCondition: {
                    maxSize: 8 * 1024
                }
            },

            generator: {
                filename: 'assets/[hash][ext][query]'
            }
        }
    ]
}
```

默认情况下：

- 不超过 8 KiB 的资源可以转换为 Data URL。
- 超过阈值的资源输出为独立文件。

## 4. 在 JavaScript 中使用图片

HTML：

```
<img id="logo" alt="网站标志">
```

JavaScript：

```
import logo from './assets/logo.png'

document.querySelector('#logo').src = logo
```

Webpack 会处理图片，并让 `logo` 得到最终资源地址。

## 5. 在 CSS 中使用图片

```
body {
    background-image: url('../assets/logo.png');
}
```

css-loader 会识别其中的资源依赖，并交给 Webpack 处理。

# 九、开发服务器与热更新

## 1. webpack-dev-server

webpack-dev-server 是 Webpack 的开发服务器。

主要作用：

- 启动本地开发服务器。
- 监听代码变化。
- 自动重新编译。
- 支持模块热替换。
- 提供开发代理。

## 2. 安装

```
npm install -D webpack-dev-server@4
```

## 3. 配置 npm scripts

```
{
    "scripts": {
        "dev": "webpack serve --mode development",
        "build": "webpack --mode production"
    }
}
```

## 4. 配置开发服务器

```
devServer: {
    port: 3000,
    open: true,
    hot: true,
    historyApiFallback: true
}
```

| 配置               | 作用                      |
| ------------------ | ------------------------- |
| port               | 设置服务器端口            |
| open               | 自动打开浏览器            |
| hot                | 启用模块热替换            |
| historyApiFallback | 支持 SPA History 路由回退 |

## 5. 启动项目

```
npm run dev
```

浏览器访问：

```
http://localhost:3000
```

修改代码并保存后，Webpack 会自动重新编译。

## 6. Live Reload 与 HMR

| 技术        | 作用                     |
| ----------- | ------------------------ |
| Live Reload | 整个页面刷新             |
| HMR         | 尝试只替换发生变化的模块 |
| 手动刷新    | 自己刷新浏览器           |

HMR 不保证所有模块都可以无刷新更新。

## 7. webpack-dev-server 与 Express

| 对比       | webpack-dev-server | Express              |
| ---------- | ------------------ | -------------------- |
| 本质       | 前端开发服务器     | Node.js Web 框架     |
| 主要用途   | 前端开发预览       | 提供 HTTP 接口       |
| 自动编译   | 支持               | 不负责               |
| 热更新     | 支持               | 不负责               |
| 数据库操作 | 不负责             | 可以通过业务代码实现 |

# 十、开发环境与生产环境

## 1. 开发环境

主要用于开发人员编写和调试代码。

特点：

- 自动编译。
- 热更新。
- Source Map。
- 方便调试。
- 构建速度优先。

## 2. 生产环境

用于最终用户访问。

特点：

- 压缩代码。
- 减少资源体积。
- 优化加载速度。
- 管理浏览器缓存。
- 优化构建产物。

## 3. Mode

```
mode: 'development'
```

或者：

```
mode: 'production'
```

## 4. 根据环境动态配置

```
module.exports = (env, argv) => {

    const isDev = argv.mode !== 'production'

    return {
        mode: isDev ? 'development' : 'production',

        entry: './src/index.js'
    }

}
```

## 5. cross-env

安装：

```
npm install -D cross-env@7
```

配置：

```
{
    "scripts": {
        "dev": "cross-env NODE_ENV=development webpack serve --mode development",
        "build": "cross-env NODE_ENV=production webpack --mode production"
    }
}
```

在配置文件中：

```
const isDev = process.env.NODE_ENV === 'development'
```

## 6. DefinePlugin

DefinePlugin 是 Webpack 内置插件，可以在构建时替换代码中的指定变量。

配置：

```
const webpack = require('webpack')

module.exports = {
    plugins: [
        new webpack.DefinePlugin({
            APP_NAME: JSON.stringify('管理系统'),
            API_BASE_URL: JSON.stringify('/api')
        })
    ]
}
```

业务代码：

```
console.log(APP_NAME)

console.log(API_BASE_URL)
```

变量会在构建过程中被替换为对应的值。

注意：不要将数据库密码、私密 API Key 等信息注入前端代码。

# 十一、Source Map 与路径别名

## 1. Source Map

Source Map 是一种代码映射文件，用于将打包后的代码映射回原始源代码，方便定位错误。

例如：

打包后的代码：

```
main.js:1
```

通过 Source Map 可以定位到原始源文件及对应位置。

## 2. 常见配置

```
devtool: 'eval-source-map'
```

| 配置              | 作用                     |
| ----------------- | ------------------------ |
| eval-source-map   | 开发调试                 |
| inline-source-map | 将映射内联               |
| source-map        | 生成独立 map 文件        |
| hidden-source-map | 生成映射但不添加常规引用 |
| false             | 不生成 Source Map        |

常见环境配置：

```
devtool: isDev ? 'eval-source-map' : false
```

## 3. Resolve Alias

路径别名用于简化模块导入路径。

原始路径：

```
import request from '../../../utils/request.js'
```

配置：

```
const path = require('path')

module.exports = {
    resolve: {
        alias: {
            '@': path.resolve(__dirname, 'src')
        }
    }
}
```

使用：

```
import request from '@/utils/request.js'
```

`@` 代表 `src` 目录。

注意：路径别名是 Webpack 的模块解析规则，不是 JavaScript 原生语法。

# 十二、Axios、接口模块化与跨域代理

## 1. 项目结构

```
src/
├── api/
│   └── user.js
├── utils/
│   ├── request.js
│   └── check.js
└── index.js
```

| 文件       | 作用           |
| ---------- | -------------- |
| request.js | Axios 公共配置 |
| user.js    | 用户接口       |
| check.js   | 数据校验       |
| index.js   | 页面业务逻辑   |

## 2. Axios 实例

安装：

```
npm install axios
```

`src/utils/request.js`

```
import axios from 'axios'

const request = axios.create({
    baseURL: '/api',
    timeout: 5000
})

export default request
```

| 参数    | 作用         |
| ------- | ------------ |
| baseURL | 请求基础地址 |
| timeout | 请求超时时间 |

## 3. 请求与响应拦截器

```
import axios from 'axios'

const request = axios.create({
    baseURL: '/api',
    timeout: 5000
})

// 请求拦截器
request.interceptors.request.use(config => {

    const token = localStorage.getItem('token')

    if (token) {
        config.headers.Authorization = `Bearer ${token}`
    }

    return config
})

// 响应拦截器
request.interceptors.response.use(

    response => response.data,

    error => Promise.reject(error)

)

export default request
```

| 拦截器     | 作用                         |
| ---------- | ---------------------------- |
| 请求拦截器 | 统一添加 Token、修改请求配置 |
| 响应拦截器 | 统一提取数据、处理错误       |

## 4. 接口模块化

`src/api/user.js`

```
import request from '@/utils/request.js'

export function getUser(id) {

    return request.get('/users', {
        params: {
            id
        }
    })

}

export function login(data) {

    return request.post('/login', data)

}
```

页面通过导入接口函数使用后端接口。

## 5. Express 后端接口

创建：

```
workspace/
├── webpack-project/
└── express-server/
```

安装：

```
mkdir express-server
cd express-server

npm init -y

npm install express@4
```

`app.js`

```
const express = require('express')

const app = express()

app.use(express.json())

app.get('/users', (req, res) => {

    res.json({
        code: 1,
        data: {
            id: req.query.id,
            name: 'Tom'
        }
    })

})

app.listen(8080, () => {

    console.log('后端服务器启动成功')

})
```

启动：

```
node app.js
```

## 6. 跨域问题

假设：

前端：

```
http://localhost:3000
```

后端：

```
http://localhost:8080
```

由于端口不同，属于不同源。

常见解决方式：

| 方式           | 作用                   |
| -------------- | ---------------------- |
| CORS           | 后端允许指定来源访问   |
| 开发代理       | 前端开发服务器转发请求 |
| Nginx 反向代理 | 生产环境转发请求       |

## 7. Webpack 开发代理

```
devServer: {
    port: 3000,

    proxy: {
        '/api': {
            target: 'http://localhost:8080',

            changeOrigin: true,

            pathRewrite: {
                '^/api': ''
            }
        }
    }
}
```

请求过程：

```
Axios
  ↓
请求 /api/users
  ↓
localhost:3000/api/users
  ↓
Webpack 开发服务器
  ↓
删除 /api 前缀
  ↓
localhost:8080/users
  ↓
Express
  ↓
返回 JSON
```

注意：开发代理不会自动进入生产环境，需要通过 Nginx 等配置生产代理。

## 8. 页面调用接口

```
import { getUser } from '@/api/user.js'

const button = document.querySelector('#loadBtn')

const result = document.querySelector('#result')

button.addEventListener('click', async () => {

    result.textContent = '加载中...'

    try {

        const res = await getUser(1)

        result.textContent = res.data.name

    } catch (error) {

        result.textContent = '请求失败'

        console.error(error)

    }

})
```

# 十三、生产环境 CSS 提取与压缩

## 1. MiniCssExtractPlugin

MiniCssExtractPlugin 用于将 CSS 从 JavaScript 中提取出来，生成独立 CSS 文件。

开发环境通常使用 style-loader 将 CSS 注入页面。

生产环境通常使用 MiniCssExtractPlugin 提取 CSS。

## 2. 安装

```
npm install -D mini-css-extract-plugin@2
```

## 3. 引入插件

```
const MiniCssExtractPlugin =
    require('mini-css-extract-plugin')
```

## 4. 配置 Loader

```
{
    test: /\.css$/i,

    use: [
        MiniCssExtractPlugin.loader,
        'css-loader'
    ]
}
```

MiniCssExtractPlugin.loader 替换 style-loader，不要让两者同时处理同一份 CSS。

## 5. 配置插件

```
plugins: [
    new MiniCssExtractPlugin({
        filename: 'css/[name].[contenthash:8].css'
    })
]
```

生成：

```
dist/
├── index.html
├── js/
│   └── main.js
└── css/
    └── main.css
```

## 6. CSS 压缩

安装：

```
npm install -D css-minimizer-webpack-plugin@5
```

引入：

```
const CssMinimizerPlugin =
    require('css-minimizer-webpack-plugin')
```

配置：

```
optimization: {
    minimizer: [
        '...',
        new CssMinimizerPlugin()
    ]
}
```

`...` 表示保留 Webpack 默认的压缩器。

## 7. 开发和生产环境切换 Loader

```
const cssLoader = isDev
    ? 'style-loader'
    : MiniCssExtractPlugin.loader
```

配置：

```
module: {
    rules: [

        {
            test: /\.css$/i,

            use: [
                cssLoader,
                'css-loader'
            ]
        },

        {
            test: /\.less$/i,

            use: [
                cssLoader,
                'css-loader',
                'less-loader'
            ]
        }

    ]
}
```

# 十四、文件哈希与浏览器缓存

## 1. Content Hash

Content Hash 用于根据资源内容生成哈希值，并将其加入文件名。

例如：

```
main.a8b7c9d2.js
```

修改文件内容后：

```
main.c9d2e7f1.js
```

资源地址变化后，浏览器会重新请求新文件。

## 2. 配置

```
output: {
    filename: 'js/[name].[contenthash:8].js'
}
```

## 3. 常见占位符

| 占位符        | 作用           |
| ------------- | -------------- |
| [name]        | Chunk 名称     |
| [hash]        | 哈希值         |
| [fullhash]    | 整次构建的哈希 |
| [chunkhash]   | Chunk 相关哈希 |
| [contenthash] | 内容相关哈希   |
| [ext]         | 文件扩展名     |

生产环境通常优先使用 contenthash。

# 十五、多入口与多页面打包

## 1. SPA 与 MPA

| 对比     | SPA               | MPA            |
| -------- | ----------------- | -------------- |
| 中文     | 单页面应用        | 多页面应用     |
| HTML     | 通常一个主要 HTML | 多个 HTML      |
| 页面切换 | 前端路由          | 加载其他 HTML  |
| 典型项目 | Vue 管理系统      | 传统多页面网站 |

## 2. 多页面项目结构

```
project/
├── public/
│   ├── login.html
│   ├── content.html
│   └── publish.html
├── src/
│   ├── login/
│   │   └── index.js
│   ├── content/
│   │   └── index.js
│   └── publish/
│       └── index.js
└── webpack.config.cjs
```

## 3. 配置多个入口

```
entry: {
    login: './src/login/index.js',
    content: './src/content/index.js',
    publish: './src/publish/index.js'
}
```

## 4. 配置出口

```
output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name]/index.js',
    clean: true
}
```

## 5. 为每个页面生成 HTML

```
plugins: [

    new HtmlWebpackPlugin({
        template: './public/login.html',
        filename: 'login/index.html',
        chunks: ['login']
    }),

    new HtmlWebpackPlugin({
        template: './public/content.html',
        filename: 'content/index.html',
        chunks: ['content']
    }),

    new HtmlWebpackPlugin({
        template: './public/publish.html',
        filename: 'publish/index.html',
        chunks: ['publish']
    })

]
```

## 6. 使用 map 简化配置

```
const pages = ['login', 'content', 'publish']

plugins: pages.map(name => {

    return new HtmlWebpackPlugin({

        template: `./public/${name}.html`,

        filename: `${name}/index.html`,

        chunks: [name]

    })

})
```

# 十六、CDN 与 externals

## 1. CDN

CDN 是内容分发网络，用于通过分布式节点提供静态资源。

常见资源：

- JavaScript。
- CSS。
- 图片。
- 字体。

## 2. npm 与 CDN 对比

| npm                | CDN                |
| ------------------ | ------------------ |
| 下载到项目依赖目录 | 浏览器请求远程资源 |
| 由构建工具处理     | 可以独立于构建产物 |
| 便于统一管理版本   | 依赖外部服务       |
| 支持模块级优化     | 通常加载预构建文件 |

## 3. externals

externals 用于指定不需要由 Webpack 打包的外部依赖。

配置：

```
externals: {
    axios: 'axios'
}
```

左侧 `axios` 表示模块名称，右侧 `axios` 表示运行时提供的全局变量名称。

HTML：

```
<script src="https://cdn.jsdelivr.net/npm/axios@1.7.2/dist/axios.min.js"></script>
```

需要保证 CDN 脚本先于使用它的业务代码加载。

# 十七、Tree Shaking 与动态导入

## 1. Tree Shaking

Tree Shaking 用于尽可能删除没有使用到的代码，减少打包体积。

`utils.js`

```
export function add(a, b) {
    return a + b
}

export function subtract(a, b) {
    return a - b
}
```

入口文件：

```
import { add } from './utils.js'

console.log(add(1, 2))
```

如果只使用 add，满足优化条件时，subtract 可以被删除。

### Tree Shaking 条件

1. 使用 ES Module 静态导入导出。
2. 使用相应的构建优化，通常是 production 模式。
3. 正确配置模块副作用。

`package.json`：

```
{
    "sideEffects": [
        "**/*.css",
        "**/*.less"
    ]
}
```

只有确认其他模块确实没有副作用时，才能正确设置相关配置。

## 2. 动态导入

动态导入使用：

```
import('./editor.js')
```

返回 Promise，可以实现代码分割和按需加载。

示例：

```
const button = document.querySelector('#editorBtn')

button.addEventListener('click', async () => {

    const module = await import('./editor.js')

    module.showEditor()

})
```

`editor.js`

```
export function showEditor() {

    console.log('打开编辑器')

}
```

用户点击按钮后，才需要加载对应的异步模块。

## 3. Tree Shaking 与动态导入的区别

| Tree Shaking       | 动态导入               |
| ------------------ | ---------------------- |
| 删除未使用代码     | 延迟加载需要的代码     |
| 减少无用资源       | 减少首屏加载资源       |
| 主要发生在构建阶段 | 构建时拆分、运行时加载 |
| 静态模块分析       | import()               |

# 十八、SplitChunks 公共代码提取

## 1. SplitChunks

SplitChunks 用于提取多个模块之间的公共依赖，减少重复打包。

例如：

```
login/index.js
    ↓
   Axios

content/index.js
    ↓
   Axios

publish/index.js
    ↓
   Axios
```

多个入口可能重复包含公共依赖。

## 2. 基础配置

```
optimization: {
    splitChunks: {
        chunks: 'all'
    }
}
```

| chunks  | 作用                 |
| ------- | -------------------- |
| async   | 处理异步 Chunk       |
| initial | 处理初始 Chunk       |
| all     | 处理初始和异步 Chunk |

## 3. 自定义公共代码分组

```
optimization: {
    splitChunks: {
        chunks: 'all',

        cacheGroups: {

            vendors: {
                test: /[\\/]node_modules[\\/]/,
                name: 'vendors',
                priority: 10
            },

            commons: {
                name: 'commons',
                minChunks: 2,
                minSize: 0,
                priority: 5,
                reuseExistingChunk: true
            }

        }
    }
}
```

| 配置               | 作用                    |
| ------------------ | ----------------------- |
| cacheGroups        | 自定义代码分组          |
| test               | 匹配需要提取的模块      |
| name               | 提取后的 Chunk 名称     |
| minChunks          | 最少被多少个 Chunk 使用 |
| minSize            | 最小体积限制            |
| priority           | 分组优先级              |
| reuseExistingChunk | 尽可能复用已有 Chunk    |

## 4. runtimeChunk

```
optimization: {
    runtimeChunk: 'single'
}
```

将 Webpack 的模块加载运行时代码提取到独立 Chunk。

# 十九、完整后台管理系统项目实战

## 1. 项目功能

| 页面         | 功能                             |
| ------------ | -------------------------------- |
| 登录页面     | 手机号校验、验证码校验、登录请求 |
| 文章管理页面 | 查询文章、筛选、分页、删除       |
| 文章发布页面 | 表单、富文本、图片上传、发布     |
| 公共模块     | Axios、Token、身份校验           |
| 公共组件     | 消息提示、错误处理               |

## 2. 项目结构

```
webpack-project/
├── public/
│   ├── login.html
│   ├── content.html
│   └── publish.html
│
├── src/
│   ├── login/
│   │   ├── index.js
│   │   └── index.less
│   │
│   ├── content/
│   │   ├── index.js
│   │   └── index.less
│   │
│   ├── publish/
│   │   ├── index.js
│   │   └── index.less
│   │
│   ├── api/
│   │   ├── user.js
│   │   └── article.js
│   │
│   ├── utils/
│   │   ├── request.js
│   │   ├── check.js
│   │   ├── auth.js
│   │   └── alert.js
│   │
│   ├── assets/
│   │   └── logo.png
│   │
│   └── css/
│       └── common.css
│
├── webpack.config.cjs
├── package.json
├── package-lock.json
└── .gitignore
```

## 3. 安装业务依赖

```
npm install bootstrap@5 form-serialize@0.7 @wangeditor/editor@5
```

| 依赖           | 作用          |
| -------------- | ------------- |
| Axios          | 网络请求      |
| Bootstrap      | UI 样式和组件 |
| form-serialize | 表单数据收集  |
| wangEditor     | 富文本编辑器  |

## 4. 身份认证模块

`src/utils/auth.js`

```
export function setToken(token) {
    localStorage.setItem('token', token)
}

export function getToken() {
    return localStorage.getItem('token')
}

export function removeToken() {
    localStorage.removeItem('token')
}

export function checkAuth() {

    if (!getToken()) {

        location.href = '../login/index.html'

        return false
    }

    return true
}
```

前端 Token 检查只能控制页面访问体验，真正的身份认证和权限校验必须由后端完成。

## 5. 公共请求模块

`src/utils/request.js`

```
import axios from 'axios'

import { getToken, removeToken } from './auth.js'

const request = axios.create({
    baseURL: '/api',
    timeout: 5000
})

request.interceptors.request.use(config => {

    const token = getToken()

    if (token) {
        config.headers.Authorization = `Bearer ${token}`
    }

    return config
})

request.interceptors.response.use(

    response => response.data,

    error => {

        if (error.response?.status === 401) {
            removeToken()
        }

        return Promise.reject(error)
    }

)

export default request
```

## 6. 用户接口模块

`src/api/user.js`

```
import request from '@/utils/request.js'

export function login(data) {
    return request.post('/login', data)
}

export function getUserInfo() {
    return request.get('/user/profile')
}
```

## 7. 文章接口模块

`src/api/article.js`

```
import request from '@/utils/request.js'

// 查询文章
export function getArticles(params) {
    return request.get('/articles', {
        params
    })
}

// 发布文章
export function addArticle(data) {
    return request.post('/articles', data)
}

// 查询文章详情
export function getArticle(id) {
    return request.get(`/articles/${id}`)
}

// 修改文章
export function updateArticle(id, data) {
    return request.put(`/articles/${id}`, data)
}

// 删除文章
export function deleteArticle(id) {
    return request.delete(`/articles/${id}`)
}

// 上传图片
export function uploadImage(file) {

    const formData = new FormData()

    formData.append('image', file)

    return request.post('/upload', formData)
}
```

接口地址需要根据实际后端接口文档调整。

## 8. 登录页面业务逻辑

```
import { login } from '@/api/user.js'

import { setToken } from '@/utils/auth.js'

const form = document.querySelector('#loginForm')

form.addEventListener('submit', async event => {

    event.preventDefault()

    const phone = document.querySelector('#phone').value

    const code = document.querySelector('#code').value

    try {

        const res = await login({
            phone,
            code
        })

        setToken(res.data.token)

        location.href = '../content/index.html'

    } catch (error) {

        alert('登录失败')

    }

})
```

登录流程：

```
用户填写表单
    ↓
监听 submit 事件
    ↓
校验输入
    ↓
调用用户接口
    ↓
Axios 请求拦截器
    ↓
发送 HTTP 请求
    ↓
后端处理登录
    ↓
返回 Token
    ↓
Axios 响应拦截器
    ↓
保存 Token
    ↓
跳转文章管理页面
```

## 9. 文章查询与渲染

`src/content/index.js`

```
import { checkAuth } from '@/utils/auth.js'

import { getArticles } from '@/api/article.js'

const tbody = document.querySelector('#articleList')

async function loadArticles() {

    try {

        const res = await getArticles({
            page: 1,
            per_page: 10
        })

        tbody.replaceChildren()

        res.data.results.forEach(item => {

            const tr = document.createElement('tr')

            const title = document.createElement('td')

            title.textContent = item.title

            const date = document.createElement('td')

            date.textContent = item.pubdate

            tr.append(title, date)

            tbody.appendChild(tr)

        })

    } catch (error) {

        console.error('文章加载失败', error)

    }

}

if (checkAuth()) {
    loadArticles()
}
```

使用 `textContent` 渲染普通文本，可以避免将不可信数据直接作为 HTML 插入页面。

## 10. 表单数据收集

导入：

```
import serialize from 'form-serialize'
```

使用：

```
const form = document.querySelector('#articleForm')

const data = serialize(form, {
    hash: true,
    empty: true
})

console.log(data)
```

| 参数        | 作用                 |
| ----------- | -------------------- |
| hash: true  | 将表单数据转换为对象 |
| empty: true | 保留空值字段         |

HTML：

```
<input name="title">

<textarea name="content"></textarea>
```

得到：

```
{
    title: '文章标题',
    content: '文章内容'
}
```

## 11. 富文本编辑器

使用 wangEditor。

HTML：

```
<div id="toolbar"></div>

<div id="editor"></div>

<textarea name="content" id="content" hidden></textarea>
```

JavaScript：

```
import {
    createEditor,
    createToolbar
} from '@wangeditor/editor'

import '@wangeditor/editor/dist/css/style.css'

const editor = createEditor({
    selector: '#editor',

    html: '<p></p>',

    config: {
        placeholder: '请输入文章内容'
    }
})
```

# 二十、Git 与项目依赖管理

## 1. .gitignore

用于指定 Git 忽略的文件和目录。

```
node_modules/
dist/
.env
.env.local
*.log
```

## 2. 文件上传规则

| 文件               | 是否通常提交 |
| ------------------ | ------------ |
| src                | 是           |
| public             | 是           |
| webpack.config.cjs | 是           |
| package.json       | 是           |
| package-lock.json  | 是           |
| .gitignore         | 是           |
| README.md          | 是           |
| node_modules       | 否           |
| dist               | 通常否       |
| 私密环境变量       | 否           |

## 3. 初始化 Git

```
git init

git add .

git commit -m "Initialize webpack project"
```

## 4. 换电脑恢复项目

克隆仓库后：

```
npm ci
```

启动：

```
npm run dev
```

生产打包：

```
npm run build
```

`npm ci` 根据 package-lock.json 安装锁定版本的依赖，适合自动化构建和恢复项目。

# 二十一、生产打包与项目部署

## 1. 开发环境

```
npm run dev
```

主要提供：

- Webpack Dev Server。
- 自动编译。
- 热更新。
- 接口代理。
- 本地调试。

## 2. 生产打包

```
npm run build
```

生成：

```
dist/
├── login/
│   └── index.html
│
├── content/
│   └── index.html
│
├── publish/
│   └── index.html
│
├── js/
│   ├── runtime.xxxxxxxx.js
│   ├── vendors.xxxxxxxx.js
│   ├── login.xxxxxxxx.js
│   ├── content.xxxxxxxx.js
│   └── publish.xxxxxxxx.js
│
├── css/
│   ├── login.xxxxxxxx.css
│   ├── content.xxxxxxxx.css
│   └── publish.xxxxxxxx.css
│
└── assets/
```

实际生成的文件名称和数量以构建结果为准。

## 3. 本地预览生产产物

安装或临时运行静态服务器：

```
npx http-server dist -p 4173
```

访问：

```
http://localhost:4173
```

静态服务器只提供前端文件，Webpack 开发代理不会随 dist 一起部署。

## 4. Nginx 部署

Nginx 可以提供前端静态资源，同时将 API 请求转发到后端服务器。

示例：

```
server {

    listen 80;

    server_name localhost;

    root /var/www/webpack-project;

    index index.html;

    location = / {
        return 302 /login/index.html;
    }

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {

        proxy_pass http://127.0.0.1:8080/;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For
            $proxy_add_x_forwarded_for;

    }

}
```

部署流程：

```
用户浏览器
     ↓
    Nginx
     │
     ├── 页面请求
     │      ↓
     │    dist 静态文件
     │
     └── API 请求
            ↓
         后端服务器
            ↓
          数据库
```

正式公网部署还需要配置域名、HTTPS、防火墙、后端服务和安全措施。

## 5. 开发环境与生产环境对比

| 开发环境           | 生产环境             |
| ------------------ | -------------------- |
| Webpack Dev Server | Nginx 或静态网站托管 |
| src 源代码         | dist 构建产物        |
| 自动编译           | 提前完成构建         |
| 开发代理           | 生产反向代理或 CORS  |
| 本地访问           | 用户访问             |
| npm run dev        | npm run build 后部署 |

# 二十二、Webpack 与 Vite 对比

| 对比      | Webpack                    | Vite                            |
| --------- | -------------------------- | ------------------------------- |
| 本质      | 模块打包与构建工具         | 前端开发与构建工具              |
| 开发阶段  | 基于模块构建并提供开发服务 | 利用原生 ES Module 按需提供模块 |
| 生产构建  | Webpack 构建体系           | 使用生产构建工具链              |
| 配置      | 相对详细                   | 通常更加简洁                    |
| CSS 处理  | 经常手动配置 Loader        | 常见 CSS 功能内置支持           |
| HTML 处理 | 通常使用 HtmlWebpackPlugin | HTML 是项目入口的一部分         |
| Vue 支持  | vue-loader                 | Vue 官方 Vite 插件              |
| 路径别名  | resolve.alias              | resolve.alias                   |
| 开发代理  | devServer.proxy            | server.proxy                    |

# 二十三、Webpack 常用命令汇总

| 命令                             | 作用               |
| -------------------------------- | ------------------ |
| `node -v`                        | 查看 Node.js 版本  |
| `npm -v`                         | 查看 npm 版本      |
| `npm init -y`                    | 初始化项目         |
| `npm i axios`                    | 安装业务依赖       |
| `npm i -D webpack`               | 安装开发依赖       |
| `npm uninstall axios`            | 卸载依赖           |
| `npm ls --depth=0`               | 查看直接依赖       |
| `npm install`                    | 安装项目依赖       |
| `npm ci`                         | 根据锁文件安装依赖 |
| `npx webpack -v`                 | 查看 Webpack 版本  |
| `npx webpack`                    | 执行打包           |
| `npx webpack --mode development` | 开发模式打包       |
| `npx webpack --mode production`  | 生产模式打包       |
| `npx webpack serve`              | 启动开发服务器     |
| `npm run dev`                    | 启动项目开发环境   |
| `npm run build`                  | 生产打包           |

# 二十四、Webpack 独立开发流程

| 顺序 | 开发任务         | 使用知识             |
| ---- | ---------------- | -------------------- |
| 1    | 创建项目目录     | mkdir、cd            |
| 2    | 初始化项目       | npm init             |
| 3    | 安装构建工具     | Webpack、Webpack CLI |
| 4    | 创建源代码目录   | src、public          |
| 5    | 配置入口与出口   | Entry、Output        |
| 6    | 编写 HTML 页面   | HtmlWebpackPlugin    |
| 7    | 编写 CSS 样式    | CSS Loader           |
| 8    | 编写 JavaScript  | ES6 模块化           |
| 9    | 处理图片字体     | Asset Modules        |
| 10   | 启动开发服务器   | DevServer、HMR       |
| 11   | 封装公共工具     | utils                |
| 12   | 封装网络请求     | Axios、拦截器        |
| 13   | 封装业务接口     | api                  |
| 14   | 联调后端         | HTTP、Proxy          |
| 15   | 完成业务页面     | DOM、事件、Promise   |
| 16   | 管理用户登录状态 | Token、localStorage  |
| 17   | 区分开发生产环境 | Mode                 |
| 18   | 提高开发效率     | Alias、Source Map    |
| 19   | 优化样式资源     | CSS 提取、压缩       |
| 20   | 优化 JS 资源     | Tree Shaking         |
| 21   | 按需加载         | 动态 import          |
| 22   | 提取公共依赖     | splitChunks          |
| 23   | 管理资源缓存     | contenthash          |
| 24   | 管理项目版本     | Git、GitHub          |
| 25   | 生产环境打包     | npm run build        |
| 26   | 测试构建产物     | 静态服务器           |
| 27   | 部署上线         | Nginx、反向代理      |

# 二十五、前端工程化知识体系

```
前端工程化
│
├── 项目管理
│   ├── Node.js
│   ├── npm
│   ├── package.json
│   ├── package-lock.json
│   └── Git
│
├── 模块化开发
│   ├── ES Module
│   ├── CommonJS
│   ├── import
│   ├── export
│   ├── 工具模块
│   └── 接口模块
│
├── Webpack 构建
│   ├── Entry
│   ├── Output
│   ├── Loader
│   ├── Plugin
│   ├── Mode
│   └── Resolve
│
├── 资源处理
│   ├── HTML
│   ├── CSS
│   ├── Less
│   ├── 图片
│   ├── 字体
│   └── Asset Modules
│
├── 开发环境
│   ├── DevServer
│   ├── HMR
│   ├── Source Map
│   ├── Alias
│   └── Proxy
│
├── 业务开发
│   ├── HTML、CSS、JavaScript
│   ├── Axios
│   ├── Promise
│   ├── HTTP
│   ├── JSON
│   └── Token
│
├── 生产环境优化
│   ├── CSS 提取
│   ├── CSS 压缩
│   ├── JS 压缩
│   ├── Content Hash
│   ├── Tree Shaking
│   ├── Dynamic Import
│   ├── SplitChunks
│   └── CDN
│
└── 项目交付
    ├── Build
    ├── Dist
    ├── Nginx
    └── 部署上线
```

# 二十六、前端技术体系

| 技术方向     | 学习内容             |
| ------------ | -------------------- |
| 前端基础     | HTML、CSS            |
| JavaScript   | JavaScript、ES6      |
| 类型系统     | TypeScript           |
| 网络请求     | Ajax、Axios、HTTP    |
| 异步编程     | Promise、async/await |
| 运行环境     | Node.js              |
| 包管理       | npm                  |
| 后端接口基础 | Express              |
| 版本管理     | Git、GitHub          |
| 工程化       | Webpack              |
| 工程化       | Vite                 |
| 前端框架     | Vue 2、Vue 3         |
| 路由管理     | Vue Router           |
| 状态管理     | Vuex、Pinia          |
| 自动化测试   | Jest、Vitest、E2E    |
| 项目实战     | 企业级前端管理系统   |