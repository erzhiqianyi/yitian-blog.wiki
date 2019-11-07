# 博客管理服务端

博客前后端分离, 服务端使用 ```spring-boot``` , ```web  ``` 采用 ```Spring Reactive Web``` ,和 ```Spring Web mvc``` 有些差别。
- [spring-boot](https://spring.io/)
- [Web Reactive Framework](https://docs.spring.io/spring-framework/docs/5.0.0.M1/spring-framework-reference/html/web-reactive.html)
## 目录
- [新建spring-boot项目](#新建spring-boot项目)
- [集成swagger](#集成swagger)
    - [集成swagger](#集成swagger)
    - [添加swagger依赖](#添加swagger依赖)
    - [配置swagger](#配置swagger)
    - [接口添加文档注解](#接口添加文档注解)
    - [接口文档预览](#接口文档预览)
    - [注解说明](#注解说明)

## 新建spring-boot项目

在[https://start.spring.io/](https://start.spring.io/)新建一个 ```spring boot``` 项目，使用 ```maven``` 管理项目。添加 ```lombok```, ```Spring Reactive Web``` 和 ```Spring Boot Actuator Starter``` 依赖，其他依赖用到再添加。

```pom``` 文件如下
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
	<name>yitian</name>
	<description>yitian blog </description>

	<properties>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webflux</artifactId>
		</dependency>

        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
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


## 集成swagger
使用 [swagger](https://swagger.io/) 来生成Restful风格的Api文档。
### 添加swagger依赖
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
### 配置swagger 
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
配置文件信息  ```application.yml```
```yml
swagger:
  title: 一天博客系统接口文档
  description: 一天博客系统接口文档
  termsOfServiceUrl: https://github.com/erzhiqianyi/spring-boot-vue-blog
  author: 二之前一
  url: www.erzhiqianyi.com
  version: 1.0
  email: erzhiqianyi@gmail.com
  basePackage:  com.erzhiqianyi.yitian
```
### 接口添加文档注解



### 接口文档预览
运行项目，在浏览器中访问[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)查看接口文档。


### 注解说明 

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

