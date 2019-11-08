# Axios封装
- [axios配置](#axios配置)
- [请求拦截器](#请求拦截器)
- [返回结果拦截器](#返回结果拦截器)
- [使用api](#使用api)
- [错误提示](#错误提示)
- [代理设置](#代理设置)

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

## axios配置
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

## 请求拦截器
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

## 返回结果拦截器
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
## 错误提示
使用[全局提示](https://www.antdv.com/components/message-cn/) 来错误错误提示。

引入message，在需要统一处理的地方弹出相应提示即可。
```js
import { message, notification } from 'ant-design-vue'
//请求错误，弹出提示
message.error(i18n.t('message.system_error')) 
```

## 代理设置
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
