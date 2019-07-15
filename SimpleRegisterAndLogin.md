## 简单注册和登录
本部分实现一个简单的增删改查功能，实现用户注册和登录。涉及到的内容有
- [vo/dto/do/po迷思](vo/dto/do/po迷思)
- [参数校验](#参数校验)
    - [添加参数校验规则](#添加参数校验规则)
    - [开启参数校验](#开启参数校验)
    - [统一处理参数校验错误](#统一处理参数校验错误)
- [Mono和Flux基本操作](#Mono和Flux基本操作)
## vo/dto/do/po迷思
老实说，我目前维护的几个项目vo/dto/do/po区分不明显，有2-3个项目，在我来接手之前，从数据库都视图，用的几乎都是Ibatis Genenator(对，还是用ibatis)生成的数据库表对象(大概是PO)。刚开始接手时，由于不熟悉项目，也是照前人的方式操作。但是这种方式操作起来很不方便，我有时会在PO写一些业务逻辑。那时候业务不稳定，时不时就要加个字段，用Ibatis Genenator重新生成代码后，在PO里写的业务就被覆盖了，要找下svn记录，恢复一下。这种操作不行。我想了下，可以另外再新建一个对象，业务逻辑写在这个对象里，视图用的数据也直接用这个对象，不需要用数据库对象。这样，改动了数据库字段，也不会影响已经写好的业务逻辑。但是视图直接用业务对象，返回json数据时，有些数据并不需要返回，采取的解决方案是json序列化时加上```igonre```注解，不序列化。

后来看了一些vo/dto/do/po的文章，才慢慢开始区分各种pojo。现在维护的项目主要有po、bo和vo。po是mybatis和ibatis(还有些项目没升级到mybatis ,在升级中)Genenator 生成的对象。bo对接po和vo,一部分业务逻辑写在bo里，而不是写在service方法里。简单查询的话，直接在service里将po转成vo。复杂一点的业务逻辑，po先转成vo ,处理完后，再转成vo返回给前端。

关于分层领域模型,阿里巴巴开发手册提供如下参考：
- DO（Data Object）：此对象与数据库表结构一一对应，通过 DAO 层向上传输数据源对象。
- DTO（Data Transfer Object）：数据传输对象，Service 或 Manager 向外传输的对象。
- BO（Business Object）：业务对象，由 Service 层输出的封装业务逻辑的对象。
- AO（Application Object）：应用对象，在 Web 层与 Service 层之间抽象的复用对象模型，极为贴近展示层，复用度不高。
- VO（View Object）：显示层对象，通常是 Web 向模板渲染引擎层传输的对象。
- Query：数据查询对象，各层接收上层的查询请求。注意超过 2 个参数的查询封装，禁止使用 Map 类来传
 
本项目觉得将非DO对象统一放 ```com.erzhiqianyi.blog.model```包下，DO对象放 ```com.erzhiqianyi.blog.dao.entity```包下。
参考[知乎这个回答-PO BO VO DTO POJO DAO DO这些Java中的概念分别指一些什么](https://www.zhihu.com/question/39651928/answer/499717621)

![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/vo_dto_bo_do_po.jpg?raw=true)
## 参数校验

### 添加参数校验规则
### 开启参数校验
### 统一处理参数校验错误
## Mono和Flux基本操作