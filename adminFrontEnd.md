# 博客管理后台前端项目

博客前后端分离,前端用 ```vue``` ,ui组件使用 ```Ant Design of Vue``` 。其他ui组件还有 [element](https://element.eleme.io/#/zh-CN/component/layout)、[iView](https://www.iviewui.com/docs/introduce)、[BootstrapVue](https://bootstrap-vue.js.org/) 等。
- [vue文档](https://vuejs.org/)
- [ant-design-vue文档](https://vue.ant.design/docs/vue/getting-started/)


## 目录
- [创建vue项目](#创建vue项目 )
- [使用ant-design-vue](#使用ant-design-vue)
- [网站基本布局](#网站基本布局)
- [vue组件结构](#vue组件结构)
- [国际化](#国际化)
    - [安装i18n](#安装i18n)
    - [使用i18n](#使用i18n)
    - [ant-design-vue国际化注意事项](#ant-design-vue国际化注意事项)
- [数据绑定基础](#数据绑定基础)
- [监听属性基础](#监听属性基础)
- [事件处理基础](#事件处理基础)
- [路由基础](#路由基础)
    - [安装vue-router](#安装vue-router)
    - [注册vue-router](#注册vue-router)
    - [使用router](#[使用router)
    - [router-view](#router-view)
- [处理导航菜单](#处理导航菜单)
- [实现注册注册页面](#实现注册注册页面)
    - [页面实现](#页面实现)
    - [参数校验](#参数校验)
    - [自定义校验规则](#自定义校验规则)
    - [按钮状态处理](#按钮状态处理)
    - [倒计时按钮](#倒计时按钮)
    - [弹窗提示](#弹窗提示)
    - [发起网络请求](#发起网络请求)
- [封装axios](#封装axios)
    - [axios配置](#axios配置)
    - [请求拦截器](#请求拦截器)
    - [返回结果拦截器](#返回结果拦截器)
    - [使用api](#使用api)
    - [错误提示](#错误提示)
    - [代理设置](#代理设置)
- [mock数据](#mock数据)
- [系统初始化](#系统初始化)
    - [检查是否初始化](#检查是否初始化)
    - [上一步一步处理](#上一步一步处理)
    - [完成初始化](#完成初始化)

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


## 使用ant-design-vue 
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

## 网站基本布局
项目布局采用顶部导航，一级导航高度 64px，二级导航 48px。效果类似下图,顶部导航栏可以添加下拉菜单。
效果如
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/new_layout.PNG?raw=true)

用到的组件有
- [layout 布局](https://vue.ant.design/components/layout-cn/) 
  协助进行页面级整体布局
- [menu 导航菜单](https://vue.ant.design/components/menu-cn/)
  为页面和功能提供导航的菜单列表。
- [Breadcrumb 面包屑](https://vue.ant.design/components/breadcrumb-cn/)
  显示当前页面在系统层级结构中的位置，并能向上返回。
- [Card 卡片](https://vue.ant.design/components/card-cn/)
  通用卡片容器
- [Form 表单](https://vue.ant.design/components/form-cn/)
  具有数据收集、校验和提交功能的表单，包含复选框、单选框、输入框、下拉选择框等元素。
- [Grid 栅格](https://vue.ant.design/components/grid-cn/)
  24 栅格系统。
- [Button 按钮](https://vue.ant.design/components/button-cn/)
  按钮用于开始一个即时操作。
- [Table 表格](https://vue.ant.design/components/table-cn/)
  展示行列数据。

在```src```新建 ```layout```目录,用来存放布局文件,新建 ```views```目录,存放view组件。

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
│  ├─ layout  布局组件
│       └─ BasicLayout.vue 基本布局
│  ├─ views  view组件
│       ├─ article  文章
│             └─ ArticleList.vue 文章列表组件
│  ├─ App.vue 路由组件的顶层路由
│  ├─ main.js vue入口文件
├─ babel.config.js  babel配置
├─ package-lock.json 锁定安装时的包的版本号,保证依赖一致
├─ package.json 定义项目所需要的各种模块，以及项目的配置信息，npm install下载所需的模块
```

BasicLayout.vue 代码如下
```js
<template>
       <a-layout id="components-layout-demo-top" class="layout">
        <a-layout-header>
            <a-menu theme="dark" mode="horizontal" :defaultSelectedKeys="['article']" :style="{ lineHeight: '64px' }">
                <a-sub-menu key="center">
                    <span slot="title"><a-icon type="user"/><span>个人中心</span></span>
                    <a-menu-item key="setting">个人资料</a-menu-item>
                    <a-menu-item key="logout">退出</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="dashboard">
                    <a-icon type="dashboard"/>
                    首页
                </a-menu-item>

                <a-sub-menu key="article">
                    <span slot="title"><a-icon type="edit"/><span>文章</span></span>
                    <a-menu-item key="article">所有文章</a-menu-item>
                    <a-menu-item key="article/post">写文章</a-menu-item>
                    <a-menu-item key="category">分类</a-menu-item>
                    <a-menu-item key="tag">标签</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="comment">
                    <a-icon type="appstore"/>
                    评论
                </a-menu-item>

                <a-menu-item key="notification">
                    <a-icon type="notification"/>
                    通知
                </a-menu-item>

                <a-menu-item key="user">
                    <a-icon type="team"/>
                    用户
                </a-menu-item>


                <a-sub-menu key="system">
                    <span slot="title"><a-icon type="setting"/><span>系统</span></span>
                    <a-menu-item key="setting">博客设置</a-menu-item>
                    <a-menu-item key="tools">小工具</a-menu-item>
                    <a-menu-item key="about">关于</a-menu-item>
                </a-sub-menu>


            </a-menu>
        </a-layout-header>
        <a-layout-content style="padding: 0 50px">
            <a-breadcrumb style="margin: 16px 0">
                <a-breadcrumb-item>首页</a-breadcrumb-item>
                <a-breadcrumb-item>文章</a-breadcrumb-item>
                <a-breadcrumb-item>写文章</a-breadcrumb-item>
            </a-breadcrumb>
            <div :style="{ background: '#fff', padding: '24px', minHeight: '1000px' }">
                <ArticleList/>
            </div>
        </a-layout-content>
        <a-layout-footer style="text-align: center ">
            一天 ©2019 Created by 一天
        </a-layout-footer>
    </a-layout>
</template>
<script>
    import ArticleList from '@/views/article/ArticleList'
    export default {
        name: "BasicLayout",
        components: {ArticleList},
        data() {
            return {
                current: ['dashboard'],
            };
        },
    };
</script>

<style>

    #app .ant-layout-header {
    }

    #app .ant-menu {
        height: 100%;
    }

    #app .ant-menu-submenu {
        height: 100%;
        padding: 15px
    }

    #app .ant-menu-item {
        height: 100%;
        padding: 15px
    }


    #app .ant-layout-footer {
        color: #fff;
    }

    #app .ant-layout-footer {
        line-height: 1.5;
    }

</style>
```

ArticleList.vue 代码如下
```js
<template>
    <div>
        <a-card :bordered="false" :bodyStyle="{ padding: '16px' }">
            <div>
                <a-form layout="inline">
                    <a-row :gutter="48">
                        <a-col :md="6" :sm="24">
                            <a-form-item label="关键词">
                                <a-input v-model="queryParam.keyword"/>
                            </a-form-item>
                        </a-col>
                        <a-col :md="6" :sm="24">
                            <a-form-item label="文章状态">
                                <a-select v-model="queryParam.status" placeholder="请选择文章状态">
                                    <a-select-option value="draft">草稿</a-select-option>
                                    <a-select-option value="publish">已发布</a-select-option>
                                    <a-select-option value="private">私密</a-select-option>
                                    <a-select-option value="trash">回收站</a-select-option>
                                </a-select>
                            </a-form-item>
                        </a-col>
                        <a-col :md="6" :sm="24">
                            <a-form-item label="分类目录">
                                <a-select v-model="queryParam.categoryId" placeholder="请选择分类">
                                    <a-select-option value="Test">测试</a-select-option>
                                    <a-select-option value="Code">编程</a-select-option>
                                </a-select>
                            </a-form-item>
                        </a-col>

                        <a-col :md="6" :sm="24"><span class="table-page-search-submitButtons">
                            <a-button type="primary">查询</a-button>
                            <a-button style="margin-left: 8px;">重置</a-button>
                        </span>
                        </a-col>
                    </a-row>
                </a-form>
            </div>

            <div style="margin-top: 20px">
                <a-button type="primary" icon="plus">写文章
                </a-button>
            </div>

            <div style="margin: 30px ;text-align: center">
                <a-table :columns="columns" :dataSource="data" :bordered="true" :pagination="{pageSize: 10}">
                    <span slot="tags" slot-scope="tags">
                        <a-tag v-for="tag in tags"
                               :color="tag==='loser' ? 'volcano' : (tag.length > 5 ? 'geekblue' : 'green')" :key="tag">
                            {{tag.toUpperCase()}}
                        </a-tag>
                    </span>
                    <span slot="action">
                        <a href="javascript:;">编辑</a>
                        <a-divider type="vertical"/>
                        <a href="javascript:;">删除</a>
                    </span>
                </a-table>
            </div>
        </a-card>

    </div>

</template>

<script>
    const columns = [
        {
            title: '标题',
            dataIndex: 'title',
            key: 'title',
        },
        {
            title: '状态',
            dataIndex: 'status',
            key: 'status',
        },
        {
            title: '分类',
            dataIndex: 'category',
            key: 'category',
        },

        {
            title: '标签',
            key: 'tags',
            dataIndex: 'tags',
            scopedSlots: {customRender: 'tags'},
        },
        {
            title: '访问',
            dataIndex: 'hit',
            key: 'hit',
        },
        {
            title: '评论',
            dataIndex: 'comment',
            key: 'comment',
        },

        {
            title: '操作',
            key: 'action',
            scopedSlots: {customRender: 'action'},
        },
    ];

    const data = [
        {
            key: '1',
            title: 'Hello 一天',
            status: '草稿',
            category: '编程',
            hit: 1,
            comment: 1,
            tags: ['博客', '测试'],
        }
       
    ];
    export default {
        name: "ArticleList",
        data() {
            return {
                queryParam: {
                    page: 0,
                    size: 10,
                    sort: null,
                    keyword: null,
                    categoryId: null,
                    status: null
                },
                data,
                columns,
            }
        }
    }
</script>

<style scoped>

</style>
```

App.vue 代码
```js
<template>
    <BasicLayout/>
</template>
<style>

</style>

<script>
    import zh_CN from 'ant-design-vue/lib/locale-provider/zh_CN'
    import BasicLayout from '@/layout/BasicLayout'
    export default {
        name: 'app',
        components: {BasicLayout},
        data() {
            return {
                zh_CN,
            }
        },

    }
</script>

<style>
    #app {
        font-family: 'Avenir', Helvetica, Arial, sans-serif;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
        color: #2c3e50;
    }


</style>
```
暂时只实现基础布局。

## vue组件结构
从上面的代码可以看出vue组件分为三块,详情参见
[vue 组件细则](https://vue-loader-v14.vuejs.org/zh-cn/start/spec.html)
```js
//组件 一个tempalte只能有一个根div组件
<template>

<template>
    
//脚本
<script>
    export default {
        name: "Register"
    }
</script>

//样式
<style scoped>

</style>
```
一个vue组件包含三种类型的顶级语言块，```<template>```、```<script>```和```<style>```,还可以自定义。
- template
  - 默认语言：html。
  - 每个 .vue 文件最多包含一个```<template>```块。
  - 内容将被提取为字符串，将编译并用作 Vue 组件的 template 选项。
- script
  - 默认语言：js (在检测到 babel-loader 或 buble-loader 配置时自动支持ES2015)。
  - 每个 .vue 文件最多包含一个```<script>```块。
    该脚本在类 CommonJS 环境中执行 (就像通过 webpack 打包的正常 js 模块)，这意味着你可以 require() 其它依赖。在 ES2015 支持下，你也可以使用 import 和 export 语法。
  - 脚本必须导出 Vue.js 组件对象。也可以导出由 Vue.extend() 创建的扩展对象，但是普通对象是更好的选择。
- style
  - 默认语言：css。
  - 一个 .vue 文件可以包含多个```<style>```标签。
  - ```<style>``` 标签可以有 scoped 或者 module 属性 (查看 CSS 作用域和 CSS Modules) 以帮助你将样式封装到当前组件。具有不同封装模式的多个```<style>```标签可以在同一个组件中混合使用。
  - 默认情况下，将会使用 style-loader 提取内容，并通过```<style>``` 标签动态加入文档的```<head>``` 中，也可以配置 webpack 将所有 styles 提取到单个 CSS 文件中。

## 国际化
为什么要先说国际化？使用 ```vue-cli-plugin-ant-design``` 插件创建的初始项目，会在最外层包裹一个 ```<a-locale-provider>``` 标签，用于国际化。可能大部分项目用不到国际化，但是我觉得还是可以采用国际化的方式，将汉字从代码从提取出来，放在一个地方，便于管理。当然，不提取出来，写在代码里也有其优势，比如说方便检索，直接检索相应关键字就可以定位到代码。

国际化包括ui组件国际化和业务显示国际化。ui组件我们用的是 ```vue-ant-design```,它已经提供了相应国际化功能。业务显示使用 [vue-i18n](https://github.com/kazupon/vue-i18n) 进行国际化
### 安装i18n
使用```vue cli3```安装```i18n```,[其他安装方式](https://kazupon.github.io/vue-i18n/installation.html#compatibility-note)

```
vue add i18n
```
使用默认配置安装,添加国际化相关文件，安装成功提示
```
added 1 package in 6.573s
⚓  Running completion hooks...

✔  Successfully invoked generator for plugin: vue-cli-plugin-i18n
   The following files have been updated / added:

     .env
     src/components/HelloI18n.vue
     src/i18n.js
     src/locales/zh.json
     vue.config.js
     package-lock.json
     package.json
     src/main.js

   You should review these changes with git diff and commit them.
```


将 ```i18n.js``` 移到 ```locales``` 目录下，方便统一管理, 并改为 ```index.js```,代码如下

```js
import Vue from 'vue'
import VueI18n from 'vue-i18n'
import enLocale from './en'
import zhLocale from './zh'


//全局注入VueI18插件
Vue.use(VueI18n)

//配置语言
const messages = {
    en: {
        ...enLocale,
    },
    zh: {
        ...zhLocale,
    },
}

const i18n = new VueI18n({
    // set locale
    // options: en | zh
    locale: getLanguage(),
    // set locale messages
    messages
})


export function getLanguage() {
    return process.env.VUE_APP_I18N_LOCALE || 'zh'  //从配置中读取当前语言环境,如果没有配置，默认使用zh
}

export default i18n
```

在```locales```添加 ```en.json```,存放英文配置,```zh.json``` 为中文配置。

### 使用i18n
在```script```标签中中使用 ```$t('VALUE')``` 来提取相应语言,如果出现
``` js
 '$t' is not defined 
```
问题，尝试将
```js
$t('VALUE')
``` 
替换成
```js

this.i18n.t('VALUE')
```
或者直接引入 i18n ,使用
```
i18n.t('VALUE')
```

在```template```中要用{{}}将值包装起来。
``` js
<p> {{$t('message')}}</p>
```
在其他js文件中，引入 ```i18n``` ,并用 ```i18n.t() ```来取值
``` js
i18n.t('VALUE')
```

将 ```BasicLayou.vue``` 中的中文国际化。
```java
<template>
       <a-layout id="components-layout-demo-top" class="layout">
        <a-layout-header>
            <a-menu theme="dark" mode="horizontal" :defaultSelectedKeys="['article']" :style="{ lineHeight: '64px' }">
                <a-sub-menu key="center">
                    <span slot="title"><a-icon type="user"/><span>{{$t('menu.user_center')}}</span></span>
                    <a-menu-item key="setting">{{$t('menu.user_profile')}}</a-menu-item>
                    <a-menu-item key="logout">{{$t('menu.logout')}}</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="dashboard">
                    <a-icon type="dashboard"/>
                    {{$t('menu.index')}}
                </a-menu-item>

                <a-sub-menu key="article">
                    <span slot="title"><a-icon type="edit"/><span>{{$t('menu.article')}}</span></span>
                    <a-menu-item key="article">{{$t('menu.articleList')}}</a-menu-item>
                    <a-menu-item key="article/post">{{$t('menu.article_post')}}</a-menu-item>
                    <a-menu-item key="category">{{$t('menu.category')}}</a-menu-item>
                    <a-menu-item key="tag">{{$t('menu.tag')}}</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="comment">
                    <a-icon type="appstore"/>
                    {{$t('menu.comment')}}
                </a-menu-item>

                <a-menu-item key="notification">
                    <a-icon type="notification"/>
                    {{$t('menu.notification')}}
                </a-menu-item>

                <a-menu-item key="user">
                    <a-icon type="team"/>
                    {{$t('menu.user')}}
                </a-menu-item>


                <a-sub-menu key="system">
                    <span slot="title"><a-icon type="setting"/><span>{{$t('menu.system')}}</span></span>
                    <a-menu-item key="setting">{{$t('menu.setting')}}</a-menu-item>
                    <a-menu-item key="tools">{{$t('menu.tools')}}</a-menu-item>
                    <a-menu-item key="about">{{$t('menu.about')}}</a-menu-item>
                </a-sub-menu>


            </a-menu>
        </a-layout-header>
        <a-layout-content style="padding: 0 50px">
            <a-breadcrumb style="margin: 16px 0">
                <a-breadcrumb-item>{{$t('menu.index')}}</a-breadcrumb-item>
                <a-breadcrumb-item>{{$t('menu.article')}}</a-breadcrumb-item>
                <a-breadcrumb-item>{{$t('menu.article_post')}}</a-breadcrumb-item>
            </a-breadcrumb>
            <div :style="{ background: '#fff', padding: '24px', minHeight: '1000px' }">
                <ArticleList/>
            </div>
        </a-layout-content>
        <a-layout-footer style="text-align: center ">
            一天 ©2019 Created by 一天
        </a-layout-footer>
    </a-layout>
</template>
```

```zh.json```
```js
{
  "message": "你好 i18n !!",
  "menu": {
    "user_center": "个人中心",
    "user_profile" :"个人资料",
    "logout": "退出",
    "index" : "首页",
    "article" : "文章",
    "articleList" : "所有文章",
    "article_post": "写文章",
    "category" : "分类",
    "tag" : "标签",
    "comment" : "评论",
    "notification" : "通知",
    "user" : "用户",
    "system": "系统",
    "setting": "博客设置",
    "tools": "工具",
    "about": "关于"
  }
}
```
```en.json```
```js
{
  "message": "Hello i18n !!",
  "menu": {
    "user_center": "user center",
    "user_profile" :"profile",
    "logout": "logout",
    "index" : "index",
    "article" : "article",
    "articleList" : "articles",
    "article_post": "post article",
    "category" : "category",
    "tag" : "tag",
    "comment" : "comment",
    "notification" : "notification",
    "user" : "user",
    "system": "system",
    "setting": "setting",
    "tools": "tools",
    "about": "about"
  }
}
````
```.env``` 修改语言环境
```js
VUE_APP_I18N_LOCALE=zh
VUE_APP_I18N_FALLBACK_LOCALE=zh
```
切换到英文环境，效果如下
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/en_preview.PNG?raw=true)

### ant-design-vue国际化注意事项
ant-desin-vue 标签等国际化时，要用 ```:lable='$t("value")'```,如果直接用 ```:lable='$t("value")'```,则无法解析。

```js
<a-form-item :label='$t("article.keyword")' >
    <a-input v-model="queryParam.keyword"/>
</a-form-item>
 
```

### 数据绑定基础
vue 采用双向数据绑定,修改数据模型后，视图会产生“响应”，
> Vue.js 的模板是基于 DOM 实现的。这意味着所有的 Vue.js 模板都是可解析的有效的 HTML，且通过一些特殊的特性做了增强。Vue 模板因而从根本上不同于基于字符串的模板，请记住这点。

[数据绑定语法](https://v1-cn.vuejs.org/guide/syntax.html)

参考 [Markdown Editor Example](https://vuejs.org/v2/examples/)实现一个简单的写文章功能，后续会使用其他 markdown 编辑器。

新建 ```ArticleEditor.vue``` ，作为文章编辑器。
使用 [Marked](https://github.com/markedjs/marked) 渲染 ```markdwon```, 先安装 ```marked```。
 
 ```js
 npm install -S marked
 ```

```js
<template>
    <div>
        <div>
            <a-form-item>
                <a-input v-model="title" :placeholder='$t("article.hint_input_title")'/>
            </a-form-item>
            <div style="margin-top: 20px">
                <a-button type="primary">{{$t('article.post_article')}}
                </a-button>
            </div>
        </div>
        <div id="editor">
            <textarea v-model="input"/>
            <div v-html="compiledMarkdown"></div>
        </div>

    </div>
</template>

<script>
    import marked from 'marked';

    export default {
        name: "ArticleEditor",
        data() {
            return {
                title: '',
                input: '# hello'
            }
        },
        computed: {
            compiledMarkdown: function () {
                return marked(this.input, {sanitize: true})
            }
        }
    }
</script>

```
绑定的数据有
```js
dat(){
    return {
        title: '',
        input: '# hello'
    }
}

 
```
在 ```template``` 中,使用 ```v-model```来绑定data 
如
```js
<textarea v-model="input"/>
```

或者使用 “Mustache” 语法（双大括号）
```js
<span>Message: {{ msg }}</span>
```
在方法中使用时要用 ```this.*```来取相应的数据。


### 监听属性基础
实时预览 ```markdown``` 需要监听编辑框输入，然后渲染 ```markdown```, 在 ```vue``` 中，可以通过[侦听属性](https://cn.vuejs.org/v2/guide/computed.html)来监控输入数据。 

在 ```computed``` 中添加计算属性的方法，如
```js
computed: {
    compiledMarkdown: function () {
        return marked(this.input, {sanitize: true})
        }
    }
 
```
```input``` 变化后，预览也会更新。


### 事件处理基础
[事件处理](https://cn.vuejs.org/v2/guide/events.html)

> 可以用 v-on 指令监听 DOM 事件，并在触发时运行一些 JavaScript 代码。

比如"发表"按钮，点击后，应该发表文章。
使用 ```@click``` 监听点击事件，点击发布按钮后，发布文章。
```js
 <a-button type="primary" @click="postArticle">{{$t('article.post_article')}}
                </a-button>
```
在 ```methods``` 中添加相应的处理方法
```js
methods: {
    postArticle(){
        alert("post success")
    }
} 
```
### 路由基础

现在已经有两个组件，文章列表组件和编辑文章组件，如果把组件都放在 ```BasicLayout``` 的 ```a-layout-content```中，会很奇怪，一个页面同时出现列表和编辑功能。应该按需加载，需要显示的组件才加载,而不是一次显示所有被组件。可以使用“路由”来实现按需加载，需要显示哪个组件，就通过路由跳转到那个组件。

>对于大多数单页面应用，都推荐使用官方支持的 [vue-router](https://github.com/vuejs/vue-router) 库。更多细节可以移步 [vue-router 文档](https://router.vuejs.org/)。

#### 安装vue-router
使用npm安装vue-router。
```
npm install --save vue-router
```
#### 注册vue-router
在src目录下添加```router```文件夹，存放路由配置。
```
blog
├─ src 代码
│  ├─ router 路由组件
│       └─ index.js 路由配置
```

index.js 
```js
import Vue from 'vue'
import Router from 'vue-router'

//引入组件
import ArticleList from '@/views/article/ArticleList'
import ArticleEditor from '@/views/article/ArticleEditor'

//使用Router
Vue.use(Router)

//将组件 (components) 映射到路由
export default new Router({
    routes: [
        //根路径,默认到文章页面
        {
            path: '/',
            name: 'Home',
            component: ArticleList
        },
        //文章列表路由
        {
            path: '/article', //路由路径
            name: 'ArticleList', //路由名字
            component: ArticleList //映射组件
        }  ,
        //发表文章路由
        {
            path: '/article/edit', //路由路径
            name: 'ArticleEditor', //路由名字
            component: ArticleEditor //映射组件
        }
    ]
})
```

在main.js中注册router组件
```js
import Vue from 'vue'
import App from './App.vue'
import './plugins/ant-esign-vue.js'
import i18n from './locales'
import router from "./router"
Vue.config.productionTip = false
new Vue({
  i18n,
  router,
  render: h => h(App)
}).$mount('#app')
```
在 ```BasicLayout```的 ```content``` 添加 ``` <router-view/>``` , 在 ```content``` 渲染组件,页面基本布局保持不变。
```js
<template>
    <a-layout id="components-layout-demo-top" class="layout">
        <a-layout-header>
            <a-menu theme="dark" mode="horizontal" :defaultSelectedKeys="['article']" :style="{ lineHeight: '64px' }">
                <a-sub-menu key="center">
                    <span slot="title"><a-icon type="user"/><span>{{$t('menu.user_center')}}</span></span>
                    <a-menu-item key="setting">{{$t('menu.user_profile')}}</a-menu-item>
                    <a-menu-item key="logout">{{$t('menu.logout')}}</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="dashboard">
                    <a-icon type="dashboard"/>
                    {{$t('menu.index')}}
                </a-menu-item>

                <a-sub-menu key="article">
                    <span slot="title"><a-icon type="edit"/><span>{{$t('menu.article')}}</span></span>
                    <a-menu-item key="article">{{$t('menu.articleList')}}</a-menu-item>
                    <a-menu-item key="article/post">{{$t('menu.article_post')}}</a-menu-item>
                    <a-menu-item key="category">{{$t('menu.category')}}</a-menu-item>
                    <a-menu-item key="tag">{{$t('menu.tag')}}</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="comment">
                    <a-icon type="appstore"/>
                    {{$t('menu.comment')}}
                </a-menu-item>

                <a-menu-item key="notification">
                    <a-icon type="notification"/>
                    {{$t('menu.notification')}}
                </a-menu-item>

                <a-menu-item key="user">
                    <a-icon type="team"/>
                    {{$t('menu.user')}}
                </a-menu-item>


                <a-sub-menu key="system">
                    <span slot="title"><a-icon type="setting"/><span>{{$t('menu.system')}}</span></span>
                    <a-menu-item key="setting">{{$t('menu.setting')}}</a-menu-item>
                    <a-menu-item key="tools">{{$t('menu.tools')}}</a-menu-item>
                    <a-menu-item key="about">{{$t('menu.about')}}</a-menu-item>
                </a-sub-menu>


            </a-menu>
        </a-layout-header>
        <a-layout-content style="padding: 0 50px">
            <a-breadcrumb style="margin: 16px 0">
                <a-breadcrumb-item>{{$t('menu.index')}}</a-breadcrumb-item>
                <a-breadcrumb-item>{{$t('menu.article')}}</a-breadcrumb-item>
                <a-breadcrumb-item>{{$t('menu.article_post')}}</a-breadcrumb-item>
            </a-breadcrumb>
            <div :style="{ background: '#fff', padding: '24px', minHeight: '1000px' }">
                <router-view/>
            </div>
        </a-layout-content>
        <a-layout-footer style="text-align: center ">
            一天 ©2019 Created by 一天
        </a-layout-footer>
    </a-layout>
</template>
```

运行项目，默认首页进入文章列表

#### 使用router
从文章列表跳到写文章页面,处理写文章按钮，直接跳转到写文章页面。
可以直接使用 ```<router-link>``` 来实现路由跳转，
```js
<router-link to="/foo">Go to Foo</router-link>
<router-link to="/bar">Go to Bar</router-link>
```
由于 ```ant-design-vue``` 的 ```button``` 不支持 ```router-link```
属性，所以要在点击事件处理路由事件,通过 this.$router 访问路由器。

```js
<a-button type="primary" icon="plus" @click="toArticleEditor()">{{$t('article.write_article')}}
</a-button>
```
在方法中修改路由 
```js
 methods: {
            toArticleEditor() {
                this.$router.push({path: 'article/edit'});
            }

        }
```
具体参考 [编程式的导航](https://router.vuejs.org/zh/guide/essentials/navigation.html)

> 当你点击 <router-link> 时，这个方法会在内部调用，所以说，点击 <router-link :to="..."> 等同于调用 router.push(...)。

点击```写文章``` 按钮，即可跳转到写文章页面。
#### router-view 
>用 Vue.js + Vue Router 创建单页应用，是非常简单的。使用 Vue.js ，我们已经可以通过组合组件来组成应用程序，当你要把 Vue Router 添加进来，我们需要做的是，将组件 (components) 映射到路由 (routes)，然后告诉 Vue Router 在哪里渲染它们。

router-view的作用就是告诉Vue Router渲染组件的地方。```router-view```还可以嵌套```router-view```,实现多种组合。

### 处理导航菜单
先用 ```router``` 简单处理导航菜单，实现点击不同菜单，跳转到不同页面。后续优化菜单，实现动态加载菜单。

修改 ```BasicLayout``` 中的  ```<a-menu-item>``` 的 ```key``` ,暂时把 ```key``` 当作路由，点击 ```MenuItem``` ,  会调用 ```click```事件，在    ```click``` 事件中处理路由事件,注意 ```key``` 要以 ```/```开头。
```js
<a-menu theme="dark" mode="horizontal"
                    @click="handleClick">
</a-menu>
```
```js
methods: {
   handleClick(e) {
        this.$router.push({path: e.key});
    },
}
```
添加相应组件和路由,路由信息如下
```js
import Vue from 'vue'
import Router from 'vue-router'

//引入组件
import ArticleList from '@/views/article/ArticleList'
import ArticleEditor from '@/views/article/ArticleEditor'
import ArticleCategoryList from '@/views/article/ArticleCategoryList'
import ArticleTagList from '@/views/article/ArticleTagList'
import ArticleComment from '@/views/article/ArticleComment'
import DashBoard from '@/views/dashboard/DashBoard'
import Notification from '@/views/notification/Notification'
import UserList from '@/views/user/UserList'
import UserCenter from '@/views/user/UserCenter'
import Setting from '@/views/system/Setting'
import Tools from '@/views/system/Tools'
import About from '@/views/system/About'

//使用Router
Vue.use(Router)

//将组件 (components) 映射到路由
export default new Router({
    routes: [
        //根路径,默认到文章页面
        {
            path: '/',
            name: 'Home',
            component: ArticleList
        },
        //文章列表路由
        {
            path: '/article', //路由路径
            name: 'ArticleList', //路由名字
            component: ArticleList //映射组件
        },
        //发表文章路由
        {
            path: '/article/edit', //路由路径
            name: 'ArticleEditor', //路由名字
            component: ArticleEditor //映射组件
        },
        //分类路由
        {
            path: '/article/category',
            name: 'ArticleCategoryList',
            component: ArticleCategoryList
        },
        //标签路由
        {
            path: '/article/tag',
            name: 'ArticleTagList',
            component: ArticleTagList
        },
        //评论路由
        {
            path: '/article/comment',
            name: 'ArticleComment',
            component: ArticleComment
        },
        //首页路由
        {
            path: '/dashboard',
            name: 'DashBoard',
            component: DashBoard
        },
        //通知路由
        {
            path: '/notification',
            name: 'Notification',
            component: Notification
        },
        //用户列表路由
        {
            path: '/user',
            name: 'UserList',
            component: UserList
        },
        //博客设置路由
        {
            path: '/system/setting',
            name: 'Setting',
            component: Setting
        },
        //小工具路由
        {
            path: '/tools',
            name: 'Tools',
            component: Tools
        },
        //关于路由
        {
            path: '/about',
            name: 'About',
            component: About
        },
         //个人中心路由
        {
            path: '/user/profile',
            name: 'UserCenter',
            component: UserCenter
        },
    ]
})
```

### 实现登录注册页面
登录及注册页面和其他页面不一样，不需要顶部导航。如果在```BasicLayout``` 里的 ```<router-view> ```中渲染登录和注册页面，则会有导航菜单。

在 ```layout``` 目录下新建 ```BlankLayout``` 组件，用来渲染不需要导航菜单的组件。
```js
<template>
    <div>
        <router-view/>
    </div>
</template>

<script>
    export default {
        name: "BlankLayout"
    }
</script>

<style scoped>

</style>
```

之前是直接在 ```App.vue``` 中使用 ```BasicLayout``` 组件,现在有两个布局组件，要使用 ```routerc-view``` 实现 [嵌套路由](https://router.vuejs.org/zh/guide/essentials/nested-routes.html)，

修改 ```App.vue``` ，去掉 ```BaiscLayout``` 组件，使用 ```router-view``` 作为最顶层出口。修改路由信息，使用 ```children``` 来包裹子路由组件。
```js
import Vue from 'vue'
import Router from 'vue-router'

//引入组件
import BasicLayout from '@/layout/BasicLayout'
import BlankLayout from '@/layout/BlankLayout'
import ArticleList from '@/views/article/ArticleList'
import ArticleEditor from '@/views/article/ArticleEditor'
import ArticleCategoryList from '@/views/article/ArticleCategoryList'
import ArticleTagList from '@/views/article/ArticleTagList'
import ArticleComment from '@/views/article/ArticleComment'
import DashBoard from '@/views/dashboard/DashBoard'
import Notification from '@/views/notification/Notification'
import UserList from '@/views/user/UserList'
import UserCenter from '@/views/user/UserCenter'
import Login from '@/views/user/Login'
import Register from '@/views/user/Register'
import Setting from '@/views/system/Setting'
import Tools from '@/views/system/Tools'
import About from '@/views/system/About'

//使用Router
Vue.use(Router)

//将组件 (components) 映射到路由
export default new Router({
    routes: [
        //根路径,默认到文章页面
        {
            path: '/',
            component: BasicLayout,
            children: [
                {
                    name: 'Home',
                    path: '',
                    component: DashBoard
                }
            ]
        },
        //文章列表路由
        {
            path: '/article', //路由路径
            component: BasicLayout,
            children: [
                {
                    name: 'ArticleList', //路由名字
                    path: '',
                    component: ArticleList //映射组件
                },
            ]
        },
        //发表文章路由
        {
            path: '/article/edit', //路由路径
            component: BasicLayout,
            children: [
                {
                    name: 'ArticleEditor', //路由名字
                    path: '',
                    component: ArticleEditor //映射组件
                }
            ],
        },
        //分类路由
        {
            path: '/article/category',
            component: BasicLayout,
            children: [
                {
                    name: 'ArticleCategoryList',
                    path: '',
                    component: ArticleCategoryList
                }
            ]
        },
        //标签路由
        {
            path: '/article/tag',
            component: BasicLayout,
            children: [
                {
                    name: 'ArticleTagList',
                    path: '',
                    component: ArticleTagList
                }
            ]
        },
        //评论路由
        {
            path: '/article/comment',
            component: BasicLayout,
            children: [
                {
                    name: 'ArticleComment',
                    path: '',
                    component: ArticleComment
                }
            ]
        },
        //首页路由
        {
            path: '/dashboard',
            component: BasicLayout,
            children: [
                {
                    name: 'DashBoard',
                    path: '',
                    component: DashBoard
                }
            ]
        },
        //通知路由
        {
            path: '/notification',
            component: BasicLayout,
            children: [
                {
                    name: 'Notification',
                    path: '',
                    component: Notification
                }
            ]
        },
        //用户列表路由
        {
            path: '/user',
            component: BasicLayout,
            children: [
                {
                    name: 'UserList',
                    path: '',
                    component: UserList
                }
            ]
        },
        //博客设置路由
        {
            path: '/system/setting',
            component: BasicLayout,
            children: [
                {
                    name: 'Setting',
                    path: '',
                    component: Setting
                }
            ],
        },
        //小工具路由
        {
            path: '/tools',
            component: BasicLayout,
            children: [
                {
                    name: 'Tools',
                    path: '',
                    component: Tools
                }
            ],
        },
        //关于路由
        {
            path: '/about',
            component: BasicLayout,
            children: [
                {
                    name: 'About',
                    path: '',
                    component: About
                }
            ]
        },
        //个人中心路由
        {
            path: '/user/profile',
            component: BasicLayout,
            children: [
                {
                    name: 'UserCenter',
                    path: '',
                    component: UserCenter
                }
            ]
        },
        //登录路由
        {
            path: '/login',
            component: BlankLayout,
            children: [
                {
                    name: 'Login',
                    path: '',
                    component: Login
                }
            ]
        },
        //注册路由
        {
            path: '/Register',
            component: BlankLayout,
            children: [
                {
                    name: 'Register',
                    path: '',
                    component: Register
                }
            ]
        },
    ]
})
```

### 实现注册注册页面
#### 页面实现
参考 [ant-design-vue的登录框demo](https://www.antdv.com/components/form-cn/) ,实现登录注册下页面。

![登录页面](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/login_pre.png?raw=true)

```js
<template>
    <div class="container">
        <div class="login-form">
            <h1>{{$t("system.name")}}</h1>
            <a-form id="login" >
                <a-form-item>
                    <a-input :placeholder='$t("form.login.email")'>
                        <a-icon slot="prefix" type="mail" style="color: rgba(0,0,0,.25)"/>
                    </a-input>
                </a-form-item>
                <a-form-item>
                    <a-input type="password" :placeholder='$t("form.login.password")'>
                        <a-icon slot="prefix" type="lock" style="color: rgba(0,0,0,.25)"/>
                    </a-input>
                </a-form-item>
                <a-form-item>
                    <a-checkbox>{{$t('checkbox.login.remember')}}</a-checkbox>
                    <router-link class="login-form-forgot" to="/forgot">{{$t('link.login.forgot')}}</router-link>
                    <a-button type="primary" html-type="submit" class="login-form-button">{{$t('button.login.login')}}
                    </a-button>
                    <router-link to="/register">{{$t('link.login.register')}}</router-link>
                </a-form-item>
            </a-form>
        </div>
    </div>
</template>

<script>
   export default {
        name: "Login"
    };
</script>
<style>
    #login .login-form-forgot {
        float: right;
    }

    #login .login-form {
        max-width: 500px;
        min-width: 200px;
    }

    #login .login-form-button {
        width: 100%;
    }

    .container {
        margin: 10px 0 10px;
        display: flex;
        justify-content: center;
        align-items: center;

    }

    .login-form {
        padding: 50px;
        margin: 50px;
        background-color: #ffffff;
        border-radius: 4px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, .12), 0 0 6px rgba(0, 0, 0, .04)
    }

    h1 {
        text-align: center;
        font-size: 3rem;
    }
</style>
```

使用 ```justify-content``` 实现居中效果。
注册和登录页面类似，修改相应输入框和数据。另外添加验证码输入框和获取验证码按钮。
```js
<a-form-item >
    <a-row :gutter="8">
        <a-col :span="12">
            <a-input  :placeholder='$t("register.label_captcha")'/>
        </a-col>
        <a-col :span="12">
            <a-button>{{$t('register.get_captcha')}}</a-button>
        </a-col>
    </a-row>
</a-form-item>
```
#### 参数校验
输入数据，现在前端校验长度，格式等。本来不想使用文档中定义的参数校验方式，看了下，还是决定按文档来。
稍微改进下，不要在标签里写所有校验规则，看起来比较乱。
在src目录下新建 ```utils```目录，新建 ```formRule.```，统一管理表单校验规则。
```js
//提示详细要国际化
import i18n from '@/locales' // internationalization
const emailPattern = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/
export var emailRule = [
    {required: true, message: i18n.t("rule.email_required")},
    {max: 50, message: i18n.t("rule.email_length")},
    {min: 3, message: i18n.t("rule.email_length")},
    {pattern: emailPattern,message: i18n.t("rule.email_format")}

];
export var passwordRule = [
    {required: true, message: i18n.t("rule.password_required")},
    {max: 30, message: i18n.t("rule.password_length")},
    {min: 8, message: i18n.t("rule.password_length")},
]

export function hasErrors(fieldsError) {
    return Object.keys(fieldsError).some(field => fieldsError[field]);
}
```
引入校验规则
```js
    import {emailRule, passwordRule, hasErrors} from '@/utils/formRule'
    export default {
        name: "Login",
        data() {
            return {
                hasErrors,
                emailRule,
                passwordRule,
                form: this.$form.createForm(this, {name: 'login'}),
            };
        },
    }
```
为表单元素添加校验规则
```js
<a-input :placeholder='$t("form.login.email")' v-decorator="['email',{ rules: emailRule}]">
```
#### 自定义校验规则
确认密码要和密码一致，使用内置的校验规则无法校验这个条件，需要自定义校验规则，校验密码是否一致。使用 ```validator```添加自定义校验规则。
自定义校验规则需要获取当前表单数据，匹配确认密码和密码是否一致，在```data``` 添加校验密码是否一致规则，并就将规则添加到确认密码规则中。
```js
data() {
    let checkRePassword = (rule, value, callback) => {
         // Note: 必须总是返回一个 callback，否则 validateFieldsAndScroll 无法响应
        if (value != this.form.getFieldValue("password")) {
            callback(new Error(i18n.t("rule.confirm_password_wrong")))
        } else {
            callback()
        }
    }
    confirmPasswordRule.push(checkRePassword);
} 
```

#### 按钮状态处理
表单数据校验成功之前，应该要禁用按钮，防止错误点击。可以使用```disabled``` 属性禁用按钮
```js
<a-button type="primary" html-type="submit" class="login-form-button" :disabled="hasErrors(form.getFieldsError())">{{$t('button.login.login')}}
</a-button> 
```
注册页面获取验证码按钮，需要填入正确邮箱才能获取验证码。
```js
<a-col :span="12">
    <a-button :disabled="fieldError(form,'email')">{{$t('button.register.get_captcha')}}</a-button>
</a-col>
```
```fieldError``` 方法
```js
export function fieldError(form,field) {
    return form.getFieldError(field)
}
```
#### 倒计时按钮
为了避免无限制获取验证码，需要限制获取点击按钮次数。获取成功后，需要隔60秒才能重新获取。实现一个倒计时按钮，提示剩余时间。

使用window.setInterval()实现倒计时。开启倒计时后，按钮禁止点击,倒计时结束，清除计时器，按钮恢复到可点击状态。 代码如下。
```js
 <a-form-item>
    <a-row :gutter="8">
        <a-col :span="12">
            <a-input :placeholder='$t("form.register.captcha")' v-decorator="['captcha',{ rules: registerCaptchaRule}]" />
        </a-col>
        <a-col :span="12">
            <a-button :disabled="fieldError(form,'email') || !countDown.canClick " @click="getCaptcha">
                {{countDown.get_captcha}}
            </a-button>
        </a-col>
    </a-row>
</a-form-item>

```
```js
    export default {
        name: "Register",
        data() {
           return {
                countDown: {
                    get_captcha:i18n.t("button.register.get_captcha"),
                    totalTime: 60,
                    //判断是否可以点击
                    canClick: true,
                },

            };
        },
       methods: {
           getCaptcha() {
                if (!this.countDown.canClick) {
                    return
                }
                this.countDown.canClick = false
                this.countDown.get_captcha = this.countDown.totalTime + i18n.t("button.register.get_captcha_waiting") ;
                let clock = window.setInterval(() => {
                    this.countDown.totalTime--
                    this.countDown.get_captcha = this.countDown.totalTime + i18n.t("button.register.get_captcha_waiting") ;
                    if (this.countDown.totalTime < 0) {
                        window.clearInterval(clock)
                        this.countDown.get_captcha = i18n.t("button.register.get_captcha");
                        this.countDown.totalTime = 60
                        this.countDown.canClick = true
                    }
                }, 1000);
            }
        }

    };
```

#### 弹窗提示
部分重要信息需要弹出窗口，确认后才能继续操作。比如注册前需要提醒阅读用户协议。如果没有勾选，弹出窗口提示需要先统一才能继续操作。
使用[Modal 对话框](https://www.antdv.com/components/modal-cn/)实现弹窗提醒。
定义模态窗口
```js
<a-modal :title='$t("modal.alert")' v-model="visible" @ok="closeConfirmAgreement">
    <p>
       <span>{{$t('modal.agree')}}</span>
       <a href=""> {{$t('link.register.agreement')}}</a>
    </p>
</a-modal>
```
添加显示和关闭模态窗口方法
```js
    export default {
        name: "Register",
        data() {
           return {
               visible: false
            };
        },
       methods: {
            handleRegister(e) {
                e.preventDefault();
                this.form.validateFields((err, values) => {
                    if (!values.agree) {
                        this.showConfirmAgreement()
                        return
                    }
                    if (!err) {
                        console.log(values)
                    }
                });
            },
            showConfirmAgreement() {
                this.visible = true
            },
            closeConfirmAgreement() {
                this.visible = false
            }
            
        }

    };
```
#### 发起网络请求
使用[axios](https://github.com/axios/axios/projects)发送http请求,在package.json中添加axios依赖。
安装axios
```
npm install --save axios
```
axios发送post请求
```js
    axios
        .post(api, param)
        .then(response => {
		console.log("success")
       	})
        .catch(error => {
          console.log("fail");
        });
```

模拟登录,发送前要先校验参数，参数没有错误才能发起http请求 。
```js
//submit 指定数据验证成功后回调事件
 <a-form id="login" :form="form" @submit="handleLogin">
 </a-form>
```
```js
    //引入axios
    import axios from 'axios'
    export default {
        name: "Login",
        data() {
            return {
                form: this.$form.createForm(this, {name: 'login'}),
            };
        },
        mounted() {
            this.$nextTick(() => {
                //加载页面禁用button
                this.form.validateFields();
            });
        },
        methods: {
            handleLogin(e) {
                e.preventDefault();
                this.form.validateFields((err, values) => {
                    if (!err) {
                        //没有错误，调用登录方法
                        this.login(values);
                    }
                });
            }
            ,
            login(values) {
                axios
                    .post('login', values)
                    .then(response => {
                        console.log("success")
                    })
                    .catch(error => {
                        console.log("fail");
                    });
            }
        }
    };k
```

### 封装axios
现在请求接口都是直接调用axios请求接口，随着接口的增加，类似的代码会越来越多，不利于维护。可以对axios进行封装，简化代码。
在src目录下新建api目录，存放接口文件。在utils目录新建http.js,用来封装axios。
```
blog-vue
├─ src 代码
│  ├─ api 接口文件
│       └─ auth.js 注册登录接口
│  ├─ utils 所有路由组件
│       └─ http.js axios工具
```

#### axios配置
官方配置
```js
export default {
  // 请求地址
  url: "/user",
  // 请求类型
  method: "get",
  // 请根路径
  baseURL: "http://www.mt.com/api",
  // 请求前的数据处理
  transformRequest: [function(data) {}],
  // 请求后的数据处理
  transformResponse: [function(data) {}],
  // 自定义的请求头
  headers: { "x-Requested-With": "XMLHttpRequest" },
  // URL查询对象
  params: { id: 12 },
  // 查询对象序列化函数
  paramsSerializer: function(params) {},
  // request body
  data: { key: "aa" },
  // 超时设置s
  timeout: 1000,
  // 跨域是否带Token
  withCredentials: false,
  // 自定义请求处理
  adapter: function(resolve, reject, config) {},
  // 身份验证信息
  auth: { uname: "", pwd: "12" },
  // 响应的数据格式 json / blob /document /arraybuffer / text / stream
  responseType: "json",
  // xsrf 设置
  xsrfCookieName: "XSRF-TOKEN",
  xsrfHeaderName: "X-XSRF-TOKEN",

  // 下传和下载进度回调
  onUploadProgress: function(progressEvent) {
    Math.round(progressEvent.loaded * 100 / progressEvent.total);
  },
  onDownloadProgress: function(progressEvent) {},

  // 最多转发数，用于node.js
  maxRedirects: 5,
  // 最大响应数据大小
  maxContentLength: 2000,
  // 自定义错误状态码范围
  validateStatus: function(status) {
    return status >= 200 && status < 300;
  },
  // 用于node.js
  httpAgent: new http.Agent({ keepAlive: true }),
  httpsAgent: new https.Agent({ keepAlive: true }),

  // 用于设置跨域请求代理
  proxy: {
    host: "127.0.0.1",
    port: 8080,
    auth: {
      username: "aa",
      password: "2123"
    }
  },
  // 用于取消请求
  cancelToken: new CancelToken(function(cancel) {})
};

```
创建axios实例，配置baseURL和超时时间

```js
import axios from 'axios'

const request = axios.create({
  baseURL: getBaseUrl(),//根据环境获取基础url
  timeout: 5000 // 超时时间
})

export function getBaseUrl() {
  // 环境切换
  if (process.env.NODE_ENV == 'development') {
    return "http://localhost:8080"
  }
  else if (process.env.NODE_ENV == 'debug') {
    return ""
  }
  else if (process.env.NODE_ENV == 'production') {
    return ""
  }
}

export default request
```
在本地开发环境中，直接请求其他接口可能会出现CORS（Cross-origin resource sharing,跨域资源共享）问题,可以通过配置代理来解决。```getBaseUrl()```返回值需要修改

```js
export function getBaseUrl() {
  // 环境切换
  if (process.env.NODE_ENV == 'development') {
    return "proxyApi"
  }
  else if (process.env.NODE_ENV == 'debug') {
    return ""
  }
  else if (process.env.NODE_ENV == 'production') {
    return ""
  }
}

```
在 ```vue.config.js``` 添加代理配置

```js
module.exports = {
    devServer: {
        proxy: {
            '/proxyApi': {
                target: 'http://localhost:8080',
                changeOrigin: true,
                pathRewrite: {
                    '/proxyApi': ''
                }
            }
        }
    }
}
```
如果出现
```js
 ERROR  Invalid options in vue.config.js: "proxy" is not allowed
```
可以尝试更新npm版本
```
npm i npm to update
```

#### 请求拦截器
博客前后端分离，不采用session,使用[jwt](https://jwt.io/)进行认证和授权，每次请求，都要在请求头上添加jwt，可以为axios添加请求拦截器，统一处理token。
```js
//请求拦截器
service.interceptors.request.use(
  config => {
      //添加请求头
    config.headers['auth'] = getToken()
    return config
  },
  error => {
    // 请求错误
    console.log(error) // for debug
    return Promise.reject(error)
  }
)
//获取token
export function getToen(){
    return "token"
}
```
请求头效果如下如下
![请求头](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/header_token.png?raw=true)

这里有个问题，登录密码是明文传输，可能会被拦截窃取。可以用https或者前端加密，后端再解密。

#### 返回结果拦截器
发送请求时，请求不一定会成功，要统一处理返回结果，如服务器异常、网络断开、token过期、服务端返回结果统一处理,并统一提示。
```js
// 返回拦截器
request.interceptors.response.use(
    /**
     * 根据需求返回response, 具体业务逻辑不应该再处理HTTP状态，直接返回业务所需结果。
     * 如果业务需要http信息，如返回头，状态码等，则直接返回  response => response
     * 服务端返回结果应该要统一。
     */

    /**
     * 根据服务端返回结果进行处理，可以根据HTTP状态码或自定义状态码判断
     * 后端统一返回结果格式为
     * {
     *    "code":20000,//服务端自定义代码
     *    "msg":"请求成功",//返回信息
     *    "data": "成功"// 业务所需数据
     * }
     */
    response => {
        //请求成  response.status == 200
        const res = response.data
        if (res.code !== 0) {
            //请求失败，可以统一弹出提示，或自定义提示
           return Promise.reject(res.msg || 'error')
        } else {
            return res.data;
        }
    },
    error => {
        //请求失败
        //请求错误，弹出提示
       return Promise.reject(error)
    }
)
```
#### 使用api
在 ```auth.js``` 中引入封装好的 ```http.js```
```auth.js```
```js
import request from '@/utils/http'
//密码登录
export function loginByPassword(data) {
    return request({
        url: '/api/auth/login/password',
        method: 'post',
        data
    })
}

//邮箱注册
export function registerByEmail(data) {
    return request({
        url: '/api/auth/register/email',
        method: 'post',
        data
    })
}
```
在组件中使用封装好的axios。

```js
<script>
  import {registerByEmail} from '@/api/auth'
  export default {
        name: "Register",
        methods: {
            login(values) {
                loginByPassword(values).then(data => {
                    console.log("登录成功")
                }).catch(error => {
                    this.loginClick = true
                    console.log("登录失败")
                });

            } 
        }
    }
</script>
```
#### 错误提示
使用[全局提示](https://www.antdv.com/components/message-cn/) 来错误错误提示。

引入message，在需要统一处理的地方弹出相应提示即可。
```js
import { message, notification } from 'ant-design-vue'
//请求错误，弹出提示
message.error(i18n.t('message.system_error')) 
```

#### 代理设置
用vue-cli启动项目时，请求数据的的地址和项目地址一样，和服务端接口不一样。可以在配置文件中添加代理，将请求转发到服务端。
使用 proxyTable 设置代理，在 ```vue.config.js``` 中添加代理
```js
 devServer: {
        port: 8888,//指定端口为8888
        proxy: {
            //将前缀为 /proxyApi 的接口转发到 8080 端口。
            '/proxyApi': {
                target: 'http://localhost:8080',
                changeOrigin: true,
                pathRewrite: {
                    '/proxyApi': ''//将 /proxyApi 替换成 ""
                }
            }
        }
    },

```
### mock数据
研究了下各种mock方案，感觉目前实现起来有点困难,暂时由后台直接提供数据，以后再实现纯前端mock。

### 系统初始化
提供一个安装向导，第一次启动项目时，进行项目初始化配置。比如配置管理员账号，博客基本信息等。
使用[Steps](https://www.antdv.com/components/steps-cn/) 实现安装向导。
[系统初始化代码](https://github.com/erzhiqianyi/yitian-blog/blob/master/yitian-admin/src/views/system/Installation.vue)
#### 检查是否初始化
页面创建后，要先检查系统是否已经初始化，如果已经初始化，则直接跳到登录界面。

在 ```createed``` 中添加检查初始化逻辑。
```js
<script>
    import { installed} from '@/api/system'

    export default {
        name: "Installation",
        data() {
            return {

            };
        },
        created() {
            this.verifyInstall()
        },
        methods: {
            verifyInstall() {
                installed().then(data => {
                    if (data.name){
                        this.$router.push({ name: 'Login' })
                    }
                }).catch(error => {
                    this.$router.push({ name: 'Login' })
                });
            }
        },
    }
</script>

```

#### 上一步一步处理
点击下一步前，要先判断数据是否有误，没问题后才能继续下一步。
```js
        methods: {
            next() {
                if (this.current == 0) {
                    //验证表单数据
                    this.form.validateFields((err) => {
                        if (err && (err.email || err.nickname || err.password)) {
                            return;
                        }
                        this.current++;
                    });
                } else if (this.current == 1) {
                    this.form.validateFields((err) => {
                        if (err && (err.domain || err.systemName)) {
                            return;
                        }
                        this.current++;
                    });
                }
            },
            prev() {
                this.current--;
           },
 
        }k
```

#### 完成初始化
初始化逻辑主要在后台完成，前端调用接口，初始化成功后，返回系统名字，弹出初始化成功提示，并跳转到登录页面。
