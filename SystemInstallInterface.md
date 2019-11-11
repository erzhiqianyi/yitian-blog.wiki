# 系统初始化接口
- [验证系统初始化](#验证系统初始化)
- [系统初始化](#系统初始化)

## 验证系统初始化
验证系统是否初始化，主要判断系统配置中系统名字，域名和安装时间是否存在，如果已经存在，说明系统已经初始化，否则没有初始化。

- 接口路由 
接口请求方法为GET,业务层返回 ```Dto``` 对象，
```java
    @GetMapping("installed")
    @ApiOperation(
            value = "验证系统是否已经初始化",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = String.class
    )
    public Mono<SystemInfoVo> verifyInstall() {
        return systemConfigService.verifyInstall()
                .map(SystemInfoVo::new);
    }
```
- 业务逻辑


## 系统初始化 