## 登录功能
写一个登录下页面，使用路由来进行页面之间的跳转,封装http请求，使用mock数据模拟接口操作。
服务端暂时只写接口，不实现具体逻辑(我在想，这个时间节点2019年7月9日，是否要用WebFlux,还是使用传统的Spring MVC?)。
本部分涉及的内容有：
- [vue部分](#vue部分)
    - [登录页面实现](#登录页面实现)
    - [路由](#路由)
    - [安装 vue-router](#安装-vue-router)
    - [注册 vue-router](#注册-vue-router)
    - [使用 router](#使用-router)
    - [router-view](#router-view)
    - [封装axios](#封装axios)
- [Spring Boot部分](#Spring-Boot部分)
    - [登录接口](#登录接口)

## vue部分
### 登录页面实现
登录页面效果,暂时比较简单,和注册页面差不多 ，没想好设计。
![登录页面](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/login_pre.png?raw=true)
在```views/pages/```下新建```login```目录，并新建```index.vue```
```js
<template>
    <div class="app">
        <div class="container">
            <div class="form">
                <h1>{{$t("system.name")}}</h1>
                <el-form ref="login" :model="login" status-icon :rules="rules" label-width="120px">
                    <el-form-item :label='$t("login.name")' :required=true prop="name">
                        <el-input v-model="login.name" :placeholder='$t("login.name")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.password")' :required=true prop="password">
                        <el-input v-model="login.password" :placeholder='$t("register.password")'
                                  type="password"></el-input>
                    </el-form-item>

                    <el-form-item>
                        <el-button type="primary" @click="doLogin('login')">
                            {{$t("button.login")}}
                        </el-button>
                    </el-form-item>

                    <el-form-item>
                        <el-link type="primary">{{$t("login.register")}}</el-link>
                        <el-link type="danger" class="ml-10">{{$t("login.find_password")}}</el-link>
                    </el-form-item>


                </el-form>
            </div>
        </div>

    </div>
</template>

<script>

    import axios from "axios";

    export default {
        name: "Login",
        data() {
            return {
                login: {
                    name: '1234',
                    password: '123456',
                },
                rules: {
                    name: [
                        {required: true, message: this.$t("feedback.enter_name"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.name_length"), trigger: 'blur'}
                    ],
                    password: [
                        {required: true, message: this.$t("feedback.enter_password"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.password_length"), trigger: 'blur'},
                    ],
                }
            }
        }
        ,
        methods: {
            doLogin(formName) {
                let fieldValid = true;
                this.$refs[formName].validate((valid) => {
                    if (!valid) {
                        fieldValid = false;
                    }
                });

                if (!fieldValid) {
                    return false;
                }

                axios
                    .post("register", this.register)
                    .then(response => {
                        console.log("success")
                    })
                    .catch(error => {
                        console.log("fail");
                    });
            },
        }

    }
</script>

<style scoped>
    .ml-10 {
        margin-left: 10px;
    }

    .container {
        margin-top: 100px;
        display: flex;
        justify-content: center;
        align-items: center;
    }

    .form {
        padding: 20px;
        width: 500px;
        background-color: #ffffff;
        border-radius: 4px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, .12), 0 0 6px rgba(0, 0, 0, .04)
    }

    h1 {
        text-align: center;
    }
</style>
```
在App.vue中注册登录组件，直接使用。
```js
<template>
    <div id="app">
        <div>
            <Login/>
            <Register/>
        </div>

    </div>
</template>

<script>
    import Register from './views/pages/register'
    import Login from './views/pages/login'

    export default {
        name: 'app',
        components: {
            Register,
            Login
        }
    }
</script>

<style>
    body {
        background-color: #E4E5E6
    }
</style>
```
最终效果如下
![login register](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/login_register.PNG?raw=true)

这样肯定不行，需要优化。登录就显示登录页面，注册就显示注册页面。
### 路由

现在已经有两个组件，注册组件和登录组件。还没有添加路由，之前是直接同时显示两个组件，这种方式不行。应该按需加载，需要显示的组件才加载。可以使用“路由”来实现按需加载，需要显示哪个组件，就通过路由跳转到那个组件。

>对于大多数单页面应用，都推荐使用官方支持的 [vue-router](https://github.com/vuejs/vue-router) 库。更多细节可以移步 [vue-router 文档](https://router.vuejs.org/)。

#### 安装 vue-router
使用npm安装vue-router。
```
npm install --save vue-router
```
执行成功后，```package.json```会添加vue-router依赖。
```json
 "dependencies": {
    "axios": "^0.19.0",
    "core-js": "^2.6.5",
    "element-ui": "^2.4.5",
    "i18n": "^0.8.3",
    "vue": "^2.6.10",
    "vue-i18n": "^8.0.0",
    "vue-router": "^3.0.7"
  },
```
#### 注册 vue-router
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

//引入登录和注册组件
import Login from '@/views/pages/login'
import Register from '@/views/pages/register'

//使用Router
Vue.use(Router)

//将组件 (components) 映射到路由 
export default new Router({
    routes: [
        //根路径,默认跳转到登录页面
        {
            path: '/',
            name: 'Home',
            component: Login
        },
        //登录路由
        {
            path: '/login', //路由路径
            name: 'Login', //路由名字
            component: Login //映射组件
        }  ,
        //注册路由
        {
            path: '/register', //路由路径
            name: 'Resiger', //路由名字
            component: Register //映射组件
        }
    ]
})
```

在main.js中注册router组件
```js
import '@babel/polyfill'
import 'mutationobserver-shim'
import Vue from 'vue'
import './plugins/bootstrap-vue'
import App from './App.vue'
import i18n from './lang' // internationalization
import router from "./router"

new Vue({
  i18n ,
  router,
  render: h => h(App),
}).$mount('#app')

```
在App.vue中添加```<router-view/>```组件
```js
<template>
  <div id="app">
    <router-view/>
  </div>
</template>

<script>
export default {
  name: "app",
  components: {}
};
</script>

<style  lang="scss">
</style>
```

运行项目，默认首页进入登录页面。
#### 使用 router
从登录页面跳转到注册页面。
```js
<el-form-item>
  <el-link type="primary" @click="handleLink('register')">{{$t("login.register")}}</el-link>
</el-form-item>
```
暂时没有找到 ```el-link``` 的路由属性，不像 [router-link](https://router.vuejs.org/zh/api/#router-link) 可以点击导航，有 ```href```属性，是原生 href 属性, 不具备导航功能。所以监听它的点击事件，点击后用 ```router```进行路由。 
```js
        methods: {
            handleLink(link) {
                this.$router.push({ path: link });
            }
        }
```
从注册跳转到登录页面
``` js
<el-form-item>
  <el-link type="primary" @click="handleLink('login')">{{$t("register.login")}}</el-link>
</el-form-item>
 
```

#### router-view 
>用 Vue.js + Vue Router 创建单页应用，是非常简单的。使用 Vue.js ，我们已经可以通过组合组件来组成应用程序，当你要把 Vue Router 添加进来，我们需要做的是，将组件 (components) 映射到路由 (routes)，然后告诉 Vue Router 在哪里渲染它们。

router-view的作用就是告诉Vue Router渲染组件的地方。```router-view```还可以嵌套```router-view```,实现多种组合。
### 封装axios

## Spring Boot部分
### 登录接口