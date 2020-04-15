# 前端状态管理
登录中使用 ```vuex``` 管理登录状态，还可以用它来集中管理所有组件状态。比如系统配置、用户权限、应用状态（如颜色主题，导航栏位置等）等。

目前需要管理的系统配置有站点名字、系统是否已经初始化。每次跳转前，先判断系统是否已经初始化，如果没有初始化，先跳转到系统初始化页面，进行系统安装。也可以去掉初始验证，直接访问初始化路由跳转到初始化页面并完成系统初始化。初始化只需要一次，后续不需要初始化。修改全局钩子,加入判断系统初始化逻辑和加载系统配置。

以后可能还会添加新的全局状态，优化状态管理，将状态按模块划分，方便查找和管理。
在 ```store``` 目录下新建 ```modules``` 目录，并新建 ```user.js``` 和 ```config.js``` 分别用来存储用户状态和系统配置状态。

```config.js```
```js
import {siteInfo} from '@/api/config'

const configs = {
    state: {
        siteInfo: {}
    },
    mutations: {
        setSiteInfo(state, payload) {
            state.siteInfo = payload
        }
    },
    actions: {
        loadSiteInfo({commit}) {
            return new Promise(async (resolve, reject) => {
                siteInfo()
                    .then(response => {
                        commit('setSiteInfo', response)
                        resolve()
                    }).cache(error => {
                    reject(error)
                })
            })
        }
    }
}
export default configs
```

```state``` 用来存储具体的状态信息，```mutations``` 类似事件，要修改 ```state``` 中的状态，唯一的方式是提交 ```mutations```,而且 ```Mutation``` 必须是同步函数。具体使用参考[官方文档](https://vuex.vuejs.org/zh/guide/mutations.html)。这里只用来更新系统信息,比如系统名字，系统是否已经初始化。
```Mutation``` 是同步的，如果要异步操作，就要借助 ```Action``` 。```Action``` 也是提交 ```Mutation``` 而不是直接修改状态。```Action``` 通过 ```store.dispatch``` 方式触发。

在钩子函数 ```beforeEach``` 中，判断 ```store``` 中是否已经有站点名字，如果没有站点名字，则触发 ```loadSiteInfo Action```,去服务端获取站点配置。获取成功后，再检查是否有访问权限。
代码如下 :

```js
router.beforeEach((to, from, next) => {
    if (!store.getters.siteName) {
        store.dispatch('loadSiteInfo')
            .then(() => {
                checkPermission(to, from, next)
            })
    } else {
        checkPermission(to, from, next)
    }
})

function checkPermission(to, from, next) {
    checkInstalled(to, next)
    let title = to.meta.title ? to.meta.title : ''
    title = title + "-" + (store.getters.siteName ?
        store.getters.siteName : i18n.t("system.name"))
    document.title = title
    if (to.meta.requireAuth) {
        //判断是否已经登录，如果已经登录，直接next()
        if (store.getters.token) {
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
}


function checkInstalled(to, next) {
    if (!store.getters.installed) {
        if (to.name != "Install") {
            next({
                name: "Install",
                query: {
                    redirect: to.fullPath
                }
            })
        } else {
            next();
        }
    }
}
```
```store``` 中的数据需要 ```getter``` 去获取，在 ```store``` 下新建 ```getters.js```,统一管理状态获取。

```getters.js```
```js
const getters = {
    token: state => state.user.token.token,
    siteInfo: state => state.configs.siteInfo,
    siteName: state => state.configs.siteInfo.name ,

    installed: state => state.configs.siteInfo.installed
}

export default getters
```
