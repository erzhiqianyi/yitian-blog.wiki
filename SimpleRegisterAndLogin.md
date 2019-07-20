## 简单注册和登录
本部分实现一个简单的增删改查功能，实现用户注册和登录。涉及到的内容有
- [vo/dto/do/po迷思](vo/dto/do/po迷思)
- [参数校验](#参数校验)
    - [设置依赖](#设置依赖)
    - [基础](#基础)
        - [验证controller输入](#验证controller输入)
            - [验证RequestBody参数](#验证RequestBody参数)
            - [验证path变量](#验证path变量)
            - [验证query参数](#验证query参数)
        - [常用注解](#常用注解)
    - [自定义规则](#自定义规则)
    - [分组校验](#分组校验)
    - [统一处理校验错误](#统一处理校验错误)
- [用户增删改查](#用户增删改查)
    - [用户表修改](#用户表修改)
    - [模拟注册](#模拟注册)
    - [模拟登录](#模拟登录)
    - [模拟删除](#模拟删除)
    - [模拟修改](#模拟修改)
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
前端提交参数前有校验参数，比如是否为空，长度，格式，避免提交无效数据。后台也要做基本校验，避免处理无效数据。注意参数校验不要参与业务逻辑，只做校验。本部分参考文章[All You Need To Know About Bean Validation With Spring Boot](https://reflectoring.io/bean-validation-with-spring-boot/)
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
如果校验失败，会抛出MethodArgumentNotValidException异常，可以在路由方法中处理参数异常或者统一处理参数校验异常。推荐统一处理参数异常。Spring 默认会把 MethodArgumentNotValidException 异常转为400，未通过的校验如下(未处理异常) ,状态码为400。校验通过，则走正常的业务逻辑。
```json
{
"timestamp": "2019-07-16T12:38:17.633+0000",
"path": "/api/auth/login/password",
"status": 400,
"error": "Bad Request",
"message": "Validation failed for argument at index 0 in method: public reactor.core.publisher.Mono<com.erzhiqianyi.blog.model.vo.ResponseResult<com.erzhiqianyi.blog.model.vo.auth.UserVo>> com.erzhiqianyi.blog.controller.auth.LoginController.registerByEmail(com.erzhiqianyi.blog.model.vo.auth.PasswordLoginRequest), with 1 error(s): [Field error in object 'passwordLoginRequest' on field 'password': rejected value []; codes [Size.passwordLoginRequest.password,Size.password,Size.java.lang.String,Size]; arguments [org.springframework.context.support.DefaultMessageSourceResolvable: codes [passwordLoginRequest.password,password]; arguments []; default message [password],20,3]; default message [密码长度为 3 到 20 个字符]] ",
"errors":[
{"codes":["Size.passwordLoginRequest.password", "Size.password", "Size.java.lang.String", "Size" ], "arguments":[{"codes":["passwordLoginRequest.password"}
]
}
```

##### 验证path变量
path变量不用验证是否为空，如果path变量为空，则不会走到这个路由。直接在Controller方法参数上加上注解约束,类要加上 ```@Validated``` 注解
如获取邮箱验证码。将邮箱作为path变量传入。
```java
import com.erzhiqianyi.blog.model.MsgConstant;
import com.erzhiqianyi.blog.model.vo.ResponseResult;
import com.erzhiqianyi.blog.swagger.SwaggerConstant;
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;
import lombok.extern.log4j.Log4j2;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Mono;

import javax.validation.constraints.Email;
import javax.validation.constraints.Size;

@RestController
@RequestMapping("/api/auth")
@Log4j2
@Api(tags = SwaggerConstant.TAG_VERIFY_CODE)
@Validated
public class VerifyCodeController {
    @GetMapping("code/email/{email}")
    @ApiOperation(
            value = SwaggerConstant.VALUE_EMAIL_CODE,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = Boolean.class
    )
    public Mono<ResponseResult<Boolean>> registerByEmail(
            @PathVariable("email")
            @Size(min = 3, max = 20, message = MsgConstant.EMAIL_SIZE)
            @Email(message = MsgConstant.EMAIL_WRONG_FORMAT)
            String email) {
        return Mono.just(ResponseResult.success(Boolean.TRUE));
    }
}
```
path 变量校验失败抛出的异常为 ```ConstraintViolationException``` ,spring 默认转成500。返回结果如下:
```json
{
"timestamp": "2019-07-16T13:30:46.763+0000",
"path": "/api/auth/code/email/e343",
"status": 500,
"error": "Internal Server Error",
"message": "registerByEmail.email: 邮箱格式不正确"
}
```
可以在controller 里增加自定义异常处理，或者统一处理该异常。

##### 验证query参数
query 参数校验和path 参数校验类似，也是在Controller方法上加注解约束，类要加上```@Validated``` 注解,校验失败抛出的异常也是```ConstraintViolationException``` 。

也可以用query 参数来获取验证码。
```java
import com.erzhiqianyi.blog.model.MsgConstant;
import com.erzhiqianyi.blog.model.vo.ResponseResult;
import com.erzhiqianyi.blog.swagger.SwaggerConstant;
import io.swagger.annotations.Api;
import io.swagger.annotations.ApiOperation;
import lombok.extern.log4j.Log4j2;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Mono;

import javax.validation.constraints.Email;
import javax.validation.constraints.Size;

@RestController
@RequestMapping("/api/auth")
@Log4j2
@Api(tags = SwaggerConstant.TAG_VERIFY_CODE)
@Validated
public class VerifyCodeController {
    
    @GetMapping("/code/email")
    @ApiOperation(
            value = SwaggerConstant.VALUE_EMAIL_CODE,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = Boolean.class
    )
    public Mono<ResponseResult<Boolean>> registerByEmail(
            @RequestParam("email")
            @Size(min = 3, max = 20, message = MsgConstant.EMAIL_SIZE)
            @Email(message = MsgConstant.EMAIL_WRONG_FORMAT)
                    String email) {
        return Mono.just(ResponseResult.success(Boolean.TRUE));
    }
}
```
校验失败结果
```json
{
"timestamp": "2019-07-16T13:41:16.652+0000",
"path": "/api/auth/code/email",
"status": 500,
"error": "Internal Server Error",
"message": "registerByEmail.email: 邮箱格式不正确"
}
```
#### 常用注解
```java
@Null    被注释的元素必须为 null
@NotNull    被注释的元素必须不为 null
@AssertTrue    被注释的元素必须为 true
@AssertFalse    被注释的元素必须为 false
@Min(value)    被注释的元素必须是一个数字，其值必须大于等于指定的最小值
@Max(value)    被注释的元素必须是一个数字，其值必须小于等于指定的最大值
@DecimalMin(value)    被注释的元素必须是一个数字，其值必须大于等于指定的最小值
@DecimalMax(value)    被注释的元素必须是一个数字，其值必须小于等于指定的最大值
@Size(max, min)    被注释的元素的大小必须在指定的范围内
@Digits (integer, fraction)    被注释的元素必须是一个数字，其值必须在可接受的范围内
@Past    被注释的元素必须是一个过去的日期
@Future    被注释的元素必须是一个将来的日期
@Pattern(value)    被注释的元素必须符合指定的正则表达式
```
##### ```@Valid``` 和 ```@Validated``` 的区别
```Valid.java```
```java
@Target({ METHOD, FIELD, CONSTRUCTOR, PARAMETER, TYPE_USE })
@Retention(RUNTIME)
@Documented
public @interface Valid {
}
```

```Validated.java```
```java
package org.springframework.validation.annotation;

@Target({ElementType.TYPE, ElementType.METHOD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Validated {

	/**
	 * Specify one or more validation groups to apply to the validation step
	 * kicked off by this annotation.
	 * <p>JSR-303 defines validation groups as custom annotations which an application declares
	 * for the sole purpose of using them as type-safe group arguments, as implemented in
	 * {@link org.springframework.validation.beanvalidation.SpringValidatorAdapter}.
	 * <p>Other {@link org.springframework.validation.SmartValidator} implementations may
	 * support class arguments in other ways as well.
	 */
	Class<?>[] value() default {};

}
```
```@Valid```是 ```javax.validation```里的,不能用在类级别。
```@Validated``` 是 ```@Valid``` 的一次封装，是Spring提供的校验机制使用。```@Validated``` 提供分组功能,可以用在类级别。

### 自定义规则
可以自定义校验器或 ```@Pattern(value)```注解自定义校验规则。
比如校验 IP 地址 ,自定义一个校验器，校验 IP 。 
新建一个 ```IpAddress``` 注解类
```java
import javax.validation.Constraint;
import javax.validation.Payload;
import java.lang.annotation.Documented;
import java.lang.annotation.Retention;
import java.lang.annotation.Target;

import static java.lang.annotation.ElementType.FIELD;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Target({ FIELD })
@Retention(RUNTIME)
@Constraint(validatedBy = IpAddressValidator.class)
@Documented
public @interface IpAddress {
    String message() default "{IpAddress.invalid}";

    Class<?>[] groups() default { };

    Class<? extends Payload>[] payload() default { };

}
```
自定义注解约束需要满足的条件：
- ```message``` 指向 ```ValidationMessages.properties```文件中一个参数key。
- ```groups``` 允许在不同校验器情况下有不同的校验约束
- ```payload``` 允许一些额外参数传递给校验器
- ```@Constraint``` 注解指向实现了 ```ConstraintValidator``` 接口的```Validator``` 

```IpAddressValidator``` 实现
```java
import javax.validation.ConstraintValidator;
import javax.validation.ConstraintValidatorContext;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class IpAddressValidator implements ConstraintValidator<IpAddress, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        Pattern pattern =
                Pattern.compile("^([0-9]{1,3})\\.([0-9]{1,3})\\.([0-9]{1,3})\\.([0-9]{1,3})$");
        Matcher matcher = pattern.matcher(value);
        try {
            if (!matcher.matches()) {
                return false;
            } else {
                for (int i = 1; i <= 4; i++) {
                    int octet = Integer.valueOf(matcher.group(i));
                    if (octet > 255) {
                        return false;
                    }
                }
                return true;
            }
        } catch (Exception e) {
            return false;
        }
    }
}

```
自定义约束注解使用方式和内置的注解使用方式一样。
### 分组校验
如果不同方法使使用同一个对象，可能会触发不同的校验情况，比如新增的时候，不需要校验编号，而更新时可能需要编号不能为空。
注解中有个groups字段，用来指定分组。
### 统一处理校验错误
处理校验异常有三种方式
- 在controller方法中使用 ```BindingResult``` ，在方法里处理校验结果
- 在Controller里处
- 全局切面处理 Controller 级别的 ```ConstraintViolationExceptions``` 异常和Request body级别的```MethodArgumentNotValidExceptions``` 异常。

推荐使用全局切面处理 Controller 级别的异常。

项目使用 ```WebFlux``` , ```MethodArgumentNotValidExceptions``` 要用```WebExchangeBindException``` 代替。返回结果为 ```Mono```
```WebExchangeBindExceptionHandler.java```
```java
import com.erzhiqianyi.blog.model.vo.ResponseResult;
import org.springframework.http.HttpStatus;
import org.springframework.validation.BindingResult;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.bind.support.WebExchangeBindException;
import reactor.core.publisher.Mono;

@RestControllerAdvice
public class WebExchangeBindExceptionHandler {
    @ResponseStatus(value = HttpStatus.OK, reason = "Resource not found")
    @ExceptionHandler(WebExchangeBindException.class)
    public Mono<ResponseResult> methodArgumentNotValidException(WebExchangeBindException ex) {
        return Mono.just(ex)
                .map(WebExchangeBindException::getBindingResult)
                .map(BindingResult::getFieldError)
                .map(FieldError::getDefaultMessage)
                .map(message -> ResponseResult.badRequest(message));
    }
}
```

```ConstraintViolationExceptionHandler.java```
```java
import com.erzhiqianyi.blog.model.vo.ResponseResult;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import reactor.core.publisher.Mono;

import javax.validation.ConstraintViolationException;

@RestControllerAdvice
public class ConstraintViolationExceptionHandler {
    @ResponseStatus(value = HttpStatus.OK, reason = "Resource not found")
    @ExceptionHandler(ConstraintViolationException.class)
    public Mono<ResponseResult> methodArgumentNotValidException(ConstraintViolationException ex) {
        return Mono.just(ex)
                .map(ConstraintViolationException::getConstraintViolations)
                .map(constraintViolations -> constraintViolations.stream().findFirst().get())
                .map(constraintViolation -> ResponseResult.badRequest(constraintViolation.getMessage()));
    }
}
```
## 用户增删改查
实现用户增删改查接口，并和前端对接。
### 用户表修改
用户表添加一个状态字段，表示用户状态。使用 ```ALTER``` 修改表结构。
```sql
ALTER  TABLE user  ADD status varchar(20) NOT NULL COMMENT '用户状态'
```

查看表结构 
```sql
show create table user;
```

```sql
 CREATE TABLE `user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL COMMENT '用户名',
  `email` varchar(50) NOT NULL COMMENT '邮箱',
  `password` varchar(300) NOT NULL COMMENT '密码',
  `create_at` bigint(13) NOT NULL,
  `update_at` bigint(13) NOT NULL,
  `create_by` int(11) NOT NULL,
  `update_by` int(11) NOT NULL,
  `status` varchar(20) NOT NULL COMMENT '用户状态',
  PRIMARY KEY (`id`),
  KEY `email` (`email`),
  KEY `username` (`username`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci 
```
修改表结构后，要重新生成相应持久层代码。

### 模拟注册
暂时不处理注册其他逻辑，简单实现新增用户。接收到前端数据后，保存到数据库中。
[api接口](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/controller/auth/RegisterController.java)
```java
    @Autowired
    private UserService userService;

    @PostMapping("register/email")
    @ApiOperation(
            value = SwaggerConstant.VALUE_REGISTER_BY_EMAIL,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = UserVo.class
    )
    public Mono<ResponseResult<UserVo>> registerByEmail(@RequestBody @Valid EmailRegisterRequest request) {
        return userService.addUser(new UserDto(request))
                // service 成返回dto对象,api接口根据前端需要转换成响应vo对象
                .map(UserVo::new)
                // 转换成统一返回结果
                .map(userVo -> ResponseResult.success(userVo));
    }
```
[service接口实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/service/user/impl/UserServiceImpl.java)

```java
    @Autowired
    private UserRepository userRepository;

    @Override
    public Mono<UserDto> addUser(UserDto addDto) {
        //不做其他业务处理，直接保存到数据库中。
        return userRepository.addUser(addDto);
    }

```
[repository实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/dao/reactor/user/impl/UserRepositoryImpl.java)
```java
    @Autowired
    @Qualifier("jdbcScheduler")
    private Scheduler jdbcScheduler;

    @Autowired
    private UserMapper userMapper;

    @Override
    public Mono<UserDto> addUser(UserDto user) {
        //持久层接收dto对象
        return Mono.just(user)
        //dto对象转换成po对象
                .map(UserDto::toAddEntity)
        //执行保存
                .map(userEntity -> {
                    userMapper.insert(userEntity);
                    return new UserDto(userEntity);
                })
        //将操作分配到线程池去操作
                .subscribeOn(jdbcScheduler);
    }

```
注册返回结果,注册成功，返回用户名和邮箱。
![注册结果](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/register_result.JPG?raw=true)
### 模拟登录
[api接口](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/controller/auth/LoginController.java)
```java
    @Autowired
    private UserService userService;

    @PostMapping("login/password")
    @ApiOperation(
            value = SwaggerConstant.VALUE_LOGIN_EMAIL,
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = UserVo.class
    )
    public Mono<ResponseResult<UserVo>> loginByEmail(@RequestBody @Valid PasswordLoginRequest request) {
        //api接口接收vo对象，并转成dto传入service 
        return userService.login(new UserDto(request))
        //service接口饭后dto对象
                .map(UserVo::new)
                .map(userVo -> ResponseResult.success(userVo));
    }
```
[service接口实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/service/user/impl/UserServiceImpl.java)

```java
    @Autowired
    private UserRepository userRepository;

    @Override
    public Mono<UserDto> login(UserDto userDto) {
        return userRepository.findUserByEmail(userDto.getEmail())
                .filter(user -> user.getPassword().equalsIgnoreCase(userDto.getPassword()));
    }

```
[repository实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/dao/reactor/user/impl/UserRepositoryImpl.java)
下面这段代码有个问题，如果用户不存存在，会返回空值，导致前端获取的结果为空。后续再处理用户不存在的情况。
```java
    @Autowired
    @Qualifier("jdbcScheduler")
    private Scheduler jdbcScheduler;

    @Autowired
    private UserMapper userMapper;

    @Override
    public Mono<UserDto> findUserByEmail(String email) {
        return Mono.justOrEmpty(email)
                //转换成查询条件
                .map(userEmail -> {
                    UserEntityExample example = new UserEntityExample();
                    example.createCriteria().andEmailEqualTo(userEmail);
                    return example;
                })
                //执行查询
                .map(example -> userMapper.selectByExample(example))
                //查询结果返回list,获取第一个结果
                .map(userEntities -> userEntities.stream().findFirst())
                //判断结果是否存在
                .filter(Optional::isPresent)
                //获取用户
                .map(Optional::get)
                //转成dto对象
                .map(UserDto::new)
                .subscribeOn(jdbcScheduler);

    }
```
登录返回结果,登录成功，返回用户名和邮箱。
![登录结果](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/login_result.JPG?raw=true)

### 模拟删除
[api接口](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/controller/user/UserManagerController.java)
```java
    @Autowired
    private UserService userService;

    @DeleteMapping("/{id}")
    @ApiOperation(
            value = SwaggerConstant.VALUE_DELETE_USER,
            produces = SwaggerConstant.MEDIA_JSON,
            response = UserVo.class
    )
    public Mono<ResponseResult<UserVo>> deleteUser(@PathVariable("id") Integer id) {
        return userService.deleteUser(id)
                .map(UserVo::new)
                .map(userVo -> ResponseResult.success(userVo));
    } 
```
[service接口实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/service/user/impl/UserServiceImpl.java)

```java
    @Autowired
    private UserRepository userRepository;

    @Override
    public Mono<UserDto> deleteUser(Integer id) {
        //先查询用户
        return userRepository.findUserById(id)
                //用户存在，删除用户
                .doOnNext(userDto -> userRepository.deleteUser(id));

    }
```
[repository实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/dao/reactor/user/impl/UserRepositoryImpl.java)
```java
    @Autowired
    @Qualifier("jdbcScheduler")
    private Scheduler jdbcScheduler;

    @Autowired
    private UserMapper userMapper;

    @Override
    public void deleteUser(Integer id) {
        Mono.just(id)
                .doOnNext(userId -> userMapper.deleteByPrimaryKey(id))
                .subscribeOn(jdbcScheduler)
                //订阅后，上面代码才会执行
                .subscribe();
    }

```
使用 ```swagger``` 测试删除功能
运行项目，访问 [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) 

![删除接口预览](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/swagger_del_pre.JPG?raw=true)

点击 ```try it out``` 打开测试功能，输入参数，即可执行测试

![执行删除操作](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/swagger_del_user.JPG?raw=true)

### 模拟修改
[api接口](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/controller/user/UserManagerController.java)
```java
    @Autowired
    private UserService userService;

    @PutMapping("/{id}/status/{status}")
    @ApiOperation(
            value = SwaggerConstant.VALUE_EDIT_USER_STATUS,
            produces = SwaggerConstant.MEDIA_JSON,
            response = UserVo.class
    )
    public Mono<ResponseResult<UserVo>> updateUserStatus(@PathVariable("id") Integer id,
                                                         @PathVariable("status") UserStatusEnum status) {
        return userService.updateUserStatus(id, status)
                .map(UserVo::new)
                .map(userVo -> {
                    //返回新状态
                    userVo.setStatus(status);
                    return userVo;
                })
                .map(userVo -> ResponseResult.success(userVo));
    }
 
```
[service接口实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/service/user/impl/UserServiceImpl.java)

```java
    @Autowired
    private UserRepository userRepository;

    @Override
    public Mono<UserDto> updateUserStatus(Integer userId, UserStatusEnum status) {
        return userRepository
                //先查找用户
                .findUserById(userId)
                //再执行修改
                .doOnNext(userDto -> userRepository.updateUserStatus(userDto.getId(), status));
    } 
```
[repository实现](https://github.com/erzhiqianyi/yitian-blog/blob/master/spring-boot-blog/src/main/java/com/erzhiqianyi/blog/dao/reactor/user/impl/UserRepositoryImpl.java)
```java
    @Autowired
    @Qualifier("jdbcScheduler")
    private Scheduler jdbcScheduler;

    @Autowired
    private UserMapper userMapper;

    @Override
    public void updateUserStatus(Integer userId, UserStatusEnum status) {
        Mono.just(status)
                
                .map(newStatus -> {
                    UserEntity entity = new UserEntity();
                    entity.setStatus(newStatus.getStatus());
                    entity.setId(userId);
                    return entity;
                })
                //执行修改操作
                .doOnNext(update -> userMapper.updateByPrimaryKeySelective(update))
                .subscribeOn(jdbcScheduler)
                .subscribe();
    }

```
使用 ```swagger``` 测试修改功能
运行项目，访问 [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) 

![修改接口预览](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/swagger_edit_user_pre.JPG?raw=true)

点击 ```try it out``` 打开测试功能，输入参数，即可执行测试

![执行修改操作](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/swagger_edit_user_result.JPG?raw=true)
