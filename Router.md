# 前端路由拦截
前端要判断用户是否登录，是否有权限查看。使用全局钩子，实现路由拦截登录。

- [全局钩子](#全局钩子)
- [修改路由meta信息](#修改路由meta信息)
- [登录拦截](#登录拦截)
- [集成vuex](#集成vues)
    - [安装vuex](#安装vuex)
    - [使用vuex](#使用vuex)
- [登录跳转](#登录跳转)
- [获取token](#获取token)
## 全局钩子
[全局钩子](https://router.vuejs.org/guide/advanced/navigation-guards.html) 有 
- beforeEach(to,from ,next)
    路由前进行操作
- afterEach(to,form)
    路由后进行操作
## 修改路由meta信息
路由里面可以配置 ```meta``` 信息，在 ```meta``` 里配置组件是否需要登录才能访问,添加 ```requireAuth``` 属性，为 ```true``` 需要登录才能访问。
```js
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
                    component: DashBoard,
                    meta: {
                        requireAuth: true
                    }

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
                    component: ArticleList,
                    meta: {
                        requireAuth: true
                    }

                },
            ]
        },
        //发表文章路由
        {
            path: '/article/edit', 
            component: BasicLayout,
            children: [
                {
                    name: 'ArticleEditor', 
                    path: '',
                    component: ArticleEditor,
                    meta: {
                        requireAuth: true
                    }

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
                    component: ArticleCategoryList,
                    meta: {
                        requireAuth: true
                    }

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
                    component: ArticleTagList,
                    meta: {
                        requireAuth: true
                    }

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
                    component: ArticleComment,
                    meta: {
                        requireAuth: true
                    }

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
                    component: DashBoard,
                    meta: {
                        requireAuth: true
                    }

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
                    component: Notification,
                    meta: {
                        requireAuth: true
                    }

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
                    component: UserList,
                    meta: {
                        requireAuth: true
                    }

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
                    component: Tools,
                    meta: {
                        requireAuth: true
                    }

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
                    component: About,
                    meta: {
                        requireAuth: true
                    }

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
                    component: UserCenter,
                    meta: {
                        requireAuth: true
                    }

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
                    component: Login,
                    meta: {
                        requireAuth: false
                    }
                },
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
                    component: Register,
                    meta: {
                        requireAuth: false
                    }

                }
            ]
        },
        //安装向导路由
        {
            path: '/install',
            component: BlankLayout,
            children: [
                {
                    name: 'Install',
                    path: '',
                    component: Installation,
                    meta: {
                        requireAuth: false
                    }

                }
            ]
        },
    ]
})
```

## 登录拦截
判断路由是否需要登录才能访问，如果需要登录，再判断是否登录，没有，则跳到登录页面。已经登录，则直接 ```next()``` 。
```js
import router from "./router"

router.beforeEach((to, from, next) => {
    if (to.meta.requireAuth) {
        //判断是否已经登录，如果已经登录，直接next()
        console.log("需要登录，判断是否已经登录")
        var login = true;
        if (login) {
            next()
        } else {
            next({
                name: "Login",
                query: {
                    redirect: to.fullPath
                }
            })
        }
    } else {
        next()
    }
})

```

## 集成vuex
使用 [vuex](https://vuex.vuejs.org/zh/) 管理状态,比如登录状态。

### 安装vuex 
```
npm install --save vuex
```
### 使用vuex
在 ```src``` 目录下新建 ```store``` 目录，用来存放状态管理相关功能。

登录状态管理 ```index.js```
```js
import router from "./router"
import store from "./store";

router.beforeEach((to, from, next) => {
    if (to.meta.requireAuth) {
        //判断是否已经登录，如果已经登录，直接next()
        let now = new Date()
        let expire = Date.parse(store.state.token.expire)
        let login = store.state.token && expire > now
        if (login) {
            next()
        } else {
            next({
                name: "Login",
                query: {
                    redirect: to.fullPath
                }
            })
        }
    } else {
        next()
    }
})

```

登录拦截 
```js
router.beforeEach((to, from, next) => {
    if (to.meta.requireAuth) {
        //判断是否已经登录，如果已经登录，直接next()
        let now = new Date()
        let expire = Date.parse(store.state.token.expire)
        let login = store.state.token && expire > now
        if (login) {
            next()
        } else {
            next({
                name: "Login",
                query: {
                    redirect: to.fullPath
                }
            })
        }
    } else {
        next()
    }
})
```

目前这种实现方式有个问题，```state``` 只能在当前窗口读取，换一个窗口打开后，又会要去登录，暂时还没有想到比较好的处理方法。

## 登录跳转
调用登录接口成功后，要发起 ```设置token(setToken)``` 操作,然会跳转到登录前页面或跳到默认页面 。
```js
login(values) {
    loginByPassword(values).then(data => {
        this.spinning = false
        this.loginCanClick = true
        this.$store.commit("setToken", data);
        //判断是否有重定向链接
        if (this.$route.query.redirect) {
            this.$router.replace(this.$route.query.redirect)
         } else {
            this.$router.replace({name: 'Home'})
                    }
    }).catch(error => {
       this.spinning = false
       this.loginCanClick = true
    });
}
  
```


## 获取token
在 ```http``` 请求工具中统一获取 ```token```
```js
//获取token
export function getToken() {
    return "Bearer " +store.state.token.token
} 
```

