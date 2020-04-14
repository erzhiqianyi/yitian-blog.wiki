# 集成Swagger
使用 [swagger](https://swagger.io/) 来生成Restful风格的Api文档。

- [添加swagger依赖](#添加swagger依赖)
- [配置swagger](#配置swagger)
- [接口添加文档注解](#接口添加文档注解)
- [接口文档预览](#接口文档预览)
- [注解说明](#注解说明)
- [配置header请求参数](#配置header请求参数)

## 添加swagger依赖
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
## 配置swagger 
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
## 接口添加文档注解
在接口上添加swagger 注解和相应说明即可。
```java
@RestController
@RequestMapping("/api/admin/system")
@Log4j2
@Api(tags = "系统信息")
public class SystemInfoController {

    @PostMapping("install")
    @ApiOperation(
            value = "初始化系统",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = String.class
    )
    public Mono<SystemInfoVo> installSystem() {
        return Mono.just(new SystemInfoVo("www.erzhiianyi.com","二之前一的博客"));
    }

    @GetMapping("installed")
    @ApiOperation(
            value = "验证系统是否已经初始化",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = String.class
    )
    public Mono<SystemInfoVo> verifyInstall(){
        return Mono.just(new SystemInfoVo());
    }
}
```


## 接口文档预览
运行项目，在浏览器中访问[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)查看接口文档。


## 注解说明 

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


## 配置header请求参数
有些接口需要授权才能访问，需要在 ```header``` 里配置相应参数。根据项目认证需求，配置相应参数，方便使用 ```swagger-ui``` 直接测试。
```swagger``` 的 ```Docket``` 中有一个配置全局参数的方法，可用来自定义全局参数。

配置 ```swagger``` 属性时配置 ```header``` 参数，方法如下。
```java
    @Bean
    public Docket swaggerApi() {
        ParameterBuilder authorizationHeader = new ParameterBuilder();
        authorizationHeader.name("Authorization").description("Authorization")
                .modelRef(new ModelRef("string")).parameterType("header")
                .required(false).build(); //header中Authorization的参数非必填，传空也可以
        List<Parameter> parameterList = Stream.of(authorizationHeader.build()).collect(toList());

        return new Docket(DocumentationType.SWAGGER_2)
                .apiInfo(swaggerApiInfo())//指定Api配置信息
                .select()
                .apis(RequestHandlerSelectors.basePackage(controllerPackage))//指定路由类所在包
                .paths(PathSelectors.any())
                .build()
                .globalOperationParameters(parameterList);
    }

```

