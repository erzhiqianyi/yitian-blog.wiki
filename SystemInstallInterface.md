# 系统初始化接口
- [验证系统初始化](#验证系统初始化)
- [系统初始化](#系统初始化)

## 验证系统初始化
验证系统是否初始化，主要判断系统配置中系统名字，域名和安装时间是否存在，如果已经存在，说明系统已经初始化，否则没有初始化。

- 接口路由 
接口请求方法为GET,业务层返回 ```Dto``` 对象,由controller转成相应 ```Vo``` 对象
```java
    @GetMapping("installed")
    @ApiOperation(
            value = "验证系统是否已经初始化",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = SystemInfoVo.class
    )
    public Mono<SystemInfoVo> verifyInstall() {
        return systemConfigService.verifyInstall()
                .map(SystemInfoVo::new);
    }
```
- 业务逻辑
系统名字，域名和安装时间保存在系统配置表中。
```java
    @Override
    public Mono<SystemInfoDto> verifyInstall() {
        SystemInfoDto dto = new SystemInfoDto();
        return systemConfigRepository.findByParent(SystemConfigEnum.SYSTEM_INFO.getCode())
                .doOnNext(item -> {
                    SystemConfigEnum configEnum = SystemConfigEnum.valueOf(item.getCode());
                    dto.setInstalled(true);
                    switch (configEnum) {
                        case DOMAIN:
                            dto.setDomain(item.getValue());
                            break;
                        case SYSTEM_NAME:
                            dto.setName(item.getValue());
                            break;
                        case INSTALL_TIME:
                            dto.setInstallTime(Instant.ofEpochMilli(Long.parseLong(item.getValue())));
                            break;
                    }
                }).then(Mono.just(dto));
    }

```

## 系统初始化 
系统初始化，要添加系统配置和添加系统管理员。权限后续再处理。

- 接口路由 
```java
    @PostMapping("install")
    @ApiOperation(
            value = "初始化系统",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = SystemInfoVo.class
    )
    public Mono<SystemInfoVo> installSystem(@RequestBody @Valid SystemInstallParam param) {
        return systemConfigService.installSystem(new SystemInstallDto(param))
                .map(SystemInfoVo::new);
    }
```
- 业务逻辑
使用Reactor编程，暂时没有想到如何处理事务，可能会存在系统管理员添加成功了，但是系统配置没有添加成功的请。
```java
    @Override
    synchronized public Mono<SystemInfoDto> installSystem(SystemInstallDto dto) {
                return verifyInstall()
                //先验证系统是否已经初始化和用户是否存在
                //正常来说系统没有初始化，也不会存在用户
                .zipWith(administratorService.checkEmailExists(dto.getEmail()))
                .flatMap(tuple2 -> {
                    //合并两个结果，判断结果系统是否已经初始化 
                    if (tuple2.getT1().getInstalled()) {
                        //已经安装，直接返回安装信息
                        return Mono.just(tuple2.getT1());
                    }
                    if (tuple2.getT2()) {
                        //用户已经存在，后续在统一处理异常
                        throw new IllegalStateException("用户已经存在，请检查数据。");
                    }
                    return Mono.defer(() ->
                            //先添加系统管理员
                            administratorService.addAdministrator(new AdministratorDto(dto))
                            //再保存系统信息
                                    .then(systemConfigRepository.batchAddConfig(dto.toSystemConfig())
                                            //保存系统信息异常，处理异常
                                            .doOnError(error -> log.error(error))
                                            //保存成功后，再返回系统信息
                                            .then(verifyInstall()))
                    );
                })
                .doOnNext(item -> log.info(item))
                ;
    }

```
管理员密码暂时明文保存到数据库中，应该加密后再保存到数据库中。
```java
    @Override
    public Mono<AdministratorDto> addAdministrator(AdministratorDto administratorDto) {
        return checkEmailExists(administratorDto.getEmail())
                .flatMap(exists -> {
                    if (exists) {
                        return Mono.error(() -> new IllegalArgumentException("用户已经存在"));
                    } else {
                        return Mono.defer(() -> repository.addAdministrator(administratorDto.toAddEntity()))
                                .doOnNext(item -> log.info(item))
                                .map(item -> {
                                    administratorDto.setId(item.getId());
                                    return administratorDto;
                                });
                    }
                });

    }

```
