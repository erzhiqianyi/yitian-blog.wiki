## 数据库配置
本部分介绍数据库配置，使用mybatis,以及响应式编程下的jdbc配置。
- [数据库创建](#数据库创建)
    - [创建数据库](#创建数据库)
    - [添加表](#添加表)
- [使用mybatis](#使用mybatis)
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
```

```
- [使用mybatis](#使用mybatis)
- [reactive-jdbc](#reactive-jdbc)
