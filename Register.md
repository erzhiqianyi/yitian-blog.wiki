## Register
### Register Page
在```views/pages```下新建目录```register```。
```
blog
├─ src 代码
│  ├─ views 所有路由组件
│       └─ pages
│            └─ register
│                 └─ index.vue 注册路由
```
有点觉得这种组织方式有点不好，如果文件多了，每个功能都是index.vue,管理起来会比较麻烦。
#### Register Preview 
注册页面效果如下
![register preview](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/register_pre.png?raw=true)
#### Countdown Button
注册需要发送验证码，验证码发送成功后。发送按钮要倒是时，防止重复发送。
实现思路：
使用window.setInterval()实现倒计时。开启倒计时后，按钮禁止点击,倒计时结束，清除计时器，按钮恢复到可点击状态。
代码如下。

```js
<template>
  <div id="app">
    <b-button variant="primary" :disabled="!canSend" @click="sendCode">{{sendCodeState}}</b-button>
  </div>
</template>

<script>

export default {
  name: "CountDown",
  data() {
    return {
      totalTime: 10,
      reSendMsg: "s后重新发送",
      sendCodeState: "获取验证码",
      canSend: true
    };
  },
  methods: {
    sendCode: function() {
      if (!this.canSend) {
        return;
      }
      this.canSend = false;
      this.sendCodeState = this.totalTime + this.reSendMsg;
      let clock = window.setInterval(() => {
        this.totalTime--;
        this.sendCodeState = this.totalTime + this.reSendMsg;
        if (this.totalTime < 0) {
          window.clearInterval(clock);
          this.sendCodeState = "重新获取验证码";
          this.totalTime = 10;
          this.canSend = true;
        }
      }, 1000);
    }
  }
};
</script>
```

#### router
现在已经有两个页面，注册页面和登录页面。还没有添加路由，
使用页面要要在App.vue里注册，并直接当作组件使用。
```js
<template>
  <div id="app">
    <Login/>
    <Register/>
  </div>
</template>

<script>
import Login from './views/pages/login'
import Register from './views/pages/register'

export default {
  name: 'app',
  components: {
    Login,
    Register
  }
}
</script>

<style  lang="scss">
$simple-line-font-path: '~simple-line-icons/fonts/';
@import '~simple-line-icons/scss/simple-line-icons.scss';

@import 'assets/scss/style';
</style>
```

页面跳转要如何实现？

vue使用[vue-router](https://router.vuejs.org/zh/)实现路由和页面跳转。

##### install vue-router
在package.json中添加vue-router依赖，
``` js
  "dependencies": {
    "vue-router": "3.0.6"
  },
 "devDependencies": {
    "vue-router": "3.0.6"
 } 
```
安装依赖
```
npm install 
```
##### register vue-router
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
$simple-line-font-path: "~simple-line-icons/fonts/";
@import "~simple-line-icons/scss/simple-line-icons.scss";

@import "assets/scss/style";
</style>
```

运行项目，默认首页进入登录页面。
##### use router
从登录页面跳转到注册页面,```b-button```提供了```:to```属性，指定```path```,即可跳转到相应页面。
```js
<b-card no-body class="text-white bg-primary py-5 d-md-down-none">
  <b-card-body class="text-center">
    <div>
      <h2>{{$t('login.register')}}</h2>
      <p>{{sologan}}</p>
      <b-button variant="primary" class="active mt-3"  :to="{path: 'register'}">{{$t('login.register_now')}}</b-button>
    </div>
  </b-card-body>
</b-card>
```
从注册跳转到登录页面
```js
<b-col cols="6" class="text-right">
    <b-button variant="link" class="px-0" :to="{path:'login'}">{{$t('register.login')}}</b-button>
</b-col>
```
##### router-view 
>用 Vue.js + Vue Router 创建单页应用，是非常简单的。使用 Vue.js ，我们已经可以通过组合组件来组成应用程序，当你要把 Vue Router 添加进来，我们需要做的是，将组件 (components) 映射到路由 (routes)，然后告诉 Vue Router 在哪里渲染它们。

router-view的作用就是告诉Vue Router渲染组件的地方。```router-view```还可以嵌套```router-view```,实现多种组合。

#### apis
现在请求接口都是直接调用axios请求接口，随着接口的增加，类似的代码会越来越多，不利于维护。可以对axios进行封装，简化代码。
在src目录下新建api目录，存放接口文件。在utils目录新建http.js,用来封装axios。
```
blog
├─ src 代码
│  ├─ api 接口文件
│       └─ auth.js 注册登录接口
│  ├─ utils 所有路由组件
│       └─ http.js axios工具
```

<<<<<<< HEAD
##### default config
```js
axios.defaults.baseURL ;//请求链接
axios.defaults.timeout;//超时时间
axios.defaults.headers // 配置请求头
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
在根目录下新建```vue.config.js```配置文件,[vue cli3配置参考](https://cli.vuejs.org/zh/config/)
```
blog
├─ src 代码
├─ vue.config.js vue cli3配置文件
```
```vue.config.js```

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
##### request interceptor 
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


##### response interceptor 

### register interface 
