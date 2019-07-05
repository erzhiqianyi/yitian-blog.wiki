## 项目初始化
新建一个空白的vue项目和spring-boot项目
### vue初始化
使用[vue cli3](https://cli.vuejs.org/zh/guide/)创建vue项目。如果还没有安装```vue cli3``` ,先安装```vue cli3```。
```
npm install -g @vue/cli
```
查看安装版本。
```
vue --version
```
#### 新建项目 
```
vue create blog-vue
```
项目配置可以使用默认配置。

项目目录结构
```
blog-vue
├─ node_modules 安装的依赖包
├─ public 存放静态资源，该目录下的静态资源会被复制到输出目录中（默认输出目录为dist）,不经过 webpack。需要通过绝对路径来引用它们。
│  ├─ favicon.ico 浏览器首段图标 
│  └─ index.html index 文件
├─ src 代码
│  ├─ assets 静态资源，如图片、图标、字体等
│       └─ logo.png
│  ├─ components  公共组件
│       └─ HelloWorld.vue
│  ├─ App.vue 路由组件的顶层路由
│  ├─ main.js vue入口文件
├─ babel.config.js  babel配置
├─ package-lock.json 锁定安装时的包的版本号,保证依赖一致
├─ package.json 定义项目所需要的各种模块，以及项目的配置信息，npm install下载所需的模块
```
初始项目依赖较少，package.json的dependencies为所需依赖。

```js
{
  "name": "blog-vue",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "serve": "vue-cli-service serve",
    "build": "vue-cli-service build",
    "lint": "vue-cli-service lint"
  },
  "dependencies": {
    "core-js": "^2.6.5",
    "vue": "^2.6.10"
  },
  "devDependencies": {
    "@vue/cli-plugin-babel": "^3.9.0",
    "@vue/cli-plugin-eslint": "^3.9.0",
    "@vue/cli-service": "^3.9.0",
    "babel-eslint": "^10.0.1",
    "eslint": "^5.16.0",
    "eslint-plugin-vue": "^5.0.0",
    "vue-template-compiler": "^2.6.10"
  },
  "eslintConfig": {
    "root": true,
    "env": {
      "node": true
    },
    "extends": [
      "plugin:vue/essential",
      "eslint:recommended"
    ],
    "rules": {},
    "parserOptions": {
      "parser": "babel-eslint"
    }
  },
  "postcss": {
    "plugins": {
      "autoprefixer": {}
    }
  },
  "browserslist": [
    "> 1%",
    "last 2 versions"
  ]
}
```
依赖只有z[core-js](https://github.com/zloirock/core-js)和[vue](https://cn.vuejs.org/index.html)。

#### 添加Element插件
使用[Element插件](https://github.com/ElementUI/vue-cli-plugin-element)安装Element。
```
cd blog-vue
vue add element
```
使用默认配置添加element。
添加成功后提示添加的内容。
```js
added 8 packages in 6.888s
⚓  Running completion hooks...

✔  Successfully invoked generator for plugin: vue-cli-plugin-element
   The following files have been updated / added:

     .gitignore
     README.md
     babel.config.js
     package-lock.json
     package.json
     public/favicon.ico
     public/index.html
     src/App.vue
     src/assets/logo.png
     src/components/HelloWorld.vue
     src/main.js
     src/plugins/element.js

   You should review these changes with git diff and commit them. 
```
查看package.json,多了element-ui。
```js
 "dependencies": {
    "core-js": "^2.6.5",
    "element-ui": "^2.4.5",
    "vue": "^2.6.10"
  },
``` 
package.json中有```dependencies```和```devDependencies```两个属性，
```devDependencies```是开发中需要用到的依赖，比如```eslint```,用来检查代码质量，减少bug。

#### 运行项目
项目创建后可以直接运行，预览初始项目效果。
```
npm run serve
```
效果如下：

![hello vue](https://raw.githubusercontent.com/erzhiqianyi/spring-boot-vue-blog/master/image/hello.PNG)

#### 在WebStorm中运行项目
如果用WebStorm开发，可以直接用WebStorm运行项目，不用使用命令行。

点击```Add Configuration```,添加配置。

![add Configuration](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/webstorm_add_config.png?raw=true)

添加```npm```,并指定运行脚步为```serve```,保存配置。

![ config npm](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/webstorm_add_npm.png?raw=true)

运行项目，项目在8080端口成功启动。

![ npm run](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/webstorm_run_app.png?raw=true)

在package.json中，指定了```serve```对应的脚本为```vue-cli-service serve``` 

```vue-cli-service serve```还可以指定配置
```
用法：vue-cli-service serve [options] [entry]

选项：

  --open    在服务器启动时打开浏览器
  --copy    在服务器启动时将 URL 复制到剪切版
  --mode    指定环境模式 (默认值：development)
  --host    指定 host (默认值：0.0.0.0)
  --port    指定 port (默认值：8080)
  --https   使用 https (默认值：false)
```
添加```--open```,每次运行项目时自动打开浏览器预览项目。
```js
  "scripts": {
    "serve": "vue-cli-service serve --open",
    "build": "vue-cli-service build",
    "lint": "vue-cli-service lint"
  },
```
#### Element插件如何起作用
执行安装Element插件命令后，
```js
vue add element
```
```src```目录下多了一个```plugins```目录
```
blog-vue
├─ src 代码
│  ├─ plugins 插件
|       ├─ element.js element插件
```
```element.js```

```js
import Vue from 'vue'
import Element from 'element-ui'
import 'element-ui/lib/theme-chalk/index.css'
//全局注入Element插件，作为全局组件，不需要在每个组件文件中都import插件
Vue.use(Element)
```

```main.js```引入了相应插件。
```js
import Vue from 'vue'
import App from './App.vue'
import './plugins/element.js'

Vue.config.productionTip = false

new Vue({
  render: h => h(App),
}).$mount('#app')
```

使用了vue.use()注册插件之后就可以在所有的vue文件中使用Element。

### SpringBoot Init
在[https://start.spring.io/](https://start.spring.io/)新建一个spring boot项目，使用maven管理项目。添加lombok和Spring Reactive Web依赖，其他依赖用到再添加。

pom 文件如下
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.1.6.RELEASE</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.erzhiqianyi</groupId>
	<artifactId>spring-boot-blog</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>sprint boot blog</name>
	<description>a blog based on spring boot  </description>

	<properties>
		<java.version>10</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webflux</artifactId>
		</dependency>

		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>io.projectreactor</groupId>
			<artifactId>reactor-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>

</project>
```
项目结构如下
```
spring-boot-blog
├─ src 源代码目录
│  ├─ main 
│       ├─ java java代码目录
│       ├─ resources 资源文件
│           ├─  application.properties默认配置文件
│  ├─ test  测试目录
│       ├─ java 测试java代码目录
├─ pom.xml project object model，项目对象模型

```
在idea中打开项目，运行BlogApplication的main函数，执行该方法，即可运行项目。
