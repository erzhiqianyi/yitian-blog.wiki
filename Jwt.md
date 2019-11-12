# 使用Jwt
项目前后端分离，使用 [jwt](https://jwt.io/) 作为前后端通信凭证。
- [管理员表优化](#管理员表优化)
- [添加Jwt依赖](#添加Jwt依赖)
- [生成Jwt](#生成Jwt)
- [校验Jwt](#校验Jwt)

## 管理员表优化
管理员表添加一个新的字段, ```uuid``` 用户id,唯一的随机字符字符串
```sql
drop table if exists administrator;
CREATE TABLE `administrator` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `email` varchar(50) NOT NULL unique COMMENT '邮箱',
  `nickname` varchar(50) NOT NULL COMMENT '昵称',
  `username` varchar(50) DEFAULT NULL COMMENT '用户名',
  `password` varchar(500) NOT NULL COMMENT '密码',
  `uuid` varchar(128) NOT NULL  unique COMMENT '用户id,随机字符串',
  `create_at` bigint(13) NOT NULL,
  `update_at` bigint(13) NOT NULL,
  `create_by` bigint(20) NOT NULL,
  `update_by` bigint(20) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `email_index` (`email`),
  KEY `username_index` (`username`),
  KEY `uuid_index` (`uuid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='管理人员';
```
### 添加Jwt依赖
```jwt``` 只定义了标准，不同语言有不同的实现。java 的实现有 [jose4j](https://bitbucket.org/b_c/jose4j/wiki/Home)、 [Nimbus-JOSE-JWT](https://bitbucket.org/connect2id/nimbus-jose-jwt/wiki/Home) 、[jjwt](https://github.com/jwtk/jjwt)、[fusionauth-jwt](https://github.com/fusionauth/fusionauth-jwt)、 [vertx-auth](https://github.com/vert-x3/vertx-auth) 等。本项目使用 ```jjwt``` 。

maven依赖如下
```xml
<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
    <version>0.9.1</version>
</dependency>
```
### 生成Jwt
新建 ```AuthBo``` ,用来处理  ```jwt``` 生成和校验 
```java
@Getter
public class AuthUserBo {
    //用户名
    private String name;
    //签发时间
    private Instant issueAt;
    //过期时间
    private Instant expirationAt;

    public AuthUserBo(String name, long expiration, TemporalUnit unit) {
        this.name = name;
        Instant now = Instant.now();
        this.issueAt = now;
        this.expirationAt = now.plus(expiration, unit);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof AuthUserBo)) return false;
        AuthUserBo that = (AuthUserBo) o;
        return getName().equals(that.getName()) &&
                getIssueAt().getLong(INSTANT_SECONDS) == that.getIssueAt().getLong(INSTANT_SECONDS) &&
                getExpirationAt().getLong(INSTANT_SECONDS) == that.getExpirationAt().getLong(INSTANT_SECONDS);
    }

    @Override
    public int hashCode() {
        return Objects.hash(getName(), getIssueAt().getLong(INSTANT_SECONDS), getExpirationAt().getLong(INSTANT_SECONDS));
    }
}
```
生成token，需要传入加密算法和密钥
```java
    public String token(SignatureAlgorithm alg,String secret) {
        secret = Base64.getEncoder().encodeToString(secret.getBytes());
        return Jwts.builder()
                .setSubject(name)
                .setIssuedAt(Date.from(issueAt))
                .setExpiration(Date.from(expirationAt))
                .signWith(alg, secret)
                .compact();
    }

```
### 校验Jwt
根据 ```jwt``` 和密钥，得到 ```AuthUserBo```。
```java
    public AuthUserBo(String token, String secret) {
        Claims claims = Jwts.parser()
                .setSigningKey(Base64.getEncoder().encodeToString(secret.getBytes()))
                .parseClaimsJws(token)
                .getBody();
        this.name = claims.getSubject();
        this.issueAt = claims.getIssuedAt().toInstant();
        this.expirationAt = claims.getExpiration().toInstant();
    }

```