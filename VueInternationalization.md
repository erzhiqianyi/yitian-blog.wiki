## 国际化
- [为什么要先说国际化](#为什么要先说国际化)
- [安装i18n](#安装i18n)
- [i18n配置](#i18n配置)
- [使用i18n](#使用i18n)
- [ant-design-vue国际化注意事项](#ant-design-vue国际化注意事项)
### 为什么要先说国际化
使用 ```vue-cli-plugin-ant-design``` 插件创建的初始项目，会在最外层包裹一个 ```<a-locale-provider>``` 标签，用于国际化。可能大部分项目用不到国际化，但是我觉得还是可以采用国际化的方式，将汉字从代码从提取出来，放在一个地方，便于管理。当然，不提取出来，写在代码里也有其优势，比如说方便检索，直接检索相应关键字就可以定位到代码。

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

### i18n配置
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

