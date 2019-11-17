# 系统日志
添加日志功能，记录系统重要操作。
- [添加日志菜单和路由](#添加日志菜单和路由)
- [日志数据模型](#日志数据模型)
- [使用mybatis类型转换器](#使用mybatis类型转换器)
    - [转换器基础](#转换器基础)
    - [抽象接口](#抽象接口)
    - [继承BaseTypeHandler](#继承BaseTypeHandler)
    - [配置使用](#配置使用)
- [记录日志](#记录日志)
- [查询日志](#查询日志)
- [查询接口](#查询接口)
## 添加日志菜单和路由
```js
<a-sub-menu key="/system">
    <span slot="title"><a-icon type="setting"/><span>{{$t('menu.system')}}</span></span>
    <a-menu-item key="/system/setting">{{$t('menu.setting')}}</a-menu-item>
    <a-menu-item key="/tools">{{$t('menu.tools')}}</a-menu-item>
    <a-menu-item key="/about">{{$t('menu.about')}}</a-menu-item>
    <a-menu-item key="/log">{{$t('menu.log')}}</a-menu-item>
</a-sub-menu>
```
```js
        //日志路由
        {
            path: '/log',
            component: BasicLayout,
            children: [
                {
                    name: 'Log',
                    path: '',
                    component: Log,
                    meta: {
                        requireAuth: true
                    }

                }
            ]
        },
 
```


## 日志数据模型
记录日志应该使用切面统一处理，先在各个需要记录日志的业务节点手动增加日志，后续再统一实现日志记录。
日志需要记录操作类型，操作时间,操作人员,操作结果，操作说明。
- 数据表
```sql
drop table if exists system_log;
CREATE TABLE `system_log` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `type` varchar(50) NOT NULL  COMMENT '类型',
  `status` varchar(50) NOT NULL COMMENT '状态',
  `key_word` varchar(100) DEFAULT NULL COMMENT '关键词',
  `remark` varchar(500) DEFAULT NULL COMMENT '操作说明',
  `create_at` bigint(13) NOT NULL,
  `create_by` bigint(20) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统日志';


```

- entity
```LogType``` 和 ```LogStatus``` 为枚举类型，需要进行转换。
```java
@Data
@ToString
@EqualsAndHashCode(callSuper = false)
@NoArgsConstructor
public class SystemLogEntity {
    private Long id;
    private LogType type;
    private LogStatus status;
    private String keyWord;
    private String remark;
    private Long createAt;
    private Long createBy;
}
```

## 使用mybatis类型转换器
### 转换器基础
```mybatis``` 定义了接口 ```TypeHandler``` 用户数据转换，可以实现各种数据的转换。
```java
public interface TypeHandler<T> {
    void setParameter(PreparedStatement var1, int var2, T var3, JdbcType var4) throws SQLException;

    T getResult(ResultSet var1, String var2) throws SQLException;

    T getResult(ResultSet var1, int var2) throws SQLException;

    T getResult(CallableStatement var1, int var2) throws SQLException;
}
```
比如内置的IntegerTypeHandler、BigDecimalTypeHandler、EnumTypeHandler、EnumOrdinalTypeHandler等
默认的枚举类型转换器如下
```java
public class EnumTypeHandler<E extends Enum<E>> extends BaseTypeHandler<E> {
    private final Class<E> type;

    public EnumTypeHandler(Class<E> type) {
        if (type == null) {
            throw new IllegalArgumentException("Type argument cannot be null");
        } else {
            this.type = type;
        }
    }

    public void setNonNullParameter(PreparedStatement ps, int i, E parameter, JdbcType jdbcType) throws SQLException {
        if (jdbcType == null) {
            ps.setString(i, parameter.name());
        } else {
            ps.setObject(i, parameter.name(), jdbcType.TYPE_CODE);
        }

    }

    public E getNullableResult(ResultSet rs, String columnName) throws SQLException {
        String s = rs.getString(columnName);
        return s == null ? null : Enum.valueOf(this.type, s);
    }

    public E getNullableResult(ResultSet rs, int columnIndex) throws SQLException {
        String s = rs.getString(columnIndex);
        return s == null ? null : Enum.valueOf(this.type, s);
    }

    public E getNullableResult(CallableStatement cs, int columnIndex) throws SQLException {
        String s = cs.getString(columnIndex);
        return s == null ? null : Enum.valueOf(this.type, s);
    }
}
```

```LogType``` 代码
```java
public enum LogType  {
    SYSTEM_INITIALIZATION("SYSTEM_INITIALIZATION","系统初始化"),
    ;
    private String code;
    private String remark;

    LogType(String code, String remark) {
        this.code = code;
        this.remark = remark;
    }

    public String code() {
        return code;
    }

    public String remark() {
        return remark;
    }
}
```
需要将 ```code``` 存入数据库中，默认枚举类型转换器无法满足要求，需要自自定义转换器。
项目中的枚举肯并不止这两个,以后还会有,如果每一个枚举类型都定义一个转换器，比较麻烦。可以定义一个通用的转换器。

### 抽象接口
为了区分那些需要转换的枚举，提取些共同属性,定义成接口，需要转换的枚举类型实现接口即可。

```java
public interface BaseEnum {
    String code();
    String remark();
}

```

```LogType``` 代码
```java

public enum LogType implements BaseEnum {
    SYSTEM_INITIALIZATION("SYSTEM_INITIALIZATION","系统初始化"),
    ADD_ADMINISTRATOR("ADD_ADMINISTRATOR","添加管理员"),
    LOGIN("LOGIN","登录"),
    POST_ARTICLE("POST_ARTICLE","新建文章"),
    EDIT_ARTICLE("EDIT_ARTICLE","修改文章")
    ;
    private String code;
    private String remark;

    LogType(String code, String remark) {
        this.code = code;
        this.remark = remark;
    }

    @Override
    public String code() {
        return code;
    }

    @Override
    public String remark() {
        return remark;
    }
}
```

### 继承BaseTypeHandler
自定义类型转换器AutoGenericEnumTypeHandler，继承BaseTypeHandler。因为是通用类型，所以使用到java 泛型的参数
```java
public class AutoGenericEnumTypeHandler<E extends BaseEnum> extends BaseTypeHandler<E> {
    private Class<E> enumType;
    private E[] enums;

    public AutoGenericEnumTypeHandler(Class<E> enumType) {
        if (null == enumType) {
            throw new IllegalArgumentException("type argument cant't be null ");
        }
        this.enumType = enumType;
        this.enums = enumType.getEnumConstants();
        if (null == this.enums) {
            throw new IllegalArgumentException(enumType.getName() + " does not represent an enum type");
        }
    }

    private E loadEnum(String code) {
        Optional<E> optional = Stream.of(enums).filter(item -> item.code().equalsIgnoreCase(code))
                .findFirst();
        if (optional.isPresent()){
            return optional.get();
        }else {
            return null;
        }
    }

    //设置参数
    @Override
    public void setNonNullParameter(PreparedStatement preparedStatement, int i, E e, JdbcType jdbcType) throws SQLException {
        preparedStatement.setString(i, e.code());
    }

    //读取结果
    @Override
    public E getNullableResult(ResultSet resultSet, String s) throws SQLException {
        if (null == resultSet.getObject(s)) {
            return null;
        }
        String code = resultSet.getString(s);
        return loadEnum(code);
   }

    //读取结果
    @Override
    public E getNullableResult(ResultSet resultSet, int i) throws SQLException {
        if (null == resultSet.getObject(i)){
            return null;
        }
        String code = resultSet.getString(i);
        return loadEnum(code);
    }

    //读取结果
    @Override
    public E getNullableResult(CallableStatement callableStatement, int i) throws SQLException {
        if (null == callableStatement.getObject(i)){
            return null;
        }
        String code = callableStatement.getString(i);
        return loadEnum(code);
    }
}
```

### 配置使用
在配置文件中添加转换器
```yml
mybatis:
  configuration:
    default-enum-type-handler: com.erzhiqianyi.yitian.common.handler.mybatis.AutoGenericEnumTypeHandler
```

## 记录日志
记录日志应该统一处理，暂时现在需要记录日志的地方手动添加日志。
系统初始化和登录时要添加日志。
- 登录日志
```java
    @Override
    public Mono<AuthResponse> loginByPassword(PasswordAuthDto authInfo) {
        return administratorService.loadByEmail(authInfo.getEmail()).map((userDetails) -> {
            if (passwordEncoder.matches(authInfo.getPassword(), userDetails.getPassword())) {
                AuthTokenBo authTokenBo = new AuthTokenBo(userDetails.getUsername(),
                        expiration, ChronoUnit.HOURS, null);
                return new AuthResponse(authTokenBo.token(SignatureAlgorithm.HS512,
                        passwordAuthenticationManager.getSecret()),
                        authTokenBo.getExpirationAt());
            } else {

                return new AuthResponse();
            }
        })
        //记录日志
        .flatMap(authResponse -> systemLogService.addSystemLog(SystemLogDto.addLoginLog(authInfo, authResponse))
                .then(Mono.just(authResponse)));
    }
```

- 添加用户日志
```java
    @Override
    public Mono<AdministratorDto> addAdministrator(AdministratorDto administratorDto) {
        return checkEmailExists(administratorDto.getEmail())
                .flatMap(exists -> {
                    if (exists) {
                        return Mono.error(() -> new IllegalArgumentException("用户已经存在"));
                    } else {
                        return Mono.defer(() -> Mono.just(administratorDto.toAddEntity())
                                .doOnNext(item -> item.setPassword(passwordEncoder.encode(item.getPassword())))
                                .flatMap(item -> repository.addAdministrator(item))
                                .map(item -> {
                                    administratorDto.setId(item.getId());
                                    administratorDto.setUuid(item.getUuid());
                                    return administratorDto;
                                }))
                                //添加日志
                                .flatMap(administrator ->
                                        logService.addSystemLog(SystemLogDto
                                                .addAdministratorLog(administrator, LogStatus.SUCCESS)))
                                .map(logDto -> administratorDto);
                    }
                });

    }
```

## 查询日志
使用 [表格](https://www.antdv.com/components/table-cn/) 渲染日志, 参考 [远程加载数据实例](https://www.antdv.com/components/table-cn/#%E8%BF%9C%E7%A8%8B%E5%8A%A0%E8%BD%BD%E6%95%B0%E6%8D%AE),从后台读取日志。

数据加载时，需要显示加载提示，使用 ```loading``` 属性，为  ```true``` 时显示加载中。分页数据使用 ```pagination``` 属性。 使用 ```change``` 事件监听表格事件，如排序，点击其他页码。

```js
            <div style="margin: 30px ;text-align: center">
                <a-table
                        :columns="columns"
                        :dataSource="data"
                        :bordered="true"
                        :pagination="pagination"
                        :loading="loading"
                        @change="handleTableChange"
                >
                   <span slot="type" slot-scope="type">
                           {{types[type]}}
                   </span>
                   <span slot="status" slot-scope="status">
                            <a-tag :color="status === 'SUCCESS' ? 'green' : 'volcano' ">
                              {{statusType[status]}}
                            </a-tag>
                   </span>
                </a-table>
            </div>
```
类型和状态需要自定义渲染方式，使用 ```slot``` 来实现自定义渲染。

```js
<script>

    import {logList} from '@/api/log'

    const columns = [
        {
            title: '时间',
            dataIndex: 'createAt',
            key: 'createAt',
            width: '20%',
            sorter: true,
        },
        {
            title: '类型',
            dataIndex: 'type',
            key: 'type',
            width: '20%',
            scopedSlots: {customRender: 'type'},
        },
        {
            title: '操作人',
            dataIndex: 'createBy',
            key: 'createBy',
            width: '20%',
        },
        {
            title: '状态',
            dataIndex: 'status',
            key: 'status',
            scopedSlots: {customRender: 'status'},
            width: '10%',
        },

        {
            title: '说明',
            dataIndex: 'remark',
            key: 'remark',
            width: '30%',
        },

    ]

    const types = {
        LOGIN: "登录",
        SYSTEM_INITIALIZATION: "系统初始化",
        ADD_ADMINISTRATOR: "添加管理员",
        ADD_SYSTEM_CONFIG: "添加系统配置",
    }

    const statusType = {
        SUCCESS: "成功",
        FAIL: "失败"
    }

    export default {
        name: "Log",
        mounted() {
            this.fetch({
                size: 10,
                pase: 1,
                sortField: 'createAt',
                sortOrder: 'ascend',

            });
        },
        data() {
            return {
                data: [],
                pagination: {},
                loading: false,
                columns,
                types,
                statusType
            }
        },
        methods: {
            handleTableChange(pagination, filters, sorter) {
                const pager = {...this.pagination};
                pager.current = pagination.current;
                this.pagination = pager;
                this.fetch({
                    size: pagination.pageSize,
                    page: pagination.current,
                    sortField: sorter.field,
                    sortOrder: sorter.order,
                    ...filters,
                });
            },
            fetch(params = {}) {
                console.log("请去参数")
                console.log(params)
                this.loading = true
                logList(params).then(data => {
                    this.loading = false
                    this.data = data.results
                    const pagination = {...this.pagination};
                    pagination.total = data.total;
                    this.loading = false;
                    this.data = data.results;
                    this.pagination = pagination;
                }).catch(error => {
                    this.loading = false
                    console.log("错误")
                });

            }
        }
    }
</script>
```
初始加载要指定初始查询参数，默认每页10条。排序需要指定 ```columns``` 的```sort``` 属性,为 ```true`` 需要排序，可升序(ascend)和降序(descend)

## 查询接口
分页返回结果需要返回总数量和分页数据。分页视图模型如下:
```java
@ApiModel
@JsonInclude(JsonInclude.Include.NON_NULL)
@Data
@NoArgsConstructor
public class PageVo<T> {

    @ApiModelProperty(value = "总数量")
    private Integer total;

    @ApiModelProperty(value = "分页数据")
    private List<T> results;



    public PageVo(PageDto<T> pageDto) {
        this.total = pageDto.getTotal();
        this.results = pageDto.getResults();
    }
}
```
分页接口
```java
    @GetMapping
    @ApiOperation(
            value = "分页获取日志",
            consumes = SwaggerConstant.MEDIA_JSON,
            produces = SwaggerConstant.MEDIA_JSON,
            response = SystemInfoVo.class
    )
    public Mono<PageVo<SystemLogVo>> getSystemLog(PaginationRequest paginationRequest) {
        return systemLogService.getSystemLog(paginationRequest)
                .map(pageDto -> {
                    PageVo<SystemLogVo> page =  new PageVo<>();
                    page.setTotal(pageDto.getTotal());
                    page.setResults(pageDto.getResults().stream().map(SystemLogVo::new)
                            .collect(Collectors.toList()));
                    return page;
                });
    }
```
查询逻辑,先计算总数，如果总数大于0 ，再执行分页查询。
```java
    @Override
    public Mono<PageDto<SystemLogDto>> getSystemLog(PaginationRequest pagination) {
        return repository.count()
                .flatMap(count -> {
                    PageDto<SystemLogDto> pageDto = new PageDto<>();
                    pageDto.setTotal(count);
                    if (count > 0 ){
                       return repository.findSystemLogByPage(pagination.start(),pagination.getSize())
                               .map(SystemLogDto::new)
                               .collectList()
                               .map(results ->  {
                                   pageDto.setResults(results);
                                   return pageDto;
                               });
                    }else {
                        return Mono.just(pageDto);
                    }
                });

    }
```