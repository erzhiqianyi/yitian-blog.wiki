# 统一返回结果
- [为什么要统一返回结果](#为什么要统一返回结果)
- [返回结果格式](#返回结果格式)
- [@ResponseBody](#@ResponseBody)
- [使用ResponseBodyAdvice](#使用ResponseBodyAdvice)
- [使用ResponseBodyResultHandler](#使用ResponseBodyResultHandler)
- [注册ResponseBodyResultHandler](#注册ResponseBodyResultHandler)
## 为什么要统一返回结果
前端http请求工具处理返回结果代码如下，先判断业务结果是否成功，成功后才处理。
```js
    response => {
        //请求成  response.status == 200
        const res = response.data
        //后台返回结果不为0，表示请求失败,没有业务数据
        if (res.code !== 0) {
            //请求失败，可以统一弹出提示，或自定义提示
            message.error(res.msg)
            return Promise.reject(res.msg || 'error')
        } else {
            return res.data;
        }
    },
    error => {
        //请求错误，弹出提示
        message.error(i18n.t('message.system_error'))
        return Promise.reject(error)
    }
```

后端需要统一返回结果，方便前端处理。

- ## 返回结果格式
- json格式
```json
{
    "code":0,//业务标志，0表示业务成功，为0才返回业务数据
    "msg":"成功",//业务信息
    "data":{

    }//业务数据,可以是对象 ,也可以是数组
}
```

- ApiResponseVo.java
```java
@ApiModel
@JsonInclude(JsonInclude.Include.NON_NULL)
@Log4j2
public class ApiResponseVo<T> {
    @ApiModelProperty(value = "业务编码")
    private int code;

    @ApiModelProperty(value = "业务信息")
    private String msg;

    @ApiModelProperty(value = "业务结果" )
    private T data;

    public ApiResponseVo() {
    }

    public ApiResponseVo(int code, String msg, T data) {
        this.code = code;
        this.msg = msg;
        this.data = data;
    }

    public static <T> ApiResponseVo<T> success(T data) {
        return new ApiResponseVo<>(ResponseCodeEnum.SUCCESS.getCode(), null, data);
    }

    public static ApiResponseVo noData() {
        return new ApiResponseVo(ResponseCodeEnum.NO_DATA.getCode(), "no data", null);
    }

    public static <T> ApiResponseVo<T> badRequest(String msg) {
        return new ApiResponseVo<>(ResponseCodeEnum.BAD_REQUEST.getCode(), msg, null);
    }


    public int getCode() {
        return code;
    }

    public String getMsg() {
        return msg;
    }

    public T getData() {
        return data;
    }
}
```
可以直接用 ```ApiResponseVo``` 直接包装接口返回结果，或者统一处理。

- 直接包装返回结果
```java
    @GetMapping("installed")
    @ApiOperation(
            value = "验证系统是否已经初始化",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = String.class
    )
    public Mono<ApiResponseVo<SystemInfoVo>> verifyInstall(){
        return Mono.just( ApiResponseVo.success(new SystemInfoVo()));
    }
```
直接包装返回结果，每个接口都要写同样的代码。可以把这部分重复的代码提取出来，统一处理。

## @ResponseBody
在 ```spring mvc```中，使用 ```ReponseBody``` 注解可以将返回结果转成 ```json```格式。
```ReponseBody```注解代码如下,没有实际代码，只是一个标记，表示方法的返回结果要绑定在web response body中，要配置相应的注解处理方法。
```java 
/**
 * Annotation that indicates a method return value should be bound to the web
 * response body. Supported for annotated handler methods.
 *
 * <p>As of version 4.0 this annotation can also be added on the type level in
 * which case it is inherited and does not need to be added on the method level.
 *
 * @author Arjen Poutsma
 * @since 3.0
 * @see RequestBody
 * @see RestController
 */
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface ResponseBody {

}
```
spring 默认把方法返回结果转成 ```json``` 数据，并写到返回结果中。

在Spring Boot 中，直接使用 ```RestController``` 注解可以代替 ```Controller``` 注解和 ```ResponseBody注解```

```java
/**
 * A convenience annotation that is itself annotated with
 * {@link Controller @Controller} and {@link ResponseBody @ResponseBody}.
 * <p>
 * Types that carry this annotation are treated as controllers where
 * {@link RequestMapping @RequestMapping} methods assume
 * {@link ResponseBody @ResponseBody} semantics by default.
 *
 * <p><b>NOTE:</b> {@code @RestController} is processed if an appropriate
 * {@code HandlerMapping}-{@code HandlerAdapter} pair is configured such as the
 * {@code RequestMappingHandlerMapping}-{@code RequestMappingHandlerAdapter}
 * pair which are the default in the MVC Java config and the MVC namespace.
 *
 * @author Rossen Stoyanchev
 * @author Sam Brannen
 * @since 4.0
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Controller
@ResponseBody
public @interface RestController {

	/**
	 * The value may indicate a suggestion for a logical component name,
	 * to be turned into a Spring bean in case of an autodetected component.
	 * @return the suggested component name, if any (or empty String otherwise)
	 * @since 4.0.1
	 */
	@AliasFor(annotation = Controller.class)
	String value() default "";

}
```

## 使用ResponseBodyAdvice
在 Spring Mvc 中，可以使用 ```ResponseBodyAdvice``` 转换返回结果。

```ResponseBodyAdvice``` 源码, 
```java
package org.springframework.web.servlet.mvc.method.annotation;

import org.springframework.core.MethodParameter;
import org.springframework.http.MediaType;
import org.springframework.http.converter.HttpMessageConverter;
import org.springframework.http.server.ServerHttpRequest;
import org.springframework.http.server.ServerHttpResponse;
import org.springframework.lang.Nullable;

/**
 * 
 * Allows customizing the response after the execution of an {@code @ResponseBody}
 * or a {@code ResponseEntity} controller method but before the body is written
 * with an {@code HttpMessageConverter}.
 *
 * <p>Implementations may be registered directly with
 * {@code RequestMappingHandlerAdapter} and {@code ExceptionHandlerExceptionResolver}
 * or more likely annotated with {@code @ControllerAdvice} in which case they
 * will be auto-detected by both.
 *
 * @author Rossen Stoyanchev
 * @since 4.1
 * @param <T> the body type
 */
public interface ResponseBodyAdvice<T> {

	/**
	 * Whether this component supports the given controller method return type
	 * and the selected {@code HttpMessageConverter} type.
	 * @param returnType the return type
	 * @param converterType the selected converter type
	 * @return {@code true} if {@link #beforeBodyWrite} should be invoked;
	 * {@code false} otherwise
	 */
	boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType);

	/**
	 * Invoked after an {@code HttpMessageConverter} is selected and just before
	 * its write method is invoked.
	 * @param body the body to be written
	 * @param returnType the return type of the controller method
	 * @param selectedContentType the content type selected through content negotiation
	 * @param selectedConverterType the converter type selected to write to the response
	 * @param request the current request
	 * @param response the current response
	 * @return the body that was passed in or a modified (possibly new) instance
	 */
     /**
     在body 下之前 进行自定义操作
    */
	@Nullable
	T beforeBodyWrite(@Nullable T body, MethodParameter returnType, MediaType selectedContentType,
			Class<? extends HttpMessageConverter<?>> selectedConverterType,
			ServerHttpRequest request, ServerHttpResponse response);

}
```

实现自定义的 ```ResponseBodyAdvice``` 即可自定义返回结果。
```MyResponseBodyAdvice```
```java
import org.springframework.core.MethodParameter;
import org.springframework.http.MediaType;
import org.springframework.http.server.ServerHttpRequest;
import org.springframework.http.server.ServerHttpResponse;
import org.springframework.web.servlet.mvc.method.annotation.ResponseBodyAdvice;

public class MyResponseBodyAdvice implements ResponseBodyAdvice {
    /**
    *是否要使用自定义返回结果，如果返回true，则执行beforeBodyWrite,false 则不执行
    */
    @Override
    public boolean supports(MethodParameter returnType, Class converterType) {
        //判断 returnType或者 converterType 来判断是否需要自定义返回结果
        return false;
    }

    @Override
    public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType, Class selectedConverterType, ServerHttpRequest request, ServerHttpResponse response) {
        //自定义返回结果
        return null;
    }
}
```

## 使用ResponseBodyResultHandler 
本项目使用的是 ```WebFlux``` ,和 ```Spring Mvc``` 处理方式不一样，可以参考 ```stackoverflow``` 这个回答 [Webflux doesn't support ResponseBodyAdvice yet?](https://stackoverflow.com/questions/48705172/webflux-doesnt-support-responsebodyadvice-yet)。

类似 ```Spring Mvc``` 中 ```ResponseBodyAdvice``` , ```WebFlux``` 提供了 ```ResponseBodyResultHandler```

```ResponseBodyResultHandler``` 源码
```java
import java.util.List;

import reactor.core.publisher.Mono;

import org.springframework.core.MethodParameter;
import org.springframework.core.ReactiveAdapterRegistry;
import org.springframework.core.annotation.AnnotatedElementUtils;
import org.springframework.http.codec.HttpMessageWriter;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.reactive.HandlerResult;
import org.springframework.web.reactive.HandlerResultHandler;
import org.springframework.web.reactive.accept.RequestedContentTypeResolver;
import org.springframework.web.server.ServerWebExchange;

/**
 * {@code HandlerResultHandler} that handles return values from methods annotated
 * with {@code @ResponseBody} writing to the body of the request or response with
 * an {@link HttpMessageWriter}.
 *
 * <p>By default the order for this result handler is set to 100. As it detects
 * the presence of {@code @ResponseBody} it should be ordered after result
 * handlers that look for a specific return type. Note however that this handler
 * does recognize and explicitly ignores the {@code ResponseEntity} return type.
 *
 * @author Rossen Stoyanchev
 * @author Stephane Maldini
 * @author Sebastien Deleuze
 * @author Arjen Poutsma
 * @since 5.0
 */
public class ResponseBodyResultHandler extends AbstractMessageWriterResultHandler implements HandlerResultHandler {

	/**
	 * Basic constructor with a default {@link ReactiveAdapterRegistry}.
	 * @param writers writers for serializing to the response body
	 * @param resolver to determine the requested content type
	 */
	public ResponseBodyResultHandler(List<HttpMessageWriter<?>> writers, RequestedContentTypeResolver resolver) {
		this(writers, resolver, ReactiveAdapterRegistry.getSharedInstance());
	}

	/**
	 * Constructor with an {@link ReactiveAdapterRegistry} instance.
	 * @param writers writers for serializing to the response body
	 * @param resolver to determine the requested content type
	 * @param registry for adaptation to reactive types
	 */
	public ResponseBodyResultHandler(List<HttpMessageWriter<?>> writers,
			RequestedContentTypeResolver resolver, ReactiveAdapterRegistry registry) {

		super(writers, resolver, registry);
		setOrder(100);
	}

    /**
    * 是否需要自定义返回结果
    * true则会执行 handlerResult(),false则跳过
    */
	@Override
	public boolean supports(HandlerResult result) {
		MethodParameter returnType = result.getReturnTypeSource();
		Class<?> containingClass = returnType.getContainingClass();
		return (AnnotatedElementUtils.hasAnnotation(containingClass, ResponseBody.class) ||
				returnType.hasMethodAnnotation(ResponseBody.class));
	}

    /**
    * 处理返回结果
    */
	@Override
	public Mono<Void> handleResult(ServerWebExchange exchange, HandlerResult result) {
		Object body = result.getReturnValue();
		MethodParameter bodyTypeParameter = result.getReturnTypeSource();
		return writeBody(body, bodyTypeParameter, exchange);
	}

}
```
继承 ```ResponseBodyResultHandler```,自定义返回结果
```ApiResponseWrapper ```
```java
public class ApiResponseWrapper extends ResponseBodyResultHandler {
    private static MethodParameter param;

    static {
        try {
            //get new params
            param = new MethodParameter(ApiResponseWrapper.class
                    .getDeclaredMethod("methodForParams"), -1);
        } catch (NoSuchMethodException e) {
            e.printStackTrace();
        }
    }

    public ApiResponseWrapper(List<HttpMessageWriter<?>> writers, RequestedContentTypeResolver resolver) {
        super(writers, resolver);
    }

    private static Mono<ApiResponseVo> methodForParams() {
        return null;
    }

    @Override
    public boolean supports(HandlerResult result) {
        //判断返回结果是否已经是 Mono
        boolean isMono = result.getReturnType().resolve() == Mono.class;
        //判断返回结果是否已经是 ResponseResult
        boolean isAlreadyResponse = result.getReturnType().resolveGeneric(0) == ApiResponseVo.class;
        // 已经是Mono<ResponseResult>的结果不用处理，否则统一处理
        return isMono && !isAlreadyResponse;
    }

    //包装返回结果
    @Override
    @SuppressWarnings("unchecked")
    public Mono<Void> handleResult(ServerWebExchange exchange, HandlerResult result) {
        //校验返回结果不能为null
        Preconditions.checkNotNull(result.getReturnValue(), "response is null!");
        // 将结果包装成统一返回结果 ResponseResult
        Mono<ApiResponseVo> body =
                ((Mono<Object>) result
                        .getReturnValue())
                        .map(ApiResponseVo::success)
                        .defaultIfEmpty(ApiResponseVo.noData());
        return writeBody(body, param, exchange);
    }

}
```

## 注册ResponseBodyResultHandler
自定义  ```ResponseBodyResultHandler```, 还要注册相应```bean``` 才会起作用 ，在启动类添加添加相应 ```bean``` 。
```java
	@Autowired
	private ServerCodecConfigurer serverCodecConfigurer;

	@Autowired
	private RequestedContentTypeResolver requestedContentTypeResolver;

	@Bean
	public ApiResponseWrapper responseWrapper() {
		return new ApiResponseWrapper(serverCodecConfigurer
				.getWriters(), requestedContentTypeResolver);
	}

```

