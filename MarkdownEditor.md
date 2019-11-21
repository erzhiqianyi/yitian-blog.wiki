# markdown编辑器
集成 ```markdown``` 编辑器并封装成组件, 编辑器采用 [tui.editor](https://github.com/nhn/tui.editor)

- [集成tui.editor](#集成tui.editor)
    - [安装编辑器](#安装编辑器)
    - [创建编辑器](#创建编辑器)
- [封装组件](#封装组件)
    - [设置编辑器属性](#设置编辑器属性)
    
## 集成tui.editor
### 安装编辑器 
使用 ```npm``` 安装。 
```js
npm install --save tui-editor 
```
### 创建编辑器
创建 ```tui.editor``` 编辑器，需要一个标签来渲染编辑器，使用 ```div``` 标签，并通过 ```id``` 查找到标签。
代码如下 , 具体配置参考 [官方文档](https://nhn.github.io/tui.editor/latest/),可以修改配置看效果。
```js
<template>
    <div>
        <!-- 渲染编辑器 -->
        <div id="editor"></div>
    </div>
</template>

<script>

    //引入编辑器
    import 'codemirror/lib/codemirror.css' // codemirror
    import 'tui-editor/dist/tui-editor.css' // editor ui
    import 'tui-editor/dist/tui-editor-contents.css' // editor content
    import Editor from 'tui-editor'

    export default {
        name: "ArticleEditor",
        data() {
            return {
                //编辑器
                editor: null
            }
        },
        mounted() {
            创建 Editor
            this.editor = new Editor({
                //el 根节点
                el: document.getElementById("editor"),
                previewStyle: 'vertical',
                useCommandShortcut: true,
                useDefaultHTMLSanitizer: true,
                usageStatistics: false,
                hideModeSwitch: true
            })
        },

    }
</script>

<style scoped>

</style>
```

## 封装组件
[组件](https://cn.vuejs.org/v2/guide/components.html) 组件是可复用的 Vue 实例，且带有一个名字。
将 ```tui.editor``` 再封装一次，方便直接使用。
#### 设置编辑器属性
> Prop 是你可以在组件上注册的一些自定义特性。当一个值传递给一个 prop 特性的时候，它就变成了那个组件实例的一个属性。

编辑器需要设置的属性有 ```编辑器配置(options)``` ， ```内容(value)```,```id```,```模式(mode)```,```高度(height)```,```语言(language)```。
