# 系统日志
添加日志功能，记录系统重要操作。
- [添加日志菜单和路由](#添加日志菜单和路由)
- [使用时间轴](#使用时间轴)
- [记录日志](#记录日志)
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

## 使用时间轴
使用 [时间轴](https://www.antdv.com/components/timeline-cn/) 和表格展示日志，可以切换展示形式。


## 记录日志
