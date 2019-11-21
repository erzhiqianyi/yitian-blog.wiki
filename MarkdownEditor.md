# markdown编辑器
集成 ```markdown``` 编辑器并封装成组件, 编辑器采用 [tui.editor](https://github.com/nhn/tui.editor)

- [集成tui.editor](#集成tui.editor)
    - [安装编辑器](#安装编辑器)
    - [创建编辑器](#创建编辑器)
- [封装组件](#封装组件)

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
                //el 跟节点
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


