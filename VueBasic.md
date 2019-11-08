# vue基础 
- [数据绑定](#数据绑定) 
- [监听属性](#监听属性) 
- [事件处理](#事件处理)
- [路由](#路由)
    - [安装vue-router](#安装vue-router)
    - [注册vue-router](#注册vue-router)
    - [使用router](#[使用router)
    - [router-view](#router-view)
## 数据绑定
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


### 监听属性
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


### 事件处理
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
### 路由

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

