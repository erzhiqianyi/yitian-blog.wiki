## 注册功能
先写一个简单的注册页面，熟悉下vue的项目结构和vue的基本操作。
服务端先写接口,具体业务逻辑后续再实现，集成swagger，提供接口文档，进行简单的单元测试。
本部分涉及的内容有:
- [vue部分](#vue部分)
    - [vue项目结构](#vue项目结构)
    - [vue组件结构](#vue组件结构)
    - [国际化](#国际化)
        - [安装i18n](#安装i18n)
        - [使用i18n](#使用i18n)
        - [优化国际化配置](#优化国际化配置)
    - [注册页面实现](#注册页面实现)
    - [数据绑定](#数据绑定)
    - [属性计算和监听](#属性监听和处理)
    - [事件处理](#事件处理)
    - [倒计时按钮](#倒计时按钮)
    - [邮箱校验优化](#邮箱校验优化)
    - [发起网络请求](#发起网络请求)
    - [使用组件](#使用组件)
- [Spring Boot部分](#Spring-Boot部分)
    - [Reactive接口添加](#Reactive接口添加)
    - [Reactive接口单元测试](#Reactive接口单元测试)
    - [集成swagger](#集成swagger)
        - [集成swagger](#集成swagger)
        - [添加swagger依赖](#添加swagger依赖)
        - [配置swagger](#配置swagger)
        - [接口添加文档注解](#接口添加文档注解)
        - [接口文档预览](#接口文档预览)
        - [注解说明](#注解说明)
## vue部分 
### vue项目结构
在```src```目录下添加代码。目前项目结构
```
blog-vue
├─ src 代码
│  ├─ assets 静态资源，如图片、图标、字体等
│       └─ logo.png
│  ├─ components  公共组件
│       └─ HelloWorld.vue
│  ├─ plugins  插件
│       └─ elment.js
│  ├─ App.vue 路由组件的顶层路由
│  ├─ main.js vue入口文件
```
在```src```目录下新建```views```，用来存放所有的路由组件,再新建```pages```来存放单独（没有其他页面结构）的路由组件。后续会添加左侧导航栏和顶部导航，不需要顶部导航和左侧导航的页面放在```pages```目录下。

```
blog-vue
├─ src 代码
│  ├─ views 所有路由组件
│       └─ pages
│            └─ register
│                 └─ index.vue 注册路由

```
### vue组件结构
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
 
### 国际化
使用[vue-i18n](https://github.com/kazupon/vue-i18n)实现国际化。我觉得即使不需要国际化，也可以引入，提取所有汉字，避免写死。

#### 安装i18n
使用```vue cli3```安装```i18n```,[其他安装方式](https://kazupon.github.io/vue-i18n/installation.html#compatibility-note)

```
vue add i18n
```
使用默认配置安装,添加国际化相关文件。
```
blog-vue
├─ src 代码
│  ├─ locales 国际化文件配置目录
│       └─ zh.json 中文配置
│  ├─ i18n.js 国际化配置文件
│  ├─ main.js vue入口文件
├─ .env 环境配置
├─ vue.config.js vue cli3配置文件
```
```i18n.js```配置i18n。

```js
import Vue from 'vue'
import VueI18n from 'vue-i18n'

//全局注入VueI18插件
Vue.use(VueI18n)

//加载语言配置文件
function loadLocaleMessages () {
  const locales = require.context('./locales', true, /[A-Za-z0-9-_,\s]+\.json$/i)
  const messages = {}
  locales.keys().forEach(key => {
    const matched = key.match(/([A-Za-z0-9-_]+)\./i)
    if (matched && matched.length > 1) {
      const locale = matched[1]
      messages[locale] = locales(key)
    }
  })
  return messages
}

export default new VueI18n({
  locale: process.env.VUE_APP_I18N_LOCALE || 'en', //从配置中读取当前语言环境,如果没有配置，默认使用zh
  fallbackLocale: process.env.VUE_APP_I18N_FALLBACK_LOCALE || 'en',
  messages: loadLocaleMessages()
})
```

```main.js``` 引入 ```i18n.js```
```js
import Vue from 'vue'
import App from './App.vue'
import './plugins/element.js'
import i18n from './i18n'

Vue.config.productionTip = false

new Vue({
  i18n,
  render: h => h(App)
}).$mount('#app')

```
```locales/zh.json```定义中文语言包,如果需要配置其他语言，如英语，则添加 ```en.json```

```json
{
  "message": "国际化"
}
```
#### 使用i18n
在js中使用$t('VALUE')来提取相应语言,在```template```中要用{{}}将值包装起来。
``` js
<p> {{$t('message')}}</p>
```
#### 优化国际化配置
可以将国际化相关的文件都放在同一个目录下，方便统一管理。
把```i18n.js```移到```locales```目录下,并改名为index.js,```main.js```import路径需要修改。
```js
import i18n from './locales'
```
项目使用了```element```,所以要将```element```国际化。

参考[element国际化](https://element.eleme.cn/#/zh-CN/component/i18n)。
在```index.js```中引入```element```语言配置,并就到配置中。
```index.js```
```js
import Vue from 'vue'
import VueI18n from 'vue-i18n'
import enLocale from './en'
import zhLocale from './zh'

//引入element语言配置
import elementEnLocale from 'element-ui/lib/locale/lang/en' // element-ui lang
import elementZhLocale from 'element-ui/lib/locale/lang/zh-CN'// element-ui lang

//全局注入VueI18插件
Vue.use(VueI18n)

//配置语言
const messages = {
    en: {
        ...enLocale,
        ...elementEnLocale
    },
    zh: {
        ...zhLocale,
        ...elementZhLocale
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
### 注册页面实现
注册页面效果，暂时没有添加页脚和logo。
![register pre](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/register_pre.png?raw=true)
注册页面用到的Element组件有 
- [el-form](https://element.eleme.cn/#/zh-CN/component/form)
- [el-col](https://element.eleme.cn/#/zh-CN/component/layout)

居中实现用[justify-cootent属性](https://developer.mozilla.org/zh-CN/docs/Web/CSS/justify-content)实现
```css
    .container {
        margin-top: 100px;
        display: flex;
        justify-content: center;
        align-items: center;
    }
```
注册组件```index.vue```
```js
<template>
    <div class="app">
        <div class="container">
            <div class="form">
                <h1>{{$t("system.name")}}</h1>
                <el-form ref="form" :model="register" label-width="100px">
                    <el-form-item :label='$t("register.name")' :required=true>
                        <el-input v-model="register.name" :placeholder='$t("register.name")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.email")' :required=true>
                        <el-input v-model="register.email" :placeholder='$t("register.email")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.password")' :required=true>
                        <el-input v-model="register.password" :placeholder='$t("register.password")' type="password"></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.re_password")' :required=true>
                        <el-input v-model="register.rePassword" :placeholder='$t("register.re_password")' type="password"></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.code")' :required=true>
                        <el-col :span="10">
                            <el-input v-model="register.code" :placeholder='$t("register.code")' ></el-input>
                        </el-col>
                        <el-col :span="10" class="ml-10">
                            <el-button type="primary" @click="onSubmit">{{$t("register.get_code")}}</el-button>
                        </el-col>
                    </el-form-item>
                    <el-form-item :label='$t("register.protocol")' :required=true>
                        <el-switch v-model="register.protocol" active-color="#13ce66" ></el-switch>
                        <el-form-item>
                            <el-link type="primary">{{$t("register.agree_protocol")}}</el-link>
                        </el-form-item>
                    </el-form-item>
                    <el-form-item>
                        <el-button type="primary" @click="onSubmit">{{$t("register.register")}}</el-button>
                        <el-form-item>
                            <el-link type="primary">{{$t("register.login")}}</el-link>
                        </el-form-item>
                    </el-form-item>
                </el-form>
            </div>
        </div>

    </div>
</template>

<script>
    export default {
        name: "Register",
        data() {
            return {
                register: {
                    name: '',
                    email: '',
                    password: '',
                    rePassword: '',
                    code: '',
                    protocol: true
                }
            }
        },
        methods: {
            onSubmit() {
                console.log('submit!');
            }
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
        background-color: #ffffff;
        border-radius: 4px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, .12), 0 0 6px rgba(0, 0, 0, .04)
    }

    h1 {
        text-align: center;
    }
</style>
```

form的```lable```和```placeholder```国际化注意要用
```:label='$t("register.name")'```
```:placeholder='$t("register.name")'```
#### 数据绑定
>当一个 Vue 实例被创建时，它将 data 对象中的所有的属性加入到 Vue 的响应式系统中。当这些属性的值发生改变时，视图将会产生“响应”，即匹配更新为新的值。

[数据绑定语法](https://v1-cn.vuejs.org/guide/syntax.html)

在data中定义需要绑定的属性。
```js
 data() {
            return {
                register: {
                    name: '',
                    email: '',
                    password: '',
                    rePassword: '',
                    code: '',
                    protocol: true
                },
            }
        }, 
```
在方法中使用时要用```this.*```。
#### 属性监听和处理 
数据提交前，要先校验数据格式是否正确，如密码长度、邮箱格式等。可以通过[侦听属性](https://cn.vuejs.org/v2/guide/computed.html)来监控输入数据。Element也有相应的[表单验证功能](https://element.eleme.cn/#/zh-CN/component/form),还可以自定义校验规则。

1. 需要校验的表单添加校验规则 ，用```:rules```指定规则。
```js
<el-form ref="form" :model="register" status-icon :rules="rules"  label-width="100px">
</el-form>
```
2. 需要校验的数据添加```prop```属性。
```js
<el-form-item :label='$t("register.name")' :required=true prop="name" >
  <el-input v-model="register.name" :placeholder='$t("register.name")'></el-input>
</el-form-item>
```
3. 返回校验规则
```js
        data() {
            return {
               rules: {
                    name: [
                        { required: true, message: this.$t("feedback.enter_name"), trigger: 'blur' },
                        { min: 3, max: 20, message: this.$t("feedback.name_length"), trigger: 'blur' }
                    ],
                }
            }
        },
```
4. 自定义校验规则
在```utils```新建```validator.js```,保存自定义校验器。
```js
import i18n from '@/locales' // 校验结果要国际化，使用i18n.t()读取值。

export function validEmail(rule, value, callback) {
    const reg = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/
    if (!reg.test(value)) {
        callback(new Error(i18n.t('feedback.email_format')));
    } else {
        callback()
    }
}
```
使用自定义校验规则
```js
  import {validEmail} from "@/utils/validator";
  data() {
            return {
               rules: {
                        email: [
                          {validator: validEmail, trigger: 'blur'}
                    ],
 
                }
            }
        },
```

5. 获取校验结果
现在```立即注册```按钮没有控制提交状态，无论有没有输入必填信息,都可以点击(本来想控制按钮状态，所以字段校验规则通过后按钮才可以点击，试了很久，没有实现，以后再实现)。 采取另外一种方式，注册方法提交数据前先获取校验结果，如果全部校验通过，在执行注册逻辑，否则提前返回。
```js
        methods: {
            doRegister(formName) {
                let fieldValid = true;
                //获取校验结果
                this.$refs[formName].validate((valid) => {
                    if (!valid) {
                        fieldValid = false;
                    }
                });

                if (!fieldValid) {
                    return false;
                }
           },

        }
```

注册页面加字段校验```index.vue```
```js
<template>
    <div class="app">
        <div class="container">
            <div class="form">
                <h1>{{$t("system.name")}}</h1>
                <el-form ref="register" :model="register" status-icon :rules="rules" label-width="100px">
                    <el-form-item :label='$t("register.name")' :required=true prop="name">
                        <el-input v-model="register.name" :placeholder='$t("register.name")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.email")' :required=true prop="email">
                        <el-input v-model="register.email" :placeholder='$t("register.email")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.password")' :required=true prop="password">
                        <el-input v-model="register.password" :placeholder='$t("register.password")'
                                  type="password"></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.re_password")' :required=true prop="rePassword">
                        <el-input v-model="register.rePassword" :placeholder='$t("register.re_password")'
                                  type="password"></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.code")' :required=true prop="code">
                        <el-col :span="10">
                            <el-input v-model="register.code" :placeholder='$t("register.code")'></el-input>
                        </el-col>
                        <el-col :span="10" class="ml-10">
                            <el-button type="primary" >{{$t("button.get_code")}}</el-button>
                        </el-col>
                    </el-form-item>
                    <el-form-item :label='$t("register.protocol")' :required=true>
                        <el-switch v-model="register.protocol" active-color="#13ce66"></el-switch>
                        <el-form-item>
                            <el-link type="primary">{{$t("register.agree_protocol")}}</el-link>
                        </el-form-item>
                    </el-form-item>
                    <el-form-item>
                        <el-button type="primary" @click="doRegister('register')">
                            {{$t("button.register")}}
                        </el-button>
                        <el-form-item>
                            <el-link type="primary">{{$t("register.login")}}</el-link>
                        </el-form-item>
                    </el-form-item>
                </el-form>
            </div>
        </div>

    </div>
</template>

<script>
    import {validEmail} from "@/utils/validator";

    export default {
        name: "Register",
        data() {
            var checkRePassword = (rule, value, callback) => {
                if (value !== this.register.password) {
                    callback(new Error(this.$t("feedback.password_not_same")))
                } else {
                    callback();
                }
            }

            return {
                register: {
                    name: '1234',
                    email: '123@123.com',
                    password: '123456',
                    rePassword: '123456',
                    code: '12345',
                    protocol: true
                },
                rules: {
                    name: [
                        {required: true, message: this.$t("feedback.enter_name"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.name_length"), trigger: 'blur'}
                    ],
                    email: [
                        {required: true, message: this.$t("feedback.enter_email"), trigger: 'blur'},
                        {min: 3, max: 30, message: this.$t("feedback.email_length"), trigger: 'blur'},
                        {validator: validEmail, trigger: 'blur'}
                    ],
                    password: [
                        {required: true, message: this.$t("feedback.enter_password"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.password_length"), trigger: 'blur'},
                    ],
                    rePassword: [
                        {required: true, message: this.$t("feedback.enter_re_password"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.password_length"), trigger: 'blur'},
                        {validator: checkRePassword, trigger: 'blur'}
                    ],
                    code: [
                        {required: true, message: this.$t("feedback.enter_code"), trigger: 'blur'},
                        {min: 4, max: 8, message: this.$t("feedback.code_length"), trigger: 'blur'},
                    ],

                }
            }
        }
        ,
        methods: {
            doRegister(formName) {
                let fieldValid = true;
                this.$refs[formName].validate((valid) => {
                    if (!valid) {
                        fieldValid = false;
                    }
                });

                if (!fieldValid) {
                    return false;
                }
                fieldValid = this.register.protocol;
                if (!fieldValid) {
                    this.$alert('', this.$t("feedback.agree_protocol"), {
                        confirmButtonText: this.$t("button.confirm") ,
                        center: true,
                    });
                    return;
                }
                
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
        background-color: #ffffff;
        border-radius: 4px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, .12), 0 0 6px rgba(0, 0, 0, .04)
    }

    h1 {
        text-align: center;
    }
</style>
```
#### 事件处理
[事件处理](https://cn.vuejs.org/v2/guide/events.html)
注册和获取验证码按钮点击后，要触发相应逻辑，处理点击事件。

使用```@cloick```监听点击事件，在script中定义```doRegister```和```getCode```方法。
```js
        methods: {
            doRegister(formName) {
              console.log("注册")
            }, 
            getCode(){
              console.log("获取验证码")
            }
        }

```
#### 倒计时按钮
注册需要发送验证码，验证码发送成功后。发送按钮要倒是时，防止重复发送。 实现思路： 使用window.setInterval()实现倒计时。开启倒计时后，按钮禁止点击,倒计时结束，清除计时器，按钮恢复到可点击状态。 代码如下。
``` js
<script>
    import {validEmail} from "@/utils/validator";

    export default {
        name: "Register",
        data() {
            return {
                countDown:{
                    sendCodeMsg: this.$t("button.get_code"),
                    totalTime: 60,
                    canClick: true
                },
           }
        }
        ,
        methods: {
            getCode() {
                //判断点击状态，点击一次后，要60后才能点，避免重复点击，改变计时器计算速度
                if (!this.countDown.canClick) {
                    return
                }
                //点击一次后，不能再点击
                this.countDown.canClick = false
                this.countDown.sendCodeMsg = this.countDown.totalTime + this.$t("button.get_code_after")
                let clock = window.setInterval(() => {
                    //倒计时
                    this.countDown.totalTime--
                    this.countDown.sendCodeMsg = this.countDown.totalTime + this.$t("button.get_code_after")
                    if (this.countDown.totalTime < 0) {
                        //清除计时器
                        window.clearInterval(clock)
                        this.countDown.sendCodeMsg =  this.$t("button.get_code")
                        this.countDown.totalTime = 60
                        //恢复到可点击状态
                        this.countDown.canClick = true
                    }
                }, 1000);
            }
        }
    }
</script>

```


#### 邮箱校验优化
获取邮箱验证码必须要输入合法的邮箱后才能获取验证码(暂时还没有想到如何根据邮箱校验结果禁用获取验证码按钮),修改下自定义有效校验器，邮箱校验成功时修改按钮状态。
```js
<template>
    <div class="app">
            <el-button type="primary" @click="getCode" :disabled="!(countDown.canClick && this.countDown.emailSate) "> {{countDown.sendCodeMsg}}</el-button>
    </div>
</template>

<script>
    export default {
        name: "Register",
        data() {
               let checkEmail = (rule,value,callback) =>{
               if (validEmail(value)) {
                   this.countDown.emailSate = true
                   callback()
               }else {
                   this.countDown.emailSate = false
                   callback(new Error(this.$t("feedback.email_format")))
               }
            }

            return {
                countDown:{
                    sendCodeMsg: this.$t("button.get_code"),
                    totalTime: 60,
                    canClick: true,
                    emailSate: false
                },
                rules: {
                   email: [
                        {required: true, message: this.$t("feedback.enter_email"), trigger: 'blur'},
                        {min: 3, max: 30, message: this.$t("feedback.email_length"), trigger: 'blur'},
                        {validator: checkEmail, trigger: 'blur'}
                    ],
                }
            }
        }
        ,
        methods: {
            getCode() {
                if (!this.countDown.canClick) {
                    return
                }
                this.countDown.canClick = false
                this.countDown.sendCodeMsg = this.countDown.totalTime + this.$t("button.get_code_after")
                let clock = window.setInterval(() => {
                    this.countDown.totalTime--
                    this.countDown.sendCodeMsg = this.countDown.totalTime + this.$t("button.get_code_after")
                    if (this.countDown.totalTime < 0) {
                        window.clearInterval(clock)
                        this.countDown.sendCodeMsg =  this.$t("button.get_code")
                        this.countDown.totalTime = 60
                        this.countDown.canClick = true
                    }
                }, 1000);
            }

        }

    }
</script>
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
#### 使用组件
注册组件详情，其他代码见[blog-vue](https://github.com/erzhiqianyi/yitian-blog/tree/master/blog-vue)
```js
<template>
    <div class="app">
        <div class="container">
            <div class="form">
                <h1>{{$t("system.name")}}</h1>
                <el-form ref="register" :model="register" status-icon :rules="rules" label-width="100px">
                    <el-form-item :label='$t("register.name")' :required=true prop="name">
                        <el-input v-model="register.name" :placeholder='$t("register.name")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.email")' :required=true prop="email">
                        <el-input v-model="register.email" :placeholder='$t("register.email")'></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.password")' :required=true prop="password">
                        <el-input v-model="register.password" :placeholder='$t("register.password")'
                                  type="password"></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.re_password")' :required=true prop="rePassword">
                        <el-input v-model="register.rePassword" :placeholder='$t("register.re_password")'
                                  type="password"></el-input>
                    </el-form-item>
                    <el-form-item :label='$t("register.code")' :required=true prop="code">
                        <el-col :span="10">
                            <el-input v-model="register.code" :placeholder='$t("register.code")'></el-input>
                        </el-col>
                        <el-col :span="5" class="ml-10">
                            <el-button type="primary" @click="getCode"
                                       :disabled="!(countDown.canClick && this.countDown.emailSate) ">
                                {{countDown.sendCodeMsg}}
                            </el-button>
                        </el-col>
                    </el-form-item>
                    <el-form-item :label='$t("register.protocol")' :required=true>
                        <el-switch v-model="register.protocol" active-color="#13ce66"></el-switch>
                        <el-form-item>
                            <el-link type="primary">{{$t("register.agree_protocol")}}</el-link>
                        </el-form-item>
                    </el-form-item>
                    <el-form-item>
                        <el-button type="primary" @click="doRegister('register')">
                            {{$t("button.register")}}
                        </el-button>
                        <el-form-item>
                            <el-link type="primary">{{$t("register.login")}}</el-link>
                        </el-form-item>
                    </el-form-item>
                </el-form>
            </div>
        </div>

    </div>
</template>

<script>
    import {validEmail} from "@/utils/validator";
    import axios from "axios";

    export default {
        name: "Register",
        data() {
            let checkRePassword = (rule, value, callback) => {
                if (value !== this.register.password) {
                    callback(new Error(this.$t("feedback.password_not_same")))
                } else {
                    callback()
                }
            }

            let checkEmail = (rule, value, callback) => {
                if (validEmail(value)) {
                    this.countDown.emailSate = true
                    callback()
                } else {
                    this.countDown.emailSate = false
                    callback(new Error(this.$t("feedback.email_format")))
                }
            }

            return {
                register: {
                    name: '1234',
                    email: '',
                    password: '123456',
                    rePassword: '123456',
                    code: '12345',
                    protocol: true
                },
                countDown: {
                    sendCodeMsg: this.$t("button.get_code"),
                    totalTime: 60,
                    canClick: true,
                    emailSate: false
                },
                rules: {
                    name: [
                        {required: true, message: this.$t("feedback.enter_name"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.name_length"), trigger: 'blur'}
                    ],
                    email: [
                        {required: true, message: this.$t("feedback.enter_email"), trigger: 'blur'},
                        {min: 3, max: 30, message: this.$t("feedback.email_length"), trigger: 'blur'},
                        {validator: checkEmail, trigger: 'blur'}
                    ],
                    password: [
                        {required: true, message: this.$t("feedback.enter_password"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.password_length"), trigger: 'blur'},
                    ],
                    rePassword: [
                        {required: true, message: this.$t("feedback.enter_re_password"), trigger: 'blur'},
                        {min: 3, max: 20, message: this.$t("feedback.password_length"), trigger: 'blur'},
                        {validator: checkRePassword, trigger: 'blur'}
                    ],
                    code: [
                        {required: true, message: this.$t("feedback.enter_code"), trigger: 'blur'},
                        {min: 4, max: 8, message: this.$t("feedback.code_length"), trigger: 'blur'},
                    ],

                }
            }
        }
        ,
        methods: {
            doRegister(formName) {
                let fieldValid = true;
                this.$refs[formName].validate((valid) => {
                    if (!valid) {
                        fieldValid = false;
                    }
                });

                if (!fieldValid) {
                    return false;
                }
                fieldValid = this.register.protocol;
                if (!fieldValid) {
                    this.$alert('', this.$t("feedback.agree_protocol"), {
                        confirmButtonText: this.$t("button.confirm"),
                        center: true,
                    });
                    return;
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
            getCode() {
                if (!this.countDown.canClick) {
                    return
                }
                this.countDown.canClick = false
                this.countDown.sendCodeMsg = this.countDown.totalTime + this.$t("button.get_code_after")
                let clock = window.setInterval(() => {
                    this.countDown.totalTime--
                    this.countDown.sendCodeMsg = this.countDown.totalTime + this.$t("button.get_code_after")
                    if (this.countDown.totalTime < 0) {
                        window.clearInterval(clock)
                        this.countDown.sendCodeMsg = this.$t("button.get_code")
                        this.countDown.totalTime = 60
                        this.countDown.canClick = true
                    }
                }, 1000);

                axios
                    .post("code", this.register.email)
                    .then(response => {
                        console.log("success")
                    })
                    .catch(error => {
                        console.log("fail");
                    });

            }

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
        background-color: #ffffff;
        border-radius: 4px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, .12), 0 0 6px rgba(0, 0, 0, .04)
    }

    h1 {
        text-align: center;
    }
</style>
```
目前只要一个注册组件，直接在```App.vue```中使用该组件，
```js
<template>
  <div id="app">
    <div>
        <Register/>
    </div>

  </div>
</template>

<script>
//引入注册组件
import Register from './views/pages/register'

export default {
  name: 'app',
  components: {
    Register
  }
}
</script>

<style>
body{
    background-color: #E4E5E6
}
</style>
```
运行项目
``` 
npm run serve
```
注册页面最终效果:
![register](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/register_pre.png?raw=true)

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

##### default config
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
发送请求时，请求不一定会成功，要统一处理返回结果，如服务器异常、网络断开、token过期、服务端返回结果统一处理。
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
    if (res.code !== 20000) {
      //请求失败，可以统一弹出提示，或自定义提示
      return Promise.reject(res.msg || 'error')
    } else {
      return res.data
    }
  },
  error => {
    //请求失败
    console.log('err' + error) // for debug
    return Promise.reject(error)
  }
)
```

## Spring Boot部分
### Reactive接口添加
[Spring WebFlux参考](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html)
Webflux可以使用Spring MVC中的注解方式，也可以用Java 8 的lambda表达式的函数式编程方式。这个项目先使用注解方式，和Spring MVC编程模型类似,可以直接使用Spring MVC相关注解。
注册接口(暂时不实现业务逻辑，只定义接口)。
```RegisterController.java```
```java
import com.erzhiqianyi.blog.payload.EmailRegisterRequest;
import com.erzhiqianyi.blog.view.auth.User;
import lombok.extern.log4j.Log4j2;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Mono;

@RestController
@RequestMapping("/api/auth")
@Log4j2
public class RegisterController {
    @PostMapping("register")
    public Mono<User> registerByEMail(@RequestBody EmailRegisterRequest request) {
        return Mono.just(new User(request));
    }

}
```
```EmailResiterRequest.java```
```java
import lombok.Data;

@Data
public class EmailRegisterRequest {
    private String name;
    private String email;
    private String password;
    private String rePassword;
    private String code;
}
```

```User.java```
```java


import com.erzhiqianyi.blog.payload.EmailRegisterRequest;
import lombok.Data;

@Data
public class User {
   private String id;

   private String name;

   private String email;

   public User() {
   }

   public User(RegisterRequest request) {
      this.id = request.getEmail();
      this.name = request.getName();
      this.email = request.getEmail();
   }
}

```
### Reactive接口单元测试
使用[WebTestClient](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/test/web/reactive/server/WebTestClient.html)进行单元测试。

```java
import com.erzhiqianyi.blog.BlogApplication;
import com.erzhiqianyi.blog.payload.EmailRegisterRequest;
import com.erzhiqianyi.blog.view.auth.User;
import lombok.extern.log4j.Log4j2;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.reactive.AutoConfigureWebTestClient;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.web.reactive.server.FluxExchangeResult;
import org.springframework.test.web.reactive.server.WebTestClient;
import reactor.core.publisher.Mono;


@SpringBootTest(classes = BlogApplication.class)
@RunWith(SpringRunner.class)
//自动配置WebTestClient
@AutoConfigureWebTestClient
@Log4j2
public class RegisterControllerTest {

    private String loginUrl;

    @Before
    public void init() {
        loginUrl = "/api/auth/register";
    }

    //自动注入，要开启注解才可以注入
    @Autowired
    private WebTestClient webTestClient;

    @Test
    public void register() {
        EmailRegisterRequest request = new EmailRegisterRequest();
        request.setCode("1234");
        request.setName("1234");
        request.setEmail("123@123.com");
        request.setPassword("1234");
        request.setRePassword("1234");
        FluxExchangeResult<User> result = webTestClient
                //发送post请求
                .post()
                //指定请求接口地址
                .uri(loginUrl)
                //添加请求参数
                .body(Mono.just(request), EmailRegisterRequest.class)
                //发送请求，得到HTTP响应 
                .exchange()
                //返回结果
                .returnResult(User.class);

        result.getResponseBody()//返回的结果为Flux<User>,要订阅才有作用
               .subscribe(user -> {
            log.info(user);
        });
    }
}
```
运行单元测试，看打印日志，会打印出返回结果。
```js
2019-07-09 07:38:32.055  INFO 7492 --- [           main] c.e.b.c.auth.RegisterControllerTest      : User(id=123@123.com, name=1234, email=123@123.com)
```
### 集成swagger
使用[swagger](https://swagger.io/)来生成Restful风格的Api文档。
#### 添加swagger依赖
本项目使用WebFlux，没有Spring Mvc，目前只有swagger3.0支持WebFlux。在pom文件中添加如下依赖。springfox-swagger-ui提供页面来访问接口和测试接口。无需自己编写页面。
``` xml
<dependency>
	<groupId>io.springfox</groupId>
	<artifactId>springfox-swagger2</artifactId>
	<version>3.0.0-SNAPSHOT</version>
</dependency
<dependency>
	<groupId>io.springfox</groupId>
	<artifactId>springfox-spring-webflux</artifactId>
	<version>3.0.0-SNAPSHOT</version>
</dependency
<dependency>
	<groupId>io.springfox</groupId>
	<artifactId>springfox-swagger-ui</artifactId>
	<version>3.0.0-SNAPSHOT</version>
</dependency
```
#### 配置swagger 
新建一个```swagger```包，存放swagger相关配置。
新建Swagger配置类```SwaggerConfig.java```
```java

@Configuration//标记为配置文件
@EnableSwagger2WebFlux //开启Swagger ,项目使用WebFlux,所以要使用WebFlux相关的注解
public class SwaggerConfig {

    //配置写在配置文件中，使用@Value注入
    @Value("${swagger.title}")
    private String title;

    @Value("${swagger.description}")
    private String description;

    @Value("${swagger.termsOfServiceUrl}")
    private String termsOfServiceUrl;

    @Value("${swagger.author}")
    private String author;

    @Value("${swagger.url}")
    private String url;

    @Value("${swagger.version}")
    private String version;

    @Value("${swagger.email}")
    private String email;


    @Value("${swagger.basePackage}")
    private String controllerPackage;

    //配置Swagger属性
    @Bean
    public Docket swaggerApi() {
        return new Docket(DocumentationType.SWAGGER_2)
                .apiInfo(swaggerApiInfo())//指定Api配置信息
                .select()
                .apis(RequestHandlerSelectors.basePackage(controllerPackage))//指定路由类所在包
                .paths(PathSelectors.any())
                .build();
    }

    private ApiInfo swaggerApiInfo() {
        return new ApiInfoBuilder().title(title)
                .description(description)
                .termsOfServiceUrl(termsOfServiceUrl)
                .contact(new Contact(author, url, email))
                .version(version)
                .build();
    }
}
```
#### 接口添加文档注解
```RegisterController.java```

```java
import com.erzhiqianyi.blog.payload.EmailRegisterRequest;
import com.erzhiqianyi.blog.swagger.SwaggerConstant;
import com.erzhiqianyi.blog.view.auth.User;
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;
import lombok.extern.log4j.Log4j2;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Mono;

@RestController
@RequestMapping("/api/auth")
@Log4j2
@Api(tags = SwaggerConstant.TAG_REGISTER)
public class RegisterController {

    @PostMapping("register/email")
    @ApiOperation(
            value = SwaggerConstant.VALUE_REGISTER_BY_EMAIL,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = User.class
    )
    public Mono<User> registerByEmail(@RequestBody EmailRegisterRequest request) {
        return Mono.just(new User(request));
    }

}
```

```User.java```

``` java
import com.erzhiqianyi.blog.payload.EmailRegisterRequest;
import com.erzhiqianyi.blog.swagger.SwaggerConstant;
import io.swagger.annotations.ApiModel;
import io.swagger.annotations.ApiModelProperty;
import lombok.Data;

@Data
@ApiModel()
public class User {
   @ApiModelProperty(value = SwaggerConstant.PROPERTY_USER_ID)
   private String id;

   @ApiModelProperty(SwaggerConstant.PROPERTY_USER_NAME)
   private String name;

   @ApiModelProperty(SwaggerConstant.PROPERTY_USER_EMAIL)
   private String email;

   public User() {
   }

   public User(EmailRegisterRequest request) {
      this.id = request.getEmail();
      this.name = request.getName();
      this.email = request.getEmail();
   }
}
```
```EmailRegisterRequest.java```
```java
import com.erzhiqianyi.blog.swagger.SwaggerConstant;
import io.swagger.annotations.ApiModel;
import io.swagger.annotations.ApiModelProperty;
import lombok.Data;

@Data
@ApiModel()
public class EmailRegisterRequest {

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_USER_NAME)
    private String name;

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_USER_EMAIL)
    private String email;

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_USER_PASSWORD)
    private String password;

    @ApiModelProperty(value = SwaggerConstant.PROPERTY_USER_RE_PASSWORD)
    private String rePassword;


    @ApiModelProperty(value = SwaggerConstant.PROPERTY_USER_CODE)
    private String code;
}
```

```SwaggerConstant.java```
```java
public interface SwaggerConstant {

    String MEDIA_JSON = "application/json";

    String TAG_LOGIN = "登录接口";

    String TAG_REGISTER = "用户注册接口";

    String VALUE_LOGIN_PASSWORD = "密码登录";

    String VALUE_LOGIN_PHONE = "手机验证码登录";

    String VALUE_LOGIN_EMAIL = "邮箱验证码登录";

    String VALUE_LOGIN_THIRD = "第三方登录";

    String VALUE_REGISTER_BY_EMAIL = "通过邮箱注册";

    String PROPERTY_USER_ID ="用户id" ;

    String PROPERTY_USER_NAME = "用户名" ;

    String PROPERTY_USER_EMAIL = "邮箱";

    String PROPERTY_USER_PASSWORD = "密码";

    String PROPERTY_USER_RE_PASSWORD = "确认密码";

    String PROPERTY_USER_CODE = "验证码";
}
```
#### 接口文档预览
运行项目，在浏览器中访问[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)查看接口文档。

![swagger preview](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/swagger_pre.PNG?raw=true)

#### 注解说明 

1.  ```Api```

给控制器添加标签信息，描述已经不推荐使用。建议给控制器添加该注解和tags，路由方法不需要再添tags。
```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Inherited
public @interface Api {
   String value() default "";

   String[] tags() default "";

   @Deprecated String description() default "";

   @Deprecated String basePath() default "";

   @Deprecated int position() default 0;

   String produces() default "";

   String consumes() default "";

   String protocols() default "";

   Authorization[] authorizations() default @Authorization(value = "");

   boolean hidden() default false;
}
```
2. ```ApiOperation```
描述接口,可以不添加tags,如果添加tags，会出现重复接口。
```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface ApiOperation {
   // 接口描述
   String value();

   String notes() default "";
  // 分类标签
   String[] tags() default "";

  //返回数据类型
   Class<?> response() default Void.class;

   String responseContainer() default "";

   String responseReference() default "";

  //请求方法
   String httpMethod() default "";

   @Deprecated int position() default 0;

   String nickname() default "";

  //返回数据格式
   String produces() default "";

  //接收数据格式
   String consumes() default "";

  //协议
   String protocols() default "";

   Authorization[] authorizations() default @Authorization(value = "");

   boolean hidden() default false;

   ResponseHeader[] responseHeaders() default @ResponseHeader(name = "", response = Void.class);

   int code() default 200;

    Extension[] extensions() default @Extension(properties = @ExtensionProperty(name = "", value = ""));

   boolean ignoreJsonView() default false;
}
```
3. ```ApiModel```
描述涉及到的对象 
```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
public @interface ApiModel {
   String value() default "";

   String description() default "";

   Class<?> parent() default Void.class;

   String discriminator() default "";

   Class<?>[] subTypes() default {};

    String reference() default "";
}
```
4. ```ApiModelProperty```
定义对象相关属性
```java
@Target({ElementType.METHOD, ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface ApiModelProperty {
   String value() default "";

   String name() default "";

   String allowableValues() default "";

   String access() default "";

   String notes() default "";

    String dataType() default "";

   boolean required() default false;

   int position() default 0;

   boolean hidden() default false;

   String example() default "";

   @Deprecated
    boolean readOnly() default false;

   AccessMode accessMode() default AccessMode.AUTO;


   String reference() default "";

   boolean allowEmptyValue() default false;

   Extension[] extensions() default @Extension(properties = @ExtensionProperty(name = "", value = ""));

    enum AccessMode {
        AUTO,
        READ_ONLY,
        READ_WRITE;
    }
}
```
