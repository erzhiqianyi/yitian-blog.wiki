# WebFlux基础
[Spring WebFlux参考](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html)

- [判断Web类型](#判断Web类型)
- [添加Reactive接口](#添加Reactive接口)

## 判断Web类型 
```Spring boot``` 判断 ```WebApplicationType``` 算法  
- 如果有 ```Spring MVC``` ,则使用 ```
AnnotationConfigServletWebServerApplicationContext```

- 如果没有 ```Spring Mvc```,有 ```Spring WebFlux``` ，则使用 ```AnnotationConfigReactiveWebServerApplicationContext```
- 都没有，则使用 ```AnnotationConfigApplicationContext```

## 添加Reactive接口
Webflux可以使用Spring MVC中的注解方式，也可以用Java 8 的lambda表达式的函数式编程方式。先使用注解方式，和Spring MVC编程模型类似,直接使用Spring MVC相关注解。

添加判断系统是否已经初始化接口

```java
@RestController
@RequestMapping("/api/admin/system")
@Log4j2
@Api(tags = "系统信息")
public class SystemInfoController {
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

启动项目用，访问接口
```js
http://localhost:8080/api/admin/system/installed
```
返回结果
```
{}
```
