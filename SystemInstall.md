# 系统初始化
- [检查是否初始化](#检查是否初始化)
- [上一步一步处理](#上一步一步处理)
- [完成初始化](#完成初始化)

提供一个安装向导，第一次启动项目时，进行项目初始化配置。比如配置管理员账号，博客基本信息等。
使用 [Steps](https://www.antdv.com/components/steps-cn/)  实现安装向导。
[系统初始化代码](https://github.com/erzhiqianyi/yitian-blog/blob/master/yitian-admin/src/views/system/Installation.vue)
## 检查是否初始化
页面创建后，要先检查系统是否已经初始化，如果已经初始化，则直接跳到登录界面。

在 ```createed``` 中添加检查初始化逻辑。
```js
<script>
    import { installed} from '@/api/system'

    export default {
        name: "Installation",
        data() {
            return {

            };
        },
        created() {
            this.verifyInstall()
        },
        methods: {
            verifyInstall() {
                installed().then(data => {
                    if (data.name){
                        this.$router.push({ name: 'Login' })
                    }
                }).catch(error => {
                    this.$router.push({ name: 'Login' })
                });
            }
        },
    }
</script>

```

## 上一步一步处理
点击下一步前，要先判断数据是否有误，没问题后才能继续下一步。
```js
        methods: {
            next() {
                if (this.current == 0) {
                    //验证表单数据
                    this.form.validateFields((err) => {
                        if (err && (err.email || err.nickname || err.password)) {
                            return;
                        }
                        this.current++;
                    });
                } else if (this.current == 1) {
                    this.form.validateFields((err) => {
                        if (err && (err.domain || err.systemName)) {
                            return;
                        }
                        this.current++;
                    });
                }
            },
            prev() {
                this.current--;
           },
 
        }k
```

## 完成初始化
初始化逻辑主要在后台完成，前端调用接口，初始化成功后，返回系统名字，弹出初始化成功提示，并跳转到登录页面。
