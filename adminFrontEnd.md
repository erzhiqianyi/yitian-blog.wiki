# 博客管理后台前端项目
博客前后端分离,前端用 ```vue``` ,ui组件使用 ```Ant Design of Vue``` 。其他ui组件还有 [element](https://element.eleme.io/#/zh-CN/component/layout)、[iView](https://www.iviewui.com/docs/introduce)、[BootstrapVue](https://bootstrap-vue.js.org/) 等。
- [vue文档](https://vuejs.org/)
- [ant-design-vue文档](https://vue.ant.design/docs/vue/getting-started/)

## 创建vue项目 
使用vue cli3创建vue项目。如果还没有安装vue cli3 ,先安装vue cli3。
```
npm install -g @vue/cli
```
查看安装版本。
```
vue --version
```
新建项目
```
vue create yitian-admin
```
使用默认配置创建项目。创建项目需要一点时间，如果比较慢，可以使用 [cnpm](https://npm.taobao.org/)

项目目录结构
```
blog-vue
├─ node_modules 安装的依赖包
├─ public 存放静态资源，该目录下的静态资源会被复制到输出目录中（默认输出目录为dist）,不经过 webpack。需要通过绝对路径来引用它们。
│  ├─ favicon.ico 浏览器首段图标 
│  └─ index.html index 文件
├─ src 代码
│  ├─ assets 静态资源，如图片、图标、字体等
│       └─ logo.png
│  ├─ components  公共组件
│       └─ HelloWorld.vue
│  ├─ App.vue 路由组件的顶层路由
│  ├─ main.js vue入口文件
├─ babel.config.js  babel配置
├─ package-lock.json 锁定安装时的包的版本号,保证依赖一致
├─ package.json 定义项目所需要的各种模块，以及项目的配置信息，npm install下载所需的模块
```
初始项目依赖较少，package.json的dependencies为所需依赖。

```js
{
  "name": "blog-vue",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "serve": "vue-cli-service serve",
    "build": "vue-cli-service build",
    "lint": "vue-cli-service lint"
  },
  "dependencies": {
    "core-js": "^2.6.5",
    "vue": "^2.6.10"
  },
  "devDependencies": {
    "@vue/cli-plugin-babel": "^3.9.0",
    "@vue/cli-plugin-eslint": "^3.9.0",
    "@vue/cli-service": "^3.9.0",
    "babel-eslint": "^10.0.1",
    "eslint": "^5.16.0",
    "eslint-plugin-vue": "^5.0.0",
    "vue-template-compiler": "^2.6.10"
  },
  "eslintConfig": {
    "root": true,
    "env": {
      "node": true
    },
    "extends": [
      "plugin:vue/essential",
      "eslint:recommended"
    ],
    "rules": {},
    "parserOptions": {
      "parser": "babel-eslint"
    }
  },
  "postcss": {
    "plugins": {
      "autoprefixer": {}
    }
  },
  "browserslist": [
    "> 1%",
    "last 2 versions"
  ]
}
```
依赖只有[core-js](https://github.com/zloirock/core-js)和[vue](https://cn.vuejs.org/index.html)。

package.json中有```dependencies```和```devDependencies```两个属性， ```devDependencies```是开发中需要用到的依赖，比如```eslint```,用来检查代码质量，减少bug。


## 使用 ant-design-vue 
安装 ant-design-vue 
```
npm i --save ant-design-vue
```
安装成功后，会提示安装信息
```
+ ant-design-vue@1.4.0
added 35 packages in 15.528s
```
查看 ```dependencies```,多了 ```ant-dedesign``` 
```json
{
  "dependencies": {
    "ant-design-vue": "^1.4.0",
    "core-js": "^2.6.5",
    "vue": "^2.6.10"
  }
}
```

引入 ```ant-design-vue```
在 ```src``` 目录下新建 ```plugins``` 目录，新建```ant_degisn.js```

```js
import Vue from 'vue'
import Antd from 'ant-design-vue';
import 'ant-design-vue/dist/antd.css';

//全局注入Antd插件，作为全局组件，不需要在每个组件文件中都import Antd
Vue.use(Antd)
```
在 ```main.js``` 中引入插件
```js
import Vue from 'vue'
import App from './App.vue'
//引入ant_design插件
import './plugins/ant_design.js'

Vue.config.productionTip = false

new Vue({
  render: h => h(App),
}).$mount('#app')
```
也可以使用 [vue-cli-plugin-ant-design](https://github.com/vueComponent/vue-cli-plugin-ant-design) 代替 ```npm i --save ant-design-vue```和后续步骤，执行
```
vue add ant-design
```
效果和手动添加效果一样,优先使用插件安装,减少不必要的工作。

插件修改 ```App.vue``` 内容
```js
<template>
    <a-locale-provider :locale="zh_CN">
        <div id="app">
            <img src="./assets/logo.png">
            <div>
                <p>
                    If Ant-Design-Vue is successfully added to this project, you'll see an
                    <code v-text="'<a-button>'"></code>
                    <code v-text="'<a-pagination>'"></code>
                    below
                </p>
                <a-button type="primary">Primary</a-button>
                <a-pagination size="small" :total="50" showSizeChanger showQuickJumper />
            </div>
            <HelloWorld msg="Welcome to Your Vue.js App"/>
        </div>
    </a-locale-provider>
</template>

<script>
    import zh_CN from 'ant-design-vue/lib/locale-provider/zh_CN'
    import HelloWorld from './components/HelloWorld.vue'

    export default {
        name: 'app',
        data() {
            return {
                zh_CN,
            }
        },
        components: {
            HelloWorld
        }
    }
</script>

<style>
    #app {
        font-family: 'Avenir', Helvetica, Arial, sans-serif;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
        text-align: center;
        color: #2c3e50;
        margin-top: 60px;
    }
</style>
```
运行项目，查看插件是否安装成功
```
npm run serve
```

安装成功提示

```js
 DONE  Compiled successfully in 6837ms                                                                          22:29:12


  App running at:
  - Local:   http://localhost:8080/
  - Network: http://192.168.0.176:8080/

  Note that the development build is not optimized.
  To create a production build, run npm run build.
```

## 项目布局
项目布局采用顶部导航，一级导航高度 64px，二级导航 48px。效果类似下图,顶部导航栏还可以添加下拉菜单。
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/layout.png?raw=true)

使用 [Menu 导航菜单实现顶部导航](https://vue.ant.design/components/menu-cn/) 。



