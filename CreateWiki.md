## Why is github wiki 
我刚创建这个项目时，在README.md 中写文档。刚开始还好，文档比较少，还算清晰。写着写着，文档越来越长，定位一次都比较麻烦。然后是目录，GitHub默认不支持Markdown toc目录语法，可以用第三方工具实现目录，稍微有点麻烦。

本来我计划把README.md 拆分下，不同的内容放在不同的文件中。我忽然想到了GitHub的Wiki页面，看过别人的项目使用wiki ,效果还可以。所以决定用Wiki页面来管理项目信息，写项目文档。

## Enable Wiki
公开项目有Wiki,默认关闭,免费的私有仓库没有Wiki功能。在设置中开启Wikis,项目导航栏中会显示Wiki选项卡。
![Wiki Setting](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/wiki_setting.png?raw=true)

wiki功能可以关闭，已经写好的Wiki页面关闭会不会删除，可以随时打开。

## add Wiki Page 
Wiki 页面默认是空的，
![Wiki Setting](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/default_wiki_page.png?raw=true)

点击绿色按钮```create the first page```,跳转到添加wiki页面。

![create new Wiki Page](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/wiki_create_new.png?raw=true)

输入内容后，点击```Save Page```保存Wiki页面。

可以添加侧边栏和底部导航栏。

## add  side bar
侧边栏可以作为导航栏使用,使用markdown链接语法```[]()```实现跳转。

![side Page](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/add_side_page.png?raw=true)

## permission controller
Wiki默认只要项目所有者可以编辑，可以在设置中开放修改。

![permission controller](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/wiki_permission.png?raw=true)

## edit in local 
wiki仓库可以单独克隆编辑
```
git clone https://github.com/erzhiqianyi/yitian-blog.wiki.git
```

改完后push到项目即可查看效果。

## preview in local 
可以使用[gollum](https://github.com/gollum/gollum)在本地预览项目。

gollum基于ruby ,要先安装[ruby](https://www.ruby-lang.org/en/) 工具。然会安装gollum

```
sudo gem install gollum
```
如果缺少依赖包，可能会安装失败，可以看提示，安装缺少的包。
![install lib ](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/gollum_install_1.PNG?raw=true)

进入项目目录，执行
```
gollum
```
出现如下信息，说明运行成功。
![install lib ](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/run_gollum.png?raw=true)


在浏览器中打开地址，即可预览
![local priview ](https://github.com/erzhiqianyi/yitian-blog/blob/master/image/wiki_local_pre.png?raw=true)