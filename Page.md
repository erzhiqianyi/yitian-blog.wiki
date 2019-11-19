# 分页优化
查询数据时，要对数据进行分页，方便前端显示和查看。分页有物理分页和逻辑分页，物理分页使用sql的分页功能，逻辑分页是将数据全部查出来，再缓存到内存中，再内存中进行分页操作。
目前先使用物理分页，在```mybatis```，可直接使用sql语句分页，或者拦截器统一处理分页(如[PageHelper插件](https://github.com/pagehelper/Mybatis-PageHelper)) 

自定义拦截器，拦截所有以 ```ByPage``` 结尾的 ````sql``` 语句，根据分页参数统一在 ```sql``` 语句后面添加 ```limit```  和排序语句。

- [定义拦截规则](#定义拦截规则)
- [注册拦截器](#注册拦截器)
- [简单sql查询](#简单sql查询)

## 定义拦截规则
实现 ```Interceptor```, 拦截所有以 ```ByPage``` 结尾的查询语句,，在intercept方法中获取到select标签和sql语句的相关信息,并且统一在查询语句后面添加limit分页的相关语句，统一实现分页功能。
```java
/**
 * @author 二之前一
 * 2019/11/18 20:29
 * @Intercepts 说明是拦截器
 * @Signature 拦截器签名
 * type 拦截类型  四大对象之一( Executor,ResultSetHandler,ParameterHandler,StatementHandler)
 * method 拦截的方法
 * arge 参数
 */
@Intercepts(
        {@Signature(
                type = StatementHandler.class,
                method = "prepare",
                args = {Connection.class, Integer.class}
        )
        })
public class PageInterceptor implements Interceptor {

    //每页显示数量
    private int pageSize;

    //当前页
    private int currentPage;

    //数据库类型，不同数据库分页不一样 ,mysql用limit
    private DbTypeEnum dbType;

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        // 获取StatementHandler , 默认是RoutingStatementHandler
        StatementHandler statementHandler = (StatementHandler) invocation.getTarget();
        //获取statementHandler包装类
        MetaObject MetaObjectHandler = SystemMetaObject.forObject(statementHandler);

        //分离代理对象链
        while (MetaObjectHandler.hasGetter("h")) {
            Object obj = MetaObjectHandler.getValue("h");
            MetaObjectHandler = SystemMetaObject.forObject(obj);
        }

        while (MetaObjectHandler.hasGetter("target")) {
            Object obj = MetaObjectHandler.getValue("target");
            MetaObjectHandler = SystemMetaObject.forObject(obj);
        }

        //获取查询接口映射的相关信息
        MappedStatement mappedStatement = (MappedStatement) MetaObjectHandler.getValue("delegate.mappedStatement");
        String mapId = mappedStatement.getId();

        //拦截以.ByPage结尾的请求，分页功能的统一实现
        if(mapId.endsWith("ByPage")){
            //获取进行数据库操作时管理参数的handler
            ParameterHandler parameterHandler = (ParameterHandler) MetaObjectHandler.getValue("delegate.parameterHandler");

            //获取请求时的参数,
            Object param = parameterHandler.getParameterObject();
            String sortField = null;

            String sortOrder = null;
            //所有分页请求参数都要继承PaginationQuery，方便读取分页数据
            if (param instanceof PaginationQuery) {
                PaginationQuery paginationQuery = (PaginationQuery) param;
                currentPage = null == paginationQuery.getPage() ? 1 : paginationQuery.getPage();
                currentPage = currentPage <= 0 ? 1 : currentPage;
                pageSize = null != paginationQuery.getSize() ? paginationQuery.getSize() : pageSize;
                sortField = paginationQuery.getSortField();
                sortOrder = paginationQuery.getSortOrder().name();
            } else {
                currentPage = 1;
            }

            //获取原始sql语句
            String sql = (String) MetaObjectHandler.getValue("delegate.boundSql.sql");

            //根据数据库类型添加分页功能
            String limitSql = null;
            sql = sql.trim();
            switch (dbType) {
                case MYSQL:
                    //有排序字段，排序，暂时一次只能针对一个字段排序
                    if (null != sortField) {
                        limitSql = sql + " order by " + sortField + " " + sortOrder
                                + " limit " + (currentPage - 1) * pageSize + "," + pageSize;
                    } else {
                        //没有排序字段
                        limitSql = sql + " limit " + (currentPage - 1) * pageSize + "," + pageSize;
                    }
                    break;
            }
            //替换原有sql语句
            MetaObjectHandler.setValue("delegate.boundSql.sql", limitSql);
        }
        return invocation.proceed();
    }

    @Override
    public Object plugin(Object o) {
        return Plugin.wrap(o, this);
    }

    @Override
    public void setProperties(Properties properties) {
        String limitSize = properties.getProperty("limit", "10");
        this.pageSize = Integer.valueOf(limitSize);
        this.dbType = DbTypeEnum.valueOf(properties.getProperty("dbType", "MYSQL"));
    }
}
```


分页参数 ```PaginationQuery```
```java
@Data
public class PaginationQuery {

    protected Integer size;

    protected Integer page;

    protected String sortField;

    protected SortOrder sortOrder;

}
```

``` StatementHandler ``` 是一个接口，定义了一系列 ```sql``` 操作。
```java
public interface StatementHandler {

  Statement prepare(Connection connection, Integer transactionTimeout)
      throws SQLException;

  void parameterize(Statement statement)
      throws SQLException;

  void batch(Statement statement)
      throws SQLException;

  int update(Statement statement)
      throws SQLException;

  <E> List<E> query(Statement statement, ResultHandler resultHandler)
      throws SQLException;

  <E> Cursor<E> queryCursor(Statement statement)
      throws SQLException;

  BoundSql getBoundSql();

  ParameterHandler getParameterHandler();

}
```
在拦截器中,通过
```java
StatementHandler statementHandler = (StatementHandler) invocation.getTarget();
```
获取到接口，默认实现是 ```RoutingStatementHandler```。

```java
public class RoutingStatementHandler implements StatementHandler {

  private final StatementHandler delegate;

  public RoutingStatementHandler(Executor executor, MappedStatement ms, Object parameter, RowBounds rowBounds, ResultHandler resultHandler, BoundSql boundSql) {

    switch (ms.getStatementType()) {
      case STATEMENT:
        delegate = new SimpleStatementHandler(executor, ms, parameter, rowBounds, resultHandler, boundSql);
        break;
      case PREPARED:
        delegate = new PreparedStatementHandler(executor, ms, parameter, rowBounds, resultHandler, boundSql);
        break;
      case CALLABLE:
        delegate = new CallableStatementHandler(executor, ms, parameter, rowBounds, resultHandler, boundSql);
        break;
      default:
        throw new ExecutorException("Unknown statement type: " + ms.getStatementType());
    }

  }

  @Override
  public Statement prepare(Connection connection, Integer transactionTimeout) throws SQLException {
    return delegate.prepare(connection, transactionTimeout);
  }

  @Override
  public void parameterize(Statement statement) throws SQLException {
    delegate.parameterize(statement);
  }

  @Override
  public void batch(Statement statement) throws SQLException {
    delegate.batch(statement);
  }

  @Override
  public int update(Statement statement) throws SQLException {
    return delegate.update(statement);
  }

  @Override
  public <E> List<E> query(Statement statement, ResultHandler resultHandler) throws SQLException {
    return delegate.query(statement, resultHandler);
  }

  @Override
  public <E> Cursor<E> queryCursor(Statement statement) throws SQLException {
    return delegate.queryCursor(statement);
  }

  @Override
  public BoundSql getBoundSql() {
    return delegate.getBoundSql();
  }

  @Override
  public ParameterHandler getParameterHandler() {
    return delegate.getParameterHandler();
  }
}
```
根据 ```StatementType ``` 处理相应情况。
拿到statementHandler后，通过
```java
MetaObject MetaObjectHandler = SystemMetaObject.forObject(statementHandler);
```
去获取它的包装对象，再包装对象去获取各种服务。
RoutingStatementHandler中delegate是私有的
```java
（private final StatementHandler delegate;），
```
无法直接获取，所以这里只有通过反射来获取啦。
MappedStatement是保存了一个sql语句节点的所有信息的包装类，可以通过它获取到节点中的所有信息。
在分页拦截器中 ，获取 ```id``` 值，判断```id``` 是否以 ```ByPage``` 结尾。
通过StatementHandler的包装类，不光能拿到MappedStatement，还可以拿到下面的数据：
```java
    public abstract class BaseStatementHandler implements StatementHandler {
    protected final Configuration configuration;
    protected final ObjectFactory objectFactory;
    protected final TypeHandlerRegistry typeHandlerRegistry;
    protected final ResultSetHandler resultSetHandler;
    protected final ParameterHandler parameterHandler;
    protected final Executor executor;
    protected final MappedStatement mappedStatement;
    protected final RowBounds rowBounds;
    protected BoundSql boundSql;

    protected BaseStatementHandler(Executor executor, MappedStatement mappedStatement, Object parameterObject, RowBounds rowBounds, ResultHandler resultHandler, BoundSql boundSql) {
        this.configuration = mappedStatement.getConfiguration();
        this.executor = executor;
        this.mappedStatement = mappedStatement;
        this.rowBounds = rowBounds;
        this.typeHandlerRegistry = this.configuration.getTypeHandlerRegistry();
        this.objectFactory = this.configuration.getObjectFactory();
        if(boundSql == null) {
            this.generateKeys(parameterObject);
            boundSql = mappedStatement.getBoundSql(parameterObject);
        }

        this.boundSql = boundSql;
        this.parameterHandler = this.configuration.newParameterHandler(mappedStatement, parameterObject, boundSql);
        this.resultSetHandler = this.configuration.newResultSetHandler(executor, mappedStatement, rowBounds, this.parameterHandler, resultHandler, boundSql);
    }
```
上面的所有数据都可以通过反射拿到。

几个重要的参数：
- Configuration：所有配置的相关信息。
- ResultSetHandler：用于拦截执行结果的组装。
- ParameterHandler：拦截执行Sql的参数的组装。
- Executor：执行Sql的全过程，包括组装参数、组装结果和执行Sql的过程。
- BoundSql：执行的Sql的相关信息。

接下来我们通过如下代码拿到请求时的参数（反射）。
```java
            //获取请求时的参数,
            Object param = parameterHandler.getParameterObject();
            String sortField = null;
            String sortOrder = null;
            //所有分页请求参数都要继承PaginationQuery，方便读取分页数据
            if (param instanceof PaginationQuery) {
                PaginationQuery paginationQuery = (PaginationQuery) param;
           } 
 
```
拿到分页参数后，就可以组装分页语句。
最后通过
```java
MetaObjectHandler.setValue("delegate.boundSql.sql", limitSql);
```
将原始的sql语句替换成分页语句。

## 注册拦截器
将 ```PageInterceptor``` 注册spring 容器中即可完成拦截器注册
```java
@Configuration
public class MapperConfig {
    //注册插件
    @Bean
    public PageInterceptor pageInterceptor() {
        PageInterceptor pageInterceptor = new PageInterceptor();
        //设置参数，比如阈值等，可以在配置文件中配置，这里直接写死便于测试
        Properties properties = new Properties();
        properties.setProperty("limit", "10");
        properties.setProperty("dbType", "MYSQL");
        pageInterceptor.setProperties(properties);
        return pageInterceptor;
    }
}
```


## 简单sql查询
可以通过 [MyBatis Generator](https://mybatis.org/generator/reference/plugins.html)等插件直接生成代码，减少重复工作

初期先自己写 ```sql```语句,全部用注解实现，不再使用 ```xml``` 文件编写 ```sql``` 语句

以日志分页查询为例，除了分页，还需要根据关键词查询，根据状态和类型进行筛选。
直接在 ```Select``` 注解中写sql语句可以借助 ```<script>``` 标签编写复发sql语句，但是看起来不好看。可以使用 ```SelectProvider``` 提供 ```sql``` 语句。
```java
/**
 * @author Clinton Begin
 */
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface SelectProvider {

  /**
   * Specify a type that implements an SQL provider method.
   *
   * @return a type that implements an SQL provider method
   */
  Class<?> type();

  /**
   * Specify a method for providing an SQL.
   *
   * <p>
   * Since 3.5.1, this attribute can omit.
   * If this attribute omit, the MyBatis will call a method that decide by following rules.
   * <ul>
   *   <li>
   *     If class that specified the {@link #type()} attribute implements the {@link org.apache.ibatis.builder.annotation.ProviderMethodResolver},
   *     the MyBatis use a method that returned by it
   *   </li>
   *   <li>
   *     If cannot resolve a method by {@link org.apache.ibatis.builder.annotation.ProviderMethodResolver}(= not implement it or it was returned {@code null}),
   *     the MyBatis will search and use a fallback method that named {@code provideSql} from specified type
   *   </li>
   * </ul>
   *
   * @return a method name of method for providing an SQL
   */
  String method() default "";

}
```
分页查询mapper ,通过```SelectProvider``` 从```SystemLogProvider``` 中获取查询sql语句,对应的方法为 ```selectByPage```
```java
    @Results({
            @Result(column = "id", property = "id", id = true),
            @Result(column = "type", property = "type"),
            @Result(column = "remark", property = "remark"),
            @Result(column = "create_at", property = "createAt"),
            @Result(column = "create_by", property = "createBy"),
    })
    @SelectProvider(type = SystemLogProvider.class, method = "selectByPage")
    List<SystemLogEntity> selectByPage(SystemLogQuery query);

```

```SystemLogProvider```,
使用 ```SQL``` 组装查询条件， ```SELECT``` 对应 ```sql```  语法中的 ```select``` , ```WHERE``` 相当于 ```where``` 。
如果是多个参数，要参数直接的连接，用 ```and``` 还是```or```,目前统一用```and```。
```java
    class SystemLogProvider {
        public String selectByPage(SystemLogQuery query) {
            SQL sql = new SQL();
            sql.SELECT("id")
                    .SELECT("type")
                    .SELECT("status")
                    .SELECT("remark")
                    .SELECT("create_at")
                    .SELECT("create_by")
                    .FROM("system_log");
            if (!query.isEmpty()) {
                sql.WHERE(query.where());
            }
            return sql.toString();
        }

        public String count(SystemLogQuery query) {
            SQL sql = new SQL();
            sql.SELECT("count(*)").FROM("system_log");
            if (!query.isEmpty()) {
                sql.WHERE(query.where());
            }
            return sql.toString();
        }
    }
```
where()组装查询条件,相当于用代码组装xml，不过不需要xml标签。
```java
    public String where() {
        List<String> where = new ArrayList<>();
        if (null != keyWord && !"".equalsIgnoreCase(keyWord)) {
            where.add(" key_word = #{keyWord}");
        }

        if (null != logType && !logType.isEmpty()) {
            StringBuilder typeBuilder = new StringBuilder();
            typeBuilder.append(" type in ");
            typeBuilder.append(" ( ");
            boolean comma = false;
            for (int k = 0; k < logType.size(); k++) {
                if (comma) {
                    typeBuilder.append(" , ");
                } else {
                    comma = true;
                }
                typeBuilder.append("#{logType[" + k + "]}");
            }
            typeBuilder.append(" ) ");
            where.add(typeBuilder.toString());
        }

        if (null != status && !status.isEmpty()) {
            StringBuilder statusBuilder = new StringBuilder();
            statusBuilder.append(" status in ");
            statusBuilder.append(" ( ");
            boolean comma = false;
            for (int k = 0; k < status.size(); k++) {
                if (comma) {
                    statusBuilder.append(" , ");
                } else {
                    comma = true;
                }
                statusBuilder.append("#{status[" + k + "]}");
            }
            statusBuilder.append(" ) ");
            where.add(statusBuilder.toString());
        }

        boolean first = true;
        StringBuilder builder = new StringBuilder();
        for (String query : where) {
            if (first) {
                builder.append(query);
                first = false;
            } else {
                builder.append(" and ").append(query);
            }
        }
        return builder.toString();
    }
```
