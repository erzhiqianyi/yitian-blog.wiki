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
        - [axios配置](#axios配置)
        - [请求拦截器](#请求拦截器)
        - [返回结果拦截器](#返回结果拦截器)
        - [使用api](#使用api)
    - [mock数据](#mock数据)
- [Spring Boot部分](#Spring-Boot部分)
    - [统一返回结果](#统一返回结果)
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
            Message({
                message: res.msg,
                type: 'error',
                duration: 5 * 1000
            })
            return Promise.reject(res.msg || 'error')
        } else {
            return res.data;
        }
    },
    error => {
        //请求失败
        //请求错误，弹出提示
        Message({
            message: i18n.t('feedback.system_error'),
            type: 'error',
            duration: 5 * 1000
        })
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
            doRegister(formName) {
               registerByEmail(this.register).then(data => {
                    console.log("注册成功")
                }).catch(error => {
                    console.log("注册失败")
                });

            },
        }
    }
</script>
```

### mock数据
研究了下各种mock方案，感觉目前实现起来有点困难，以后再实现纯前端mock。

## Spring Boot部分
### 统一返回结果
由于前端要统一处理返回结果，所以后台返回数据格式要统一。需要返回状态，处理信息和业务所需数据(很早之前看过一个教程，人家把这个叫做高可用响应结果)。
```ResponseResult.java```
```java
@ApiModel
public class ResponseResult<T> {

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_RESULT_CODE)
    private int code;

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_RESULT_MSG)
    private String msg;

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_RESULT_DATA)
    private T data;

    public ResponseResult() {
    }

    public ResponseResult(int code, String msg, T data) {
        this.code = code;
        this.msg = msg;
        this.data = data;
    }

    public static <T> ResponseResult<T> success(T data) {
        return new ResponseResult(0, null, data);
    }


    public int getCode() {
        return code;
    }

    public String getMsg() {
        return msg;
    }

    public T getData() {
        return data;
    }
}
```
### 登录接口
```LoginController.java```
```java
@RestController
@RequestMapping("/api/auth")
@Log4j2
@Api(tags = SwaggerConstant.TAG_LOGIN)
public class LoginController {

    @PostMapping("login/password")
    @ApiOperation(
            value = SwaggerConstant.VALUE_LOGIN_EMAIL,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = User.class
    )
    public Mono<ResponseResult<User>> registerByEmail(@RequestBody PasswordLoginRequest request) {
        return Mono.just(ResponseResult.success(new User(request)));
    }

}
```