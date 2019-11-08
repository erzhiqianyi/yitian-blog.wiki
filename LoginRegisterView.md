# 实现登录注册页面
## 登录页面效果
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/login_pre.png?raw=true)

## 注册页面效果
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/register_pre.png?raw=true)

本部分之实现页面效果，其他业务逻辑见 [登录注册优化](LoginRegister)

- [路由嵌套](#路由嵌套)
- [登录页面实现](#登录页面实现)
- [获取验证码](#获取验证码)

## 路由嵌套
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
#### 登录页面实现
参考 [ant-design-vue的登录框demo](https://www.antdv.com/components/form-cn/) ,实现登录注册下页面。


```js
<template>
    <div class="container">
        <a-row type="flex" justify="center" align="middle">
            <a-col :xl="8" :md="12" :sm="20" :xs="24">
                <div class="login-form">

                    <a-spin :spinning="false"
                        <h1>{{$t("system.name")}}</h1>
                        <a-form id="login" >
                            <a-form-item>
                                <a-input :placeholder='$t("form.login.email")'>
                                    <a-icon slot="prefix" type="mail" class="icon"/>
                                </a-input>
                            </a-form-item>
                            <a-form-item>
                                <a-input type="password" :placeholder='$t("form.login.password")'>
                                    <a-icon slot="prefix" type="lock" class="icon"/>
                                </a-input>
                            </a-form-item>
                            <a-form-item>
                                <a-checkbox>{{$t('checkbox.login.remember')}}</a-checkbox>
                                <router-link class="login-form-forgot" to="/forgot">{{$t('link.login.forgot')}}
                                </router-link>
                                <a-button type="primary" html-type="submit" class="login-form-button">
                                    {{$t('button.login.login')}}
                                </a-button>
                                <router-link to="/register">{{$t('link.login.register')}}</router-link>
                            </a-form-item>
                        </a-form>
                    </a-spin>
                </div>
            </a-col>
        </a-row>
    </div>
</template>

<style>
    #login .login-form-forgot {
        float: right;
    }

    #login .login-form-button {
        width: 100%;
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
        font-size: 2rem;
    }

    .icon {
        color: rgba(0, 0, 0, .25)
    }
</style>
```

使用 ```justify-content``` 实现居中效果。

## 获取验证码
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

管理后台应该不需要注册功能，由管理员通过后台直接添加用户。
