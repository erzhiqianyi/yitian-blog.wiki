## 登录功能
写一个登录下页面，使用路由来进行页面之间的跳转,封装http请求，使用mock数据模拟接口操作。
服务端暂时只写接口，不实现具体逻辑(我在想，这个时间节点2019年7月9日，是否要用WebFlux,还是使用传统的Spring MVC?)。
本部分涉及的内容有：
- [vue部分](#vue部分)
    - [登录页面实现](#登录页面实现)
    - [路由](#路由)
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
##### 使用 router
从登录页面跳转到注册页面

从注册跳转到登录页面

##### router-view 
>用 Vue.js + Vue Router 创建单页应用，是非常简单的。使用 Vue.js ，我们已经可以通过组合组件来组成应用程序，当你要把 Vue Router 添加进来，我们需要做的是，将组件 (components) 映射到路由 (routes)，然后告诉 Vue Router 在哪里渲染它们。

router-view的作用就是告诉Vue Router渲染组件的地方。```router-view```还可以嵌套```router-view```,实现多种组合。


## Login 
login page and interface。
目前还没有设计数据结构和数据库，不做实际的登录功能，只写下页面效果和定义登录接口。
### login page 
在src目录下新建一个目录"views"，用来存放所有的路由组件,再新建一个pages来存放单独（没有其他页面结构）的路由组件，
```
blog
├─ src 代码
│  ├─ views 所有路由组件
│       └─ pages
│            └─ login
│                 └─ index.vue 登录路由

```
#### vue page structure 
```js
<template>
//组件 一个tempalte只能有一个根div组件
</template>

<script>
//脚本
</script>

<style scoped>
//样式
</style>
```
#### used components
##### simple-line-icons
Simple line icons with CSS, SAAS, LESS & Web-fonts files. 

把依赖加到package.json的dependencies中，depencies为生产环境需要的依赖，devDependencies为开发环境需要的依赖，开发环境需要构建工具，生产环境不需要。

这个依赖主要是一些icon,指定元素class即可使用相应的icon。
如
```html
<i class="icon-user"></i>
```
元素效果如下
![hello vue](https://github.com/erzhiqianyi/spring-boot-vue-blog/blob/master/image/simple-line-pre.PNG?raw=true)

在App.vue的style标签中引入```simple-line-icons```
```js
<style  lang="scss">
$simple-line-font-path: '~simple-line-icons/fonts/';
@import '~simple-line-icons/scss/simple-line-icons.scss';
</style>
```
##### BootstrapVue 
- [Layout and grid system](https://bootstrap-vue.js.org/docs/components/layout/#rows-b-row-and-b-form-row)
	- b-container
	- b-row
	- b-form-row
	- b-col
- [Cards](https://bootstrap-vue.js.org/docs/components/card/#comp-ref-b-card)
	- b-card
	- b-bard-body

#### i18n
使用[vue-i18n](https://github.com/kazupon/vue-i18n)实现国际化。我觉得即使不需要国际化，也可以引入，提取所有汉字，避免写死。
##### install 
在package.json中添加[vue-i18n](https://www.npmjs.com/package/vue-i18n)和[js-cookie](https://www.npmjs.com/package/js-cookie)。执行
```
npm install
```
##### register i18n
在src目录下新建目录"lang"，用来存放语言文件。
```
blog
├─ src 代码
│  ├─ lang 语言包
│      └─ index.js 
│      └─ en.js 英语语言包
│      └─ zh.js 中文语言包
```
如果需要其他语言，添加相应的文件，并在index.js注册。
index.js代码
```js
import Vue from 'vue'
import VueI18n from 'vue-i18n'

// 引入自定义语言文件
import enLocale from './en'
import zhLocale from './zh'
import Cookies from 'js-cookie'

Vue.use(VueI18n)

//定义message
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
  // options: en | zh | es
  locale: getLanguage(),
  // set locale messages
  messages
})

// get lang from cookie, default return zh
export function getLanguage() {
  const chooseLanguage = Cookies.get('language')
  if (chooseLanguage) return chooseLanguage

  return 'zh'
}

export default i18n
```

在main.js中注册lang
```js
import i18n from './lang' // internationalization

new Vue({
  i18n ,
  render: h => h(App),
}).$mount('#app')
```
##### user i18n
使用$t('VALUE')来提取相应语言,在html中要用{{}}将值包装起来。
```js
// html 需要使用 {{}} 将 name包装起来
{{$t('name')}}

// js
$t('name')
```

#### use login page
在App.vue中引入Login.vue ,并注册,把Login.vue当作组件使用。
App.vue代码
```js
<template>
  <div id="app">
    <Login/>
  </div>
</template>

<script>
import Login from './views/pages/login'

export default {
  name: 'app',
  components: {
    Login
  }
}
</script>

<style  lang="scss">
$simple-line-font-path: '~simple-line-icons/fonts/';
@import '~simple-line-icons/scss/simple-line-icons.scss';

@import 'assets/scss/style';
</style>
```
main.js 代码
```js
import '@babel/polyfill'
import 'mutationobserver-shim'
import Vue from 'vue'
import './plugins/bootstrap-vue'
import App from './App.vue'
import i18n from './lang' // internationalization

new Vue({
  i18n ,
  render: h => h(App),
}).$mount('#app')


```
运行项目
![Login page ](https://github.com/erzhiqianyi/spring-boot-vue-blog/blob/master/image/login_pre.png?raw=true)

#### login page detail
##### data bind
>当一个 Vue 实例被创建时，它将 data 对象中的所有的属性加入到 Vue 的响应式系统中。当这些属性的值发生改变时，视图将会产生“响应”，即匹配更新为新的值。

账号输入框和密码输入框需要相应的属性,在index.vue中，定义登录需要的数据。
```js
export default {
  name: "Login",
  data() {
    return {
      username: "",
      password: ""
    };
  },
};

```

输入框绑定相应数据。用v-model指令绑定data中的属性。
```js
<b-form-input
  type="text"
  class="form-control"
  :placeholder="$t('login.username')"
  autocomplete="username email"
  v-model.trim="username" //绑定username属性
/>
 
<b-form-input
  type="password"
  class="form-control"
  :placeholder="$t('login.password')"
  autocomplete="current-password"
  v-model.trim="password" //绑定password属性
/>
```

##### Event Handling
使用@cloick监听点击事件，在script中定义login方法
```js
<b-button variant="primary" class="px-4" @click="login">{{$t('login.login')}}</b-button>
```
```js
<script>
export default {
  name: "Login",
  methods: {
    login: function() {
		console.log("login method")
    }
  }
};
</script>
```
##### Computed Properties and Watchers
账号和密码需要校验长度和强度，可以通过[侦听属性](https://cn.vuejs.org/v2/guide/computed.html)来监控输入数据。这里使用[bootstrap-vue的Validation state feedback](https://bootstrap-vue.js.org/docs/components/form-group/)校验数据。
```js
  <b-form-group
    id="usernameLabel"
    label-for="username"
    :invalid-feedback="usernameInvalidFeedback"
    :state="usernameState"
  >
    <b-input-group class="mb-3">
      <b-input-group-prepend>
        <b-input-group-text>
          <i class="icon-user"></i>
        </b-input-group-text>
      </b-input-group-prepend>
      <b-form-input
        id="username"
        type="text"
        class="form-control"
        :placeholder="$t('login.username')"
        :state="usernameState"
        autocomplete="username email"
        v-model.trim="username"
      />
    </b-input-group>
  </b-form-group>
  <b-form-group
    id="passwordLabel"
    label-for="username"
    :invalid-feedback="passwordInvalidFeedback"
    :state="passwordState"
  >
	<b-input-group class="mb-4">
		<b-input-group-prepend>
		<b-input-group-text>
		   <i class="icon-lock"></i>
		</b-input-group-text>
		</b-input-group-prepend>
		    <b-form-input
		        id="password"
		        type="password"
		        class="form-control"
		        :placeholder="$t('login.password')"
		        :state="passwordState"
		        autocomplete="current-password"
		        v-model.trim="password"
		        />
	</b-input-group>
</b-form-group>
```
在computed中计算状态
```js
<script>
import { validSize } from "@/utils/validate";
export default {
  name: "Login",
  computed: {
    usernameState() {
      return (
        validSize(this.username, 3, 20, this.$t("login.username")).length === 0
      );
    },
    usernameInvalidFeedback() {
      return validSize(this.username, 3, 20, this.$t("login.username"));
    },
    passwordState() {
      return (
        validSize(this.password, 6, 30, this.$t("login.password")).length === 0
      );
    },
    passwordInvalidFeedback() {
      return validSize(this.password, 6, 30, this.$t("login.password"));
    }
  },
};
</script>
```

##### send http reqest
使用[axios](https://github.com/axios/axios/projects)发送http请求,在package.json中添加axios依赖。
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
### login interface

#### use swagger
使用[swagger](https://swagger.io/)来生成Restful风格的Api文档。
- 添加swagger依赖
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
- 配置swagger 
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
- 添加接口
1. ```AuthController.java```

```java
@RestController
@RequestMapping("/api/auth")
@Log4j2
@Api(tags =SwaggerConstant.TAG_LOGIN)
public class AuthLoginController {

    @PostMapping("login/password")
    @ApiOperation(
            value = SwaggerConstant.VALUE_LOGIN_PASSWORD,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = User.class
    )
    public Mono<User> loginByPassWord(String username, String password) {
        return Mono.just(new User());
    }

    @PostMapping("login/phone")
    @ApiOperation(
            value = SwaggerConstant.VALUE_LOGIN_PHONE,
            consumes = SwaggerConstant.MEDIA_JSON, produces = SwaggerConstant.MEDIA_JSON,
            response = User.class
    )
    public Mono<User> loginByPhone(String phone) {
        return Mono.just(new User());
    }

    @PostMapping("login/email")
    @ApiOperation(
            value = SwaggerConstant.VALUE_LOGIN_EMAIL,
            consumes = SwaggerConstant.MEDIA_JSON, produces = SwaggerConstant.MEDIA_JSON,
            response = User.class
    )
    public Mono<User> loginByEmail(String email) {
        return Mono.just(new User());
    }


    @PostMapping("login/third")
    @ApiOperation(
            value = SwaggerConstant.VALUE_LOGIN_THIRD,
            consumes = SwaggerConstant.MEDIA_JSON, produces = SwaggerConstant.MEDIA_JSON,
            response = User.class
    )
    public Mono<User> loginByThird(String token) {
        return Mono.just(new User());
    }

}
```

2. ```User.java```

``` java
@Data
@ApiModel()
public class User {
   @ApiModelProperty(SwaggerConstant.PROPERTY_USER_ID)
   private String id;

   @ApiModelProperty(SwaggerConstant.PROPERTY_USER_NAME)
   private String name;
}
```

3. ```SwaggerConstant.java```
```java
public interface SwaggerConstant {

    String MEDIA_JSON = "application/json";

    String TAG_LOGIN = "登录接口";

    String VALUE_LOGIN_PASSWORD = "密码登录";

    String VALUE_LOGIN_PHONE = "手机验证码登录";

    String VALUE_LOGIN_EMAIL = "邮箱验证码登录";

    String VALUE_LOGIN_THIRD = "第三方登录";


    String PROPERTY_USER_ID ="用户id" ;

    String PROPERTY_USER_NAME = "用户名" ;
}
```
- 接口文档预览
运行项目，在浏览器中访问[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)查看接口文档。

![swagger preview](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/swagger_pre.PNG?raw=true)

- 注解说明 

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
## 代码Tag
代码tag标签为```v0.1```
```
git checkout v0.1
```