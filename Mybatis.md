## 数据库配置
数据库操作使用mybatis。
本部分介绍数据库配置，使用mybatis,以及响应式编程下的jdbc配置。
- [数据库创建](#数据库创建)
    - [创建数据库](#创建数据库)
    - [添加表](#添加表)
- [使用mybatis](#使用mybatis)
    - [添加依赖](#添加依赖)
    - [配置数据库连接属性](配置数据库连接属性)
    - [添加mapper](#添加mapper)
    - [测试mapper](#测试mapper)
- [MyBatis Generator生成代码](#MyBatis-Generator生成代码)
    - [添加Mybatis Generator 插件](#添加Mybatis-Generator-插件)
    - [配置Mybatis Genenatr 插件](#配置Mybatis-Genenatr-插件)
- [reactive-jdbc](#reactive-jdbc)
    - [配置线程调度器](#配置线程调度器)
    - [添加响应式接口](#添加响应式接口)
    - [测试响应式接口](#测试响应式接口)

## 数据库创建
使用mysql数据库。
### 创建数据库
创建数据库 
```sql
create database yitian;
```
添加数据库账号
```sql
 create user 'yitian'@'localhost' identified by 'yitian';
```
赋予数据库账号权限
```sql
grant all on yitian.* to 'yitian'@'localhost';
```
### 添加表
新建系统配置表和管理人员表
- 系统配置表
```sql
CREATE TABLE `system_config` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL COMMENT '配置名字',
  `code` varchar(50) NOT NULL COMMENT '配置编码',
  `value` varchar(200) NOT NULL COMMENT '配置值',
  `create_at` bigint(13) NOT NULL,
  `update_at` bigint(13) NOT NULL,
  `create_by` int(11) NOT NULL,
  `update_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `code` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT '系统配置';
```
这里为code添加了索引。字符集指定为 ```utf8mb4``` ,方便存储 emoji。

- 管理人员表
```sql
CREATE TABLE `administrator` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(50) NOT NULL COMMENT '邮箱',
  `nickname` varchar(50) NOT NULL COMMENT '昵称',
  `username` varchar(50) NOT NULL COMMENT '用户名',
  `password` varchar(500) NOT NULL COMMENT '密码',
  `create_at` bigint(13) NOT NULL,
  `update_at` bigint(13) NOT NULL,
  `create_by` int(11) NOT NULL,
  `update_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `code` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='管理人员表';

```
## 使用mybatis
使用 [mybatis](http://www.mybatis.org/mybatis-3/zh/index.html) 作为orm框架。也可以使用 [Spring Data Jpa](https://spring.io/projects/spring-data-jpa), 专注于设计业务对象，框架自动根据业务对象生成对应的数据库表。使用 ```mybatis```的话，一般先设计数据库表结构，然后再生成相应的业务对象。可以使用 [MyBatis Generato](http://www.mybatis.org/generator/) 等工具直接逆向生成业务对象和基本的增删改

### 添加依赖
使用mysql、mybatis，需要的依赖有
- [mysql-connector-java](https://mvnrepository.com/artifact/mysql/mysql-connector-java)
- [MyBatis Spring Boot](https://mvnrepository.com/artifact/org.mybatis.spring.boot)

在pom文件中添加依赖
```xml
    <properties>
        <mybatis.version>2.0.1</mybatis.version>
    </properties>

    <dependencies>
        <!--  mysql 连接      -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>
        <!--  mysql 连接      -->

        <!--  mybatis       -->
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>${mybatis.version}</version>
        </dependency>

        <!-- https://mvnrepository.com/artifact/org.mybatis.spring.boot/mybatis-spring-boot-starter-test -->
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter-test</artifactId>
            <version>${mybatis.version}</version>
        </dependency>
        <!--  mybatis       -->
    </dependencies>

```

### 配置数据库连接属性
在application.yml中配置数据库连接属性。
```yml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/blog?useSSL=false&allowPublicKeyRetrieval=true&useLegacyDatetimeCode=false&serverTimezone=Asia/Shanghai
    username: blog
    password: blog
    driverClassName: com.mysql.cj.jdbc.Driver
    maximum-pool-size: 100
```
启动项目，如果没有报错，则说明配置成功。
### 添加mapper
mybatis的mapper是一个接口，与数据库交互的入口。可以在mapper里用注解直接定义sql语句，或关联对应的xml，在xml里写sql语句。我倾向于直接用注解在java文件里写sql语句。

要配置扫描路径
```java
@SpringBootApplication
@MapperScan({"com.erzhiqianyi.yitan.**.mapper"})
public class BlogApplication {
}
```


```SystemConfigEntity.java```
```java
@Data
@ToString
@EqualsAndHashCode(callSuper = false)
public class SystemConfigEntity {
    private Long id;
    private String name;
    private String code;
    private String value;
    private Long createAt;
    private Long updateAt;
    private Long createBy;
    private Long updateBy;
}
```
```SystemConfigMapper.java```
```java
@Mapper
public interface SystemConfigMapper {
    @Insert({
            " insert into ",
            " system_config ",
            " ( ",
            "name, code, value, ",
            "create_at, update_at, create_by, update_by",
            ") ",
            " values ",
            " ( ",
            " #{name} , ", "#{code} , ", "#{value} , ",
            " #{createAt} , ", "#{updateAt} , ", "#{createBy} , ", "#{updateBy}",
            " ) "
    })
    @SelectKey(statement = "SELECT LAST_INSERT_ID()", keyProperty = "id", before = false, resultType = Long.class)
    Integer insert(SystemConfigEntity config);

    @Select({
            " select ",
            " id, name, code, value ",
            " from system_config",
            " where",
            " code = #{code} "
    })
    @Results({
            @Result(column="id", property="id",  id=true),
            @Result(column="name", property="name"),
            @Result(column="code", property="code" ),
            @Result(column="value", property="value"),
    })
    Optional<SystemConfigEntity> selectByCode(String code);
}
```
### 测试mapper
```SystemConfigMapperTest.java```
```java
@SpringBootTest(classes = YitianApplication.class)
@RunWith(SpringRunner.class)
@Log4j2
class SystemConfigMapperTest {

    @Autowired
    private SystemConfigMapper systemConfigMapper;

    @Test
    void insert() {
        SystemConfigEntity entity = new SystemConfigEntity();
        entity.setName("博客名字");
        entity.setCode("SYSTEM_NAME");
        entity.setValue("二之前一的博客");
        entity.setCreateAt(System.currentTimeMillis());
        entity.setUpdateAt(System.currentTimeMillis());
        entity.setCreateBy(1l);
        entity.setUpdateBy(1l);
        Optional<SystemConfigEntity> optional = systemConfigMapper.selectByCode(entity.getCode());
        if (!optional.isPresent()) {
            Integer id = systemConfigMapper.insert(entity);
            assertNotNull(id);
        }
    }

    @Test
    public void selectByCode() {
        String code = "SYSTEM_NAME";
        Optional<SystemConfigEntity> optional = systemConfigMapper.selectByCode("SYSTEM_NAME");
        assertTrue(optional.isPresent());
        assertEquals(code,optional.get().getCode());


    }


}
```

## MyBatis Generator生成代码
使用mybatis比较大的问题是：改了表结构后，要重新生成相应代码。如果每次都手动去改，工作量会比较大，还可能遗漏。
可以使用 MyBatis Generator 等工具生成代码，避免手动操作。相比之下，Spring Data Jpa 和 Hiberanate 就方便很多了，直接改业务对象就可以了。我也在想，为什么要用mybatis？我也没想好，大家都用，就用吧。

[MyBatis Generator文档](http://www.mybatis.org/generator/index.html)

本项目使用 ```maven``` 作为 ```build``` 工具，推荐使用 ```maven插件``` 来安装使用 ```Mybatis Genenator```。

### 添加Mybatis Generator 插件
在pom文件中添加插件，注意 ```overwrite``` 要设为 true，重复执行生成命令时，会覆盖已经存在得文件。如果为 false ,遇到同名文件不会覆盖，而是添加后缀，如果存在一个同名得文件，则后缀为1，两个则为2。
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>org.mybatis.generator</groupId>
                <artifactId>mybatis-generator-maven-plugin</artifactId>
                <version>1.3.7</version>
                 <configuration>
                    <!-- 重写已经存在得文件  -->
                    <overwrite>true</overwrite>
                </configuration>
            </plugin>
        </plugins>
    </build>
```
运行命令
```
mvn mybatis-generator:generate
```
任务执行失败，提示
```
spring-boot-blog\src\main\resources\generatorConfig.xml does not exist -> [Help 1]
```
### 配置Mybatis Genenatr 插件
在 ```resources``` 目录下新建 ```generatorConf.xml```,配置插件生成规则。
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE generatorConfiguration
        PUBLIC "-//mybatis.org//DTD MyBatis Generator Configuration 1.0//EN"
        "http://mybatis.org/dtd/mybatis-generator-config_1_0.dtd">
<generatorConfiguration>
    <!-- 引入配置文件 -->
    <properties resource="generatorConfig.xml"/>
    <classPathEntry
            location="C:/Users/二之前一/.m2/repository/mysql/mysql-connector-java/8.0.16/mysql-connector-java-8.0.16.jar"/>
    <context id="default" targetRuntime="MyBatis3">
        <!-- 生成的Java文件的编码 -->
        <property name="javaFileEncoding" value="UTF-8"/>
        <!-- 格式化java代码 -->
        <property name="javaFormatter" value="org.mybatis.generator.api.dom.DefaultJavaFormatter"/>
        <!-- JavaBean 实现 序列化 接口 -->
        <plugin type="org.mybatis.generator.plugins.SerializablePlugin"/>

        <!-- genenat entity时,生成toString -->
        <plugin type="org.mybatis.generator.plugins.ToStringPlugin"/>

        <!-- 是否去除自动生成的注释 true：是 ： false:否 -->
        <commentGenerator>
            <property name="suppressAllComments" value="true"/>
            <!--生成的注释包含时间戳-->
            <property name="suppressDate" value="true"/>
        </commentGenerator>
        <!--数据库连接的信息：驱动类、连接地址、用户名、密码 -->
        <jdbcConnection driverClass="com.mysql.cj.jdbc.Driver"
                        connectionURL="jdbc:mysql://localhost:3306/blog?useUnicode=true&amp;characterEncoding=utf-8&amp;useSSL=false&amp;serverTimezone=Asia/Shanghai"
                        userId="blog"
                        password="blog">
            <property name="useInformationSchema" value="true"/>
        </jdbcConnection>
        <!-- 默认false，把JDBC DECIMAL 和 NUMERIC 类型解析为 Integer，为 true时把JDBC DECIMAL 和
            NUMERIC 类型解析为java.math.BigDecimal -->
        <javaTypeResolver>
            <property name="forceBigDecimals" value="true"/>
        </javaTypeResolver>
        <!-- targetProject:生成PO类的位置 -->
        <javaModelGenerator
                targetPackage="com.erzhiqianyi.blog.dao.entity.user"
                targetProject="src/main/java">
            <!-- enableSubPackages:是否让schema作为包的后缀 -->
            <property name="enableSubPackages" value="true"/>
            <!-- 从数据库返回的值被清理前后的空格 -->
            <property name="trimStrings" value="true"/>
        </javaModelGenerator>

        <javaClientGenerator type="ANNOTATEDMAPPER"
                             targetPackage="com.erzhiqianyi.blog.dao.mapper.user"
                             targetProject="src/main/java">
            <property name="enableSubPackages" value="false"/>
        </javaClientGenerator>

        <!--schema:数据库的schema,可以使用SQL通配符匹配。如果设置了该值，生成SQL的表名会变成如schema.tableName的形式。-->
        <!--enableXXX:XXX代表多种SQL方法，该属性用来指定是否生成对应的XXX语句。-->
        <table tableName="user"
               domainObjectName="UserEntity"
               mapperName="UserMapper"
               sqlProviderName="UserMapperProvider"
               enableInsert="true"
               enableCountByExample="true"
               enableSelectByPrimaryKey="true"
               enableSelectByExample="true"
               enableUpdateByExample="true"
               enableUpdateByPrimaryKey="true"
               enableDeleteByExample="false">
               <!--  插入数据时返回自增组件 -->
             <generatedKey column="id" sqlStatement="MySql" identity="true"/>
        </table>
    </context>
</generatorConfiguration>
```
配置好后，执行
```
mvn mybatis-generator:generate
```
提示
```
[INFO] BUILD SUCCESS

```
则说明生成成功,注意在启动类中定义 mapper 扫码路径 


## reactive-jdbc
项目使用 ```Webflux``` 实现响应式编程，但是目前的 ```jdbc``` 还是阻塞的，Spring 提供的 [Spring Data R2DBC](https://spring.io/projects/spring-data-r2dbc) 暂时不支持 Mysql 。第三方的实现有 [rxjava2-jdbc](https://github.com/davidmoten/rxjava2-jdbc)。也可以自己封装一个，我选择自己封装一个，在mybatis生成的代码基础上封装一个。

封装的核心是在不同的线程上调度阻塞任务。
### 配置线程调度器
关于 ```Scheduler```, 参考[Reactor调度器与线程模型——响应式Spring的道法术器](https://blog.51cto.com/liukang/2093683)。
在启动类中定义 ```Scheduler```
```BlogApplication.java```
```java
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import reactor.core.scheduler.Scheduler;
import reactor.core.scheduler.Schedulers;

import java.util.concurrent.Executors;

@SpringBootApplication
@MapperScan({"com.erzhiqianyi.blog.dao.mapper.user"})
public class BlogApplication {

    @Value("${spring.datasource.maximum-pool-size}")
    private int connectionPoolSize;

    @Bean
    public Scheduler jdbcScheduler() {
        return Schedulers.fromExecutor(Executors.newFixedThreadPool(connectionPoolSize));
    }

    public static void main(String[] args) {
        SpringApplication.run(BlogApplication.class, args);
    }

}
```

### 添加响应式接口
新建响应式接口，封装mapper。
```UserRepository.java```
```java
import com.erzhiqianyi.blog.dao.entity.user.UserEntity;
import reactor.core.publisher.Mono;

public interface UserRepository {
    //查询单个，返回Mono
    Mono<UserEntity> findUserById(Integer id);
}

```

```UserRepositoryImpl.java```
```java
import com.erzhiqianyi.blog.dao.entity.user.UserEntity;
import com.erzhiqianyi.blog.dao.mapper.user.UserMapper;
import com.erzhiqianyi.blog.dao.reactor.user.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;
import reactor.core.publisher.Mono;
import reactor.core.scheduler.Scheduler;

@Service
public class UserRepositoryImpl implements UserRepository {

    //执行sql的线程调度器
    @Autowired
    @Qualifier("jdbcScheduler")
    private Scheduler jdbcScheduler;

    //阻塞式mapper
    @Autowired
    private UserMapper userMapper;

    @Override
    public Mono<UserEntity> findUserById(Integer id) {
        return Mono.justOrEmpty(id)
                .map(userId -> userMapper.selectByPrimaryKey(id))
                .subscribeOn(jdbcScheduler);//切换线程执行环境,指定线程在jdbc调度器上执行
    }
}
```
### 测试响应式接口
```UserRepositoryImplTest.java```
```java
import com.erzhiqianyi.blog.BlogApplication;
import com.erzhiqianyi.blog.dao.entity.user.UserEntity;
import com.erzhiqianyi.blog.dao.reactor.user.UserRepository;
import lombok.extern.log4j.Log4j2;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;
import reactor.test.StepVerifier;

@SpringBootTest(classes = BlogApplication.class)
@RunWith(SpringRunner.class)
@Log4j2
public class UserRepositoryImplTest {

    @Autowired
    private UserRepository userRepository;

    @Test
    public void findUserById() {
        StepVerifier.create(
                userRepository.findUserById(1)
                        .map(UserEntity::getUsername)
        )
                .expectNext("admin")
                .expectComplete()
                .verify();//验证之前什么都不会执行，如果不执行verify(),不会连接数据库去查询数据。
    }
}
```

可以将 ```verify()``` 注释掉，将日志级别设为 ```debug``` ，看打印出来的日志。
```yml
logging:
  level:
    com:
      erzhiqianyi:
        yitian: debug
```
未开启 verify() 日志如下
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/log_without_verify.PNG?raw=true)

开启 verify() 日志如下
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/log_with_verify.PNG?raw=true)


直接测试 UserMapper.selectByPrimaryKey() ,日志如下
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/log_bllok_jdbc.PNG?raw=true)

发现直接运行 Mapper,所有操作都是 ```Main```线程上。经过封装后，sql查询不是在 ```Main``` 线程上，而是 ```pool-1-thread-1``` 上。