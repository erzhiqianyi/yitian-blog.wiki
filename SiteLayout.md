# 网站布局
网站布局采用顶部导航，一级导航高度 64px，二级导航 48px。效果类似下图,顶部导航栏可以添加下拉菜单。
效果如下
![](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/new_layout.PNG?raw=true)

用到的组件有
- [layout 布局](https://vue.ant.design/components/layout-cn/) 
  协助进行页面级整体布局
- [menu 导航菜单](https://vue.ant.design/components/menu-cn/)
  为页面和功能提供导航的菜单列表。
- [Breadcrumb 面包屑](https://vue.ant.design/components/breadcrumb-cn/)
  显示当前页面在系统层级结构中的位置，并能向上返回。
- [Card 卡片](https://vue.ant.design/components/card-cn/)
  通用卡片容器
- [Form 表单](https://vue.ant.design/components/form-cn/)
  具有数据收集、校验和提交功能的表单，包含复选框、单选框、输入框、下拉选择框等元素。
- [Grid 栅格](https://vue.ant.design/components/grid-cn/)
  24 栅格系统。
- [Button 按钮](https://vue.ant.design/components/button-cn/)
  按钮用于开始一个即时操作。
- [Table 表格](https://vue.ant.design/components/table-cn/)
  展示行列数据。

在```src```新建 ```layout```目录,用来存放布局文件,新建 ```views```目录,存放view组件。

项目目录结构
```
blog-vue
├─ node_modules 安装的依赖包
├─ public 存放静态资源，该目录下的静态资源会被复制到输出目录中（默认输出目录为dist）,不经过 webpack。需要通过绝对路径来引用它们。
│  ├─ favicon.ico 浏览器首段图标 
│  └─ index.html index 文件
├─ src 代码
│  ├─ assets 静态资源，如图片、图标、字体等
│       └─ logo.png
│  ├─ components  公共组件
│       └─ HelloWorld.vue
│  ├─ layout  布局组件
│       └─ BasicLayout.vue 基本布局
│  ├─ views  view组件
│       ├─ article  文章
│             └─ ArticleList.vue 文章列表组件
│  ├─ App.vue 路由组件的顶层路由
│  ├─ main.js vue入口文件
├─ babel.config.js  babel配置
├─ package-lock.json 锁定安装时的包的版本号,保证依赖一致
├─ package.json 定义项目所需要的各种模块，以及项目的配置信息，npm install下载所需的模块
```

BasicLayout.vue 代码如下
```js
<template>
       <a-layout id="components-layout-demo-top" class="layout">
        <a-layout-header>
            <a-menu theme="dark" mode="horizontal" :defaultSelectedKeys="['article']" :style="{ lineHeight: '64px' }">
                <a-sub-menu key="center">
                    <span slot="title"><a-icon type="user"/><span>个人中心</span></span>
                    <a-menu-item key="setting">个人资料</a-menu-item>
                    <a-menu-item key="logout">退出</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="dashboard">
                    <a-icon type="dashboard"/>
                    首页
                </a-menu-item>

                <a-sub-menu key="article">
                    <span slot="title"><a-icon type="edit"/><span>文章</span></span>
                    <a-menu-item key="article">所有文章</a-menu-item>
                    <a-menu-item key="article/post">写文章</a-menu-item>
                    <a-menu-item key="category">分类</a-menu-item>
                    <a-menu-item key="tag">标签</a-menu-item>
                </a-sub-menu>

                <a-menu-item key="comment">
                    <a-icon type="appstore"/>
                    评论
                </a-menu-item>

                <a-menu-item key="notification">
                    <a-icon type="notification"/>
                    通知
                </a-menu-item>

                <a-menu-item key="user">
                    <a-icon type="team"/>
                    用户
                </a-menu-item>


                <a-sub-menu key="system">
                    <span slot="title"><a-icon type="setting"/><span>系统</span></span>
                    <a-menu-item key="setting">博客设置</a-menu-item>
                    <a-menu-item key="tools">小工具</a-menu-item>
                    <a-menu-item key="about">关于</a-menu-item>
                </a-sub-menu>


            </a-menu>
        </a-layout-header>
        <a-layout-content style="padding: 0 50px">
            <a-breadcrumb style="margin: 16px 0">
                <a-breadcrumb-item>首页</a-breadcrumb-item>
                <a-breadcrumb-item>文章</a-breadcrumb-item>
                <a-breadcrumb-item>写文章</a-breadcrumb-item>
            </a-breadcrumb>
            <div :style="{ background: '#fff', padding: '24px', minHeight: '1000px' }">
                <ArticleList/>
            </div>
        </a-layout-content>
        <a-layout-footer style="text-align: center ">
            一天 ©2019 Created by 一天
        </a-layout-footer>
    </a-layout>
</template>
<script>
    import ArticleList from '@/views/article/ArticleList'
    export default {
        name: "BasicLayout",
        components: {ArticleList},
        data() {
            return {
                current: ['dashboard'],
            };
        },
    };
</script>

<style>

    #app .ant-layout-header {
    }

    #app .ant-menu {
        height: 100%;
    }

    #app .ant-menu-submenu {
        height: 100%;
        padding: 15px
    }

    #app .ant-menu-item {
        height: 100%;
        padding: 15px
    }


    #app .ant-layout-footer {
        color: #fff;
    }

    #app .ant-layout-footer {
        line-height: 1.5;
    }

</style>
```

ArticleList.vue 代码如下
```js
<template>
    <div>
        <a-card :bordered="false" :bodyStyle="{ padding: '16px' }">
            <div>
                <a-form layout="inline">
                    <a-row :gutter="48">
                        <a-col :md="6" :sm="24">
                            <a-form-item label="关键词">
                                <a-input v-model="queryParam.keyword"/>
                            </a-form-item>
                        </a-col>
                        <a-col :md="6" :sm="24">
                            <a-form-item label="文章状态">
                                <a-select v-model="queryParam.status" placeholder="请选择文章状态">
                                    <a-select-option value="draft">草稿</a-select-option>
                                    <a-select-option value="publish">已发布</a-select-option>
                                    <a-select-option value="private">私密</a-select-option>
                                    <a-select-option value="trash">回收站</a-select-option>
                                </a-select>
                            </a-form-item>
                        </a-col>
                        <a-col :md="6" :sm="24">
                            <a-form-item label="分类目录">
                                <a-select v-model="queryParam.categoryId" placeholder="请选择分类">
                                    <a-select-option value="Test">测试</a-select-option>
                                    <a-select-option value="Code">编程</a-select-option>
                                </a-select>
                            </a-form-item>
                        </a-col>

                        <a-col :md="6" :sm="24"><span class="table-page-search-submitButtons">
                            <a-button type="primary">查询</a-button>
                            <a-button style="margin-left: 8px;">重置</a-button>
                        </span>
                        </a-col>
                    </a-row>
                </a-form>
            </div>

            <div style="margin-top: 20px">
                <a-button type="primary" icon="plus">写文章
                </a-button>
            </div>

            <div style="margin: 30px ;text-align: center">
                <a-table :columns="columns" :dataSource="data" :bordered="true" :pagination="{pageSize: 10}">
                    <span slot="tags" slot-scope="tags">
                        <a-tag v-for="tag in tags"
                               :color="tag==='loser' ? 'volcano' : (tag.length > 5 ? 'geekblue' : 'green')" :key="tag">
                            {{tag.toUpperCase()}}
                        </a-tag>
                    </span>
                    <span slot="action">
                        <a href="javascript:;">编辑</a>
                        <a-divider type="vertical"/>
                        <a href="javascript:;">删除</a>
                    </span>
                </a-table>
            </div>
        </a-card>

    </div>

</template>

<script>
    const columns = [
        {
            title: '标题',
            dataIndex: 'title',
            key: 'title',
        },
        {
            title: '状态',
            dataIndex: 'status',
            key: 'status',
        },
        {
            title: '分类',
            dataIndex: 'category',
            key: 'category',
        },

        {
            title: '标签',
            key: 'tags',
            dataIndex: 'tags',
            scopedSlots: {customRender: 'tags'},
        },
        {
            title: '访问',
            dataIndex: 'hit',
            key: 'hit',
        },
        {
            title: '评论',
            dataIndex: 'comment',
            key: 'comment',
        },

        {
            title: '操作',
            key: 'action',
            scopedSlots: {customRender: 'action'},
        },
    ];

    const data = [
        {
            key: '1',
            title: 'Hello 一天',
            status: '草稿',
            category: '编程',
            hit: 1,
            comment: 1,
            tags: ['博客', '测试'],
        }
       
    ];
    export default {
        name: "ArticleList",
        data() {
            return {
                queryParam: {
                    page: 0,
                    size: 10,
                    sort: null,
                    keyword: null,
                    categoryId: null,
                    status: null
                },
                data,
                columns,
            }
        }
    }
</script>

<style scoped>

</style>
```

App.vue 代码
```js
<template>
    <BasicLayout/>
</template>
<style>

</style>

<script>
    import zh_CN from 'ant-design-vue/lib/locale-provider/zh_CN'
    import BasicLayout from '@/layout/BasicLayout'
    export default {
        name: 'app',
        components: {BasicLayout},
        data() {
            return {
                zh_CN,
            }
        },

    }
</script>

<style>
    #app {
        font-family: 'Avenir', Helvetica, Arial, sans-serif;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
        color: #2c3e50;
    }


</style>
```

暂时只实现基础布局, 后续再改进。


