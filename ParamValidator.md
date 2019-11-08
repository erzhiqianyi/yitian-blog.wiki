# 服务端参数校验
前端提交数据前要进行参数校验，服务端处理数据前，也要先进行参数校验。
- [添加依赖](#添加依赖)
- [验证流程](#验证流程)
- [验证controler输入](#验证controler输入)
    - [验证RequestBody参数](#验证RequestBody参数)
    - [验证path变量](#验证path变量)
    - [验证query参数](#验证query参数)
- [自定义规则](#自定义规则)
- [分组校验](#分组校验)
- [统一处理校验错误](#统一处理校验错误)
## 添加依赖
项目已经引入 ```spring-boot-starter-webflux```,该项目添加了 ```hibernate-validator``` ,可以直接使用，不需要额外添加依赖。
## 验证流程
通过注解为字段定义约束条件，然后把类传递给验证器对象，验证器对象读取注解约束，检验字段是否满足约束条件。
## 验证controler输入
本项目使用 ```WebFlux``` ,不过参数校验和 ```Spring Mvc``` 一样。可以验证客户端传递过来的参数。
服务端一般通过 ```@RequestBody```、```@PathVariable``` 和 ```query parameters``` 来接收请求参数。通过 ```validator``` ,可以校验这三种请求方式的参数。
### 验证RequestBody参数 
处理 ```post``` 和 ```put``` 请求时 ，通常将 ```json``` 数据放在 ```request body``` 中 ,Spring 解析请求时，把json字符串映射到一个 java 对象，按分层领域模型设计，这个对象属于 ```VO``` 对象。
```SystemInstallParam.java```,校验名字，邮箱，密码等字段。
```java
@Data
public class SystemInstallParam {

   @NotNull(message = "邮箱不能为空")
   @Size(min = 3, max = 50, message = "邮箱长度为3-50")
   @Email
   private String email;

   @NotNull(message = "昵称不能为空")
   @Size(min = 2, max = 30, message = "昵称长度为2-30")
   private String nickname;

   @NotNull(message = "密码不能为空")
   @Size(min = 8, max = 30, message = "密码长度为8-30")
   private String password;

   @NotNull(message = "域名不能为空")
   @Size(min = 2,max = 50,message = "域名长度为2-50")
   private String domain;


   @NotNull(message = "系统名字不能为空")
   @Size(min =1,max = 50,message = "系统名字长度为为1-50")
   private String systemName;

}
```
在 controller 中读取 request body 参数并校验数据。

```SystemInfoController.java```
```java
    @PostMapping("install")
    @ApiOperation(
            value = "初始化系统",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = String.class
    )
    public Mono<SystemInfoVo> installSystem(@RequestBody @Valid SystemInstallParam param) {
        return Mono.just(new SystemInfoVo("www.erzhiianyi.com","二之前一的博客"));
    }
    
```

使用 ```@RequestBody```  从 request body 取出json 数据，转换成 ```EmailRegisterRequest``` 对象，用 ```@Validated``` 修饰输入参数，
告诉spring 要先将参数传给 validator 去校验。如果被校验对象里的字段也是一个对象，则该对象上也要加上 ```@Valid``` 注解。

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

### 验证path变量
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

### 验证query参数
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
### 常用注解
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

## 自定义规则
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
## 分组校验
如果不同方法使使用同一个对象，可能会触发不同的校验情况，比如新增的时候，不需要校验编号，而更新时可能需要编号不能为空。
注解中有个groups字段，用来指定分组。
## 统一处理校验错误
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
