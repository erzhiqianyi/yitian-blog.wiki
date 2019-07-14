## 数据库配置
本部分介绍数据库配置，使用mybatis,以及响应式编程下的jdbc配置。
- [数据库创建](#数据库创建)
    - [创建数据库](#创建数据库)
    - [添加表](#添加表)
- [使用mybatis](#使用mybatis)
    - [添加依赖](#添加依赖)
    - [配置数据库连接属性](配置数据库连接属性)
    - [添加mapper](#添加mapper)
    - [测试mapper](#测试mapper)
    - [MyBatis Generator生成代码](MyBatis-Generator生成代码)
- [reactive-jdbc](#reactive-jdbc)
## 数据库创建
使用mysql数据库。
### 创建数据库
创建数据库 
```sql
create database blog;
```
添加数据库账号
```sql
 create user 'blog'@'localhost' identified by 'blog';
```
赋予数据库账号权限
```sql
grant all on blog.* to 'blog'@'localhost';
```
### 添加表
新建一张用户表
```sql
CREATE TABLE `user`
(
    `id`         int(11) PRIMARY KEY auto_increment,
    `username`   varchar(50)                  NOT NULL COMMENT '用户名',
    `email`      varchar(50)                  NOT NULL COMMENT '邮箱',
    `password`   varchar(300)                  NOT NULL COMMENT '密码',
    `create_at`  BIGINT(13)                    NOT NULL,
    `update_at`  BIGINT(13)                    NOT NULL,
    `create_by`  INT(11)                       NOT NULL,
    `update_by`  INT(11)                       NOT NULL,
    index(email),
    index(username)
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4;
```
这里为email和username添加了索引，方便直接用email和username查询。字符集指定为 ```utf8mb4``` ,方便存储 emoji。

## 使用mybatis
使用 [mybatis](http://www.mybatis.org/mybatis-3/zh/index.html) 作为orm框架。也可以使用 [Spring Data Jpa](https://spring.io/projects/spring-data-jpa), 专注于设计业务对象，框架自动根据业务对象生成对应的数据库表。使用 ```mybatis```的话，一般先设计数据库表结构，然后再生成相应的业务对象。可以使用 [MyBatis Generato](http://www.mybatis.org/generator/) 等工具直接逆向生成业务对象和基本的增删改

### 添加依赖
使用mysql、mybatis，需要的依赖有
- [mysql-connector-java](https://mvnrepository.com/artifact/mysql/mysql-connector-java)
- [MyBatis Spring Boot](https://mvnrepository.com/artifact/org.mybatis.spring.boot)

在pom文件中添加依赖
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.1.6.RELEASE</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.erzhiqianyi</groupId>
    <artifactId>spring-boot-blog</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>sprint boot blog</name>
    <description>a blog based on spring boot</description>

    <properties>
        <java.version>10</java.version>
        <mybatis.version>2.0.1</mybatis.version>
        <swagger.version>3.0.0-SNAPSHOT</swagger.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webflux</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.projectreactor</groupId>
            <artifactId>reactor-test</artifactId>
            <scope>test</scope>
        </dependency>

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

        <!-- swagger2 依赖   -->
        <!-- https://mvnrepository.com/artifact/io.springfox/springfox-swagger2 -->
        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger2</artifactId>
            <version>${swagger.version}</version>
        </dependency>

        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-spring-webflux</artifactId>
            <version>${swagger.version}</version>
        </dependency>

        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger-ui</artifactId>
            <version>${swagger.version}</version>
        </dependency>
        <!-- swagger2 依赖   -->

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>


    <repositories>
        <repository>
            <id>oss-snapshot</id>
            <name>OSS Snapshot</name>
            <url>http://oss.jfrog.org/oss-snapshot-local</url>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
</project>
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
```UserEntity.java```
```java
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.ToString;

@Data
@EqualsAndHashCode(callSuper = false)
@ToString
public class UserEntity {
    private Integer id ;
    private String username;
    private String email;
    private String password;
    private Long createAt;
    private String createBy;
    private String updateAt;
    private String updateBy;
}
```
```UserMapper.java```
```java
import com.erzhiqianyi.blog.dao.entity.user.UserEntity;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.Select;

import java.util.Optional;

@Mapper
public interface UserMapper {

    @Select({
            " select ",
            " id, username, email, password ",
            " from user ",
            " where",
            " id = #{id}"
    })
    Optional<UserEntity> selectById(@Param("id") Integer id);
}
```
### 测试mapper
```UserMapperTest.java```
```java
import com.erzhiqianyi.blog.BlogApplication;
import com.erzhiqianyi.blog.dao.entity.user.UserEntity;
import lombok.extern.log4j.Log4j2;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;

import java.util.Optional;

import static org.junit.Assert.*;

@SpringBootTest(classes = BlogApplication.class)
@RunWith(SpringRunner.class)
@Log4j2
public class UserMapperTest {

    @Autowired
    private UserMapper userMapper;

    @Test
    public void selectById() {
        Optional<UserEntity> optional = userMapper.selectById(1);
        assertTrue(optional.isPresent());
    }
}
```

### MyBatis Generator生成代码
使用mybatis比较大的问题是：改了表结构后，要重新生成相应代码。如果每次都手动去改，工作量会比较大，还可能遗漏。

## reactive-jdbc

