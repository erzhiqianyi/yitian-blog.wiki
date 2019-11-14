# 前端路由拦截
前端要判断用户是否登录，是否有权限查看。使用全局钩子，实现路由拦截登录。

- [全局钩子](#全局钩子)

## 全局钩子
[全局钩子](https://router.vuejs.org/guide/advanced/navigation-guards.html) 有 
- beforeEach(to,from ,next)
    路由前进行操作
- afterEach(to,form)
    路由后进行操作