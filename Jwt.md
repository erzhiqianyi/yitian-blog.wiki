# 使用Jwt
项目前后端分离，使用 [jwt](https://jwt.io/) 作为前后端通信凭证。
- [添加Jwt依赖](#添加Jwt依赖)
- [Jwt生成和校验](#Jwt生成和校验)
    - [生成Jwt](#生成Jwt)
    - [校验Jwt](#校验Jwt)
    - [测试](#测试)
- [密码加密工具](#密码加密工具)
- [实现UserDetails](#实现UserDetails)
- [实现ReactiveAuthenticationManager](#实现ReactiveAuthenticationManager)
## 添加Jwt依赖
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
## Jwt生成和校验
### 生成Jwt
新建 ```AuthTokenBo``` ,用来处理  ```jwt``` 生成和校验 
```java
@Getter
public class AuthTokenBo {

    //用户id
    private String uuid;

    //签发时间
    private Instant issueAt;

    //过期时间
    private Instant expirationAt;

    //其他数据
    Map<String, Object> claims;



    public AuthTokenBo(String uuid, long expiration, TemporalUnit unit, Map<String, Object> claims) {
        this.uuid = uuid;
        this.issueAt = Instant.now();
        this.expirationAt = issueAt.plus(expiration, unit);
        this.claims = null == claims ? new HashMap<>() : claims;
    }

        @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof AuthTokenBo)) return false;
        AuthTokenBo that = (AuthTokenBo) o;
        return getUuid().equals(that.getUuid()) &&
                getIssueAt().getLong(INSTANT_SECONDS) == that.getIssueAt().getLong(INSTANT_SECONDS) &&
                getExpirationAt().getLong(INSTANT_SECONDS) == that.getExpirationAt().getLong(INSTANT_SECONDS);
    }

    @Override
    public int hashCode() {
        return Objects.hash(uuid, issueAt.getLong(INSTANT_SECONDS), expirationAt.getLong(INSTANT_SECONDS));
    }

```
生成token，需要传入加密算法和密钥
```java
    public String token(SignatureAlgorithm alg,String secret) {
        secret = Base64.getEncoder().encodeToString(secret.getBytes());
        return Jwts.builder()
                .setClaims(claims)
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
        this.claims = claims;
    }

```
### 测试
```java
class AuthTokenBoTest {

    @Test
    void token() {
        String uuid = UUID.randomUUID().toString();
        String secret = "124325546";
        AuthTokenBo tokenBo = new AuthTokenBo(uuid, 100l, ChronoUnit.SECONDS, null);
        String token = tokenBo.token(SignatureAlgorithm.HS512, secret);
        AuthTokenBo encodeBo = new AuthTokenBo(token, secret);
        assertEquals(tokenBo.getUuid(), encodeBo.getUuid());
        assertTrue(tokenBo.equals(encodeBo));

    }
}
```
## 密码加密工具
密码不能明文保存到数据库中，保存前要加密，校验时也要用加密后校验。

spring security 提供了 ```PasswordEncoder``` 接口,在接口实现中添加加密逻辑,需要添加 ```spring-boot-starter-security```

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

```java
public interface PasswordEncoder {
    String encode(CharSequence var1);

    boolean matches(CharSequence var1, String var2);

    default boolean upgradeEncoding(String encodedPassword) {
        return false;
    }
}
```
使用 ```PBKDF2WithHmacSHA512```算法进行加密

```MyPasswordEncoder.java```
```java
    @Value("${app.password.encoder.secret}")
    private String secret;

    @Value("${app.password.encoder.iteration}")
    private Integer iteration;

    @Value("${app.password.encoder.length}")
    private Integer keyLength;

    @Value("${app.password.encoder.algorithm}")
    private String  algorithm;

    @Override
    public String encode(CharSequence charSequence) {
        try {
            byte[] result = SecretKeyFactory.getInstance(algorithm)
                    .generateSecret(new PBEKeySpec(charSequence.toString().toCharArray(), secret.getBytes(), iteration, keyLength))
                    .getEncoded();
            return Base64.getEncoder().encodeToString(result);
        } catch (NoSuchAlgorithmException | InvalidKeySpecException ex) {
            throw new RuntimeException(ex);
        }
    }

    @Override
    public boolean matches(CharSequence charSequence, String s) {
        return encode(charSequence).equals(s);
    }
```
在 ```yml``` 中配置相关属性
```yml
app:
  password:
    encoder:
      secret: 123456789
      iteration: 32
      length: 256
      algorithm: PBKDF2WithHmacSHA512
```
## 实现UserDetails
要使用 ```Spring Security``` 进行权限校验，需要实现```UserDetails``` 接口
```java
public interface UserDetails extends Serializable {
	// ~ Methods
	// ========================================================================================================

	/**
	 * Returns the authorities granted to the user. Cannot return <code>null</code>.
	 *
	 * @return the authorities, sorted by natural key (never <code>null</code>)
	 */
	Collection<? extends GrantedAuthority> getAuthorities();

	/**
	 * Returns the password used to authenticate the user.
	 *
	 * @return the password
	 */
	String getPassword();

	/**
	 * Returns the username used to authenticate the user. Cannot return <code>null</code>.
	 *
	 * @return the username (never <code>null</code>)
	 */
	String getUsername();

	/**
	 * Indicates whether the user's account has expired. An expired account cannot be
	 * authenticated.
	 *
	 * @return <code>true</code> if the user's account is valid (ie non-expired),
	 * <code>false</code> if no longer valid (ie expired)
	 */
	boolean isAccountNonExpired();

	/**
	 * Indicates whether the user is locked or unlocked. A locked user cannot be
	 * authenticated.
	 *
	 * @return <code>true</code> if the user is not locked, <code>false</code> otherwise
	 */
	boolean isAccountNonLocked();

	/**
	 * Indicates whether the user's credentials (password) has expired. Expired
	 * credentials prevent authentication.
	 *
	 * @return <code>true</code> if the user's credentials are valid (ie non-expired),
	 * <code>false</code> if no longer valid (ie expired)
	 */
	boolean isCredentialsNonExpired();

	/**
	 * Indicates whether the user is enabled or disabled. A disabled user cannot be
	 * authenticated.
	 *
	 * @return <code>true</code> if the user is enabled, <code>false</code> otherwise
	 */
	boolean isEnabled();
}
```

```PasswordAuthUser.java```
```java
@ToString
@AllArgsConstructor
@NoArgsConstructor
public class PasswordAuthUser implements UserDetails {
    private String username;
    private String password;

    @Getter
    @Setter
    private Boolean enabled;

    @Getter
    @Setter
    private List<String> roles;

    public PasswordAuthUser(String username) {
        this.username = username;
    }

    @Override
    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    @Override
    public boolean isAccountNonExpired() {
        return false;
    }

    @Override
    public boolean isAccountNonLocked() {
        return false;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return false;
    }

    @Override
    public boolean isEnabled() {
        return this.enabled;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return this.roles.stream().map(authority -> new SimpleGrantedAuthority(authority))
                .collect(Collectors.toList());
    }

    @JsonIgnore
    @Override
    public String getPassword() {
        return password;
    }

    @JsonProperty
    public void setPassword(String password) {
        this.password = password;
    }

}
```


