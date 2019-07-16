## 简单注册和登录
本部分实现一个简单的增删改查功能，实现用户注册和登录。涉及到的内容有
- [vo/dto/do/po迷思](vo/dto/do/po迷思)
- [参数校验](#参数校验)
    - [设置依赖](#设置依赖)
    - [基础](#基础)
        - [验证controller输入](#验证controller输入)
            - [验证RequestBody参数](#验证RequestBody参数)
            - [验证path变量](#验证path变量)
        - [常用注解](#常用注解)
    - [自定义规则](#自定义规则)
    - [统一处理校验错误](#统一处理校验错误)
- [Mono和Flux基本操作](#Mono和Flux基本操作)
## vo/dto/do/po迷思
老实说，我目前维护的几个项目vo/dto/do/po区分不明显，有2-3个项目，在我来接手之前，从数据库都视图，用的几乎都是Ibatis Genenator(对，还是用ibatis)生成的数据库表对象(大概是PO)。刚开始接手时，由于不熟悉项目，也是照前人的方式操作。但是这种方式操作起来很不方便，我有时会在PO写一些业务逻辑。那时候业务不稳定，时不时就要加个字段，用Ibatis Genenator重新生成代码后，在PO里写的业务就被覆盖了，要找下svn记录，恢复一下。这种操作不行。我想了下，可以另外再新建一个对象，业务逻辑写在这个对象里，视图用的数据也直接用这个对象，不需要用数据库对象。这样，改动了数据库字段，也不会影响已经写好的业务逻辑。但是视图直接用业务对象，返回json数据时，有些数据并不需要返回，采取的解决方案是json序列化时加上```igonre```注解，不序列化。

后来看了一些vo/dto/do/po的文章，才慢慢开始区分各种pojo。现在维护的项目主要有po、bo和vo。po是mybatis和ibatis(还有些项目没升级到mybatis ,在升级中)Genenator 生成的对象。bo对接po和vo,一部分业务逻辑写在bo里，而不是写在service方法里。简单查询的话，直接在service里将po转成vo。复杂一点的业务逻辑，po先转成vo ,处理完后，再转成vo返回给前端。

关于分层领域模型,阿里巴巴开发手册提供如下参考：
- DO（Data Object）：此对象与数据库表结构一一对应，通过 DAO 层向上传输数据源对象。
- DTO（Data Transfer Object）：数据传输对象，Service 或 Manager 向外传输的对象。
- BO（Business Object）：业务对象，由 Service 层输出的封装业务逻辑的对象。
- AO（Application Object）：应用对象，在 Web 层与 Service 层之间抽象的复用对象模型，极为贴近展示层，复用度不高。
- VO（View Object）：显示层对象，通常是 Web 向模板渲染引擎层传输的对象。
- Query：数据查询对象，各层接收上层的查询请求。注意超过 2 个参数的查询封装，禁止使用 Map 类来传
 
本项目觉得将非DO对象统一放 ```com.erzhiqianyi.blog.model```包下，DO对象放 ```com.erzhiqianyi.blog.dao.entity```包下。
参考[知乎这个回答-PO BO VO DTO POJO DAO DO这些Java中的概念分别指一些什么](https://www.zhihu.com/question/39651928/answer/499717621)

![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/vo_dto_bo_do_po.jpg?raw=true)
## 参数校验
前端提交参数前有校验参数，比如是否为空，长度，格式，避免提交无效数据。后台也要做基本校验，避免处理无效数据。
使用
### 设置依赖
项目已经引入 ```spring-boot-starter-webflux```,该项目添加了 ```hibernate-validator``` ,可以直接使用，不需要额外添加依赖。
### 基础 
校验的基础是通过注解为字段定义约束条件，然后把类传递给验证器对象，验证器对象读取注解约束，检验字段是否满足约束条件。
#### 验证controler输入 
本项目使用的 WebFlux ,不过参数校验和Spring Mvc 一样。可以验证客户端传递过来的参数。
服务端一般通过 ```@RequestBody```、```@PathVariable``` 和 ```query parameters``` 来接收请求参数。通过validator ,可以校验这三种请求方式的参数。
##### 验证RequestBody参数 
处理 ```post``` 和 ```put``` 请求时 ，通常将 ```json``` 数据放在 ```request body``` 中 ,Spring 解析请求时，把json字符串映射到一个 java 对象，按分层领域模型设计，这个对象属于 ```VO``` 对象。
```EmailRegisterRequest.java```,校验名字，邮箱，密码，验证码等字段。
```java
import com.erzhiqianyi.blog.model.MsgConstant;
import lombok.Data;

import javax.validation.constraints.Email;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

@Data
public class EmailRegisterRequest {

    @NotNull(message = MsgConstant.EMPTY_USERNAME)
    @Size(min = 3, max = 20, message = MsgConstant.USERNAME_SIZE)
    private String name;

    @NotNull(message = MsgConstant.EMPTY_EMAIL)
    @Size(min = 3, max = 20, message = MsgConstant.EMAIL_SIZE)
    @Email
    private String email;

    @NotNull(message = MsgConstant.EMPTY_USERNAME)
    @Size(min = 3, max = 20, message = MsgConstant.USERNAME_SIZE)
    private String password;

    @NotNull(message = MsgConstant.EMPTY_USERNAME)
    @Size(min = 3, max = 20, message = MsgConstant.USERNAME_SIZE)
    private String rePassword;


    @NotNull(message = MsgConstant.EMPTY_CODE)
    @Size(min = 3, max = 20, message = MsgConstant.CODE_SIZE)
    private String code;
}
```
在 controller 中读取 request body 参数并校验数据。
```RegisterController.java```
```java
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
            response = UserVo.class
    )
    public Mono<ResponseResult<UserVo>> registerByEmail(@RequestBody @Validated EmailRegisterRequest request) {
        return Mono.just(ResponseResult.success(new UserVo(request)));
    }

}
```
使用 ```@RequestBody```  从 request body 取出json 数据，转换成 ```EmailRegisterRequest``` 对象，用 ```@Validated``` 修饰输入参数，
告诉spring 要先将参数传给 validator 去校验。如果被校验对象里的字段也是一个对象，则该对象上也要加上 ```@Valid``` 注解。
```java
@Valid
private User user;
```
如果校验失败，会抛出MethodArgumentNotValidException异常，可以在路由方法中处理参数异常或者统一处理参数校验异常。推荐统一处理参数异常。

##### 验证path变量
#### 常用注解
### 自定义规则
### 统一处理校验错误
## Mono和Flux基本操作