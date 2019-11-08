# 登录注册优化
   - [参数校验](参数校验)
   - [自定义校验规则](自定义校验规则)
   - [按钮状态处理](按钮状态处理)
   - [倒计时按钮](倒计时按钮)
   - [弹窗提示](弹窗提示)
   - [发起网络请求](发起网络请求)

## 参数校验
输入数据，前端需要校验长度，格式等。
在src目录下新建 ```utils```目录，新建 ```formRule.```，统一管理表单校验规则。
```js
//提示详细要国际化
import i18n from '@/locales' // internationalization
const emailPattern = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/
export var emailRule = [
    {required: true, message: i18n.t("rule.email_required")},
    {max: 50, message: i18n.t("rule.email_length")},
    {min: 3, message: i18n.t("rule.email_length")},
    {pattern: emailPattern,message: i18n.t("rule.email_format")}

];
export var passwordRule = [
    {required: true, message: i18n.t("rule.password_required")},
    {max: 30, message: i18n.t("rule.password_length")},
    {min: 8, message: i18n.t("rule.password_length")},
]

export function hasErrors(fieldsError) {
    return Object.keys(fieldsError).some(field => fieldsError[field]);
}
```
引入校验规则
```js
    import {emailRule, passwordRule, hasErrors} from '@/utils/formRule'
    export default {
        name: "Login",
        data() {
            return {
                hasErrors,
                emailRule,
                passwordRule,
                form: this.$form.createForm(this, {name: 'login'}),
            };
        },
    }
```
为表单元素添加校验规则
```js
<a-input :placeholder='$t("form.login.email")' v-decorator="['email',{ rules: emailRule}]">
```
## 自定义校验规则
确认密码要和密码一致，使用内置的校验规则无法校验这个条件，需要自定义校验规则，校验密码是否一致。使用 ```validator```添加自定义校验规则。
自定义校验规则需要获取当前表单数据，匹配确认密码和密码是否一致，在```data``` 添加校验密码是否一致规则，并就将规则添加到确认密码规则中。
```js
data() {
    let checkRePassword = (rule, value, callback) => {
         // Note: 必须总是返回一个 callback，否则 validateFieldsAndScroll 无法响应
        if (value != this.form.getFieldValue("password")) {
            callback(new Error(i18n.t("rule.confirm_password_wrong")))
        } else {
            callback()
        }
    }
    confirmPasswordRule.push(checkRePassword);
} 
```

## 按钮状态处理
表单数据校验成功之前，应该要禁用按钮，防止错误点击。可以使用```disabled``` 属性禁用按钮
```js
<a-button type="primary" html-type="submit" class="login-form-button" :disabled="hasErrors(form.getFieldsError())">{{$t('button.login.login')}}
</a-button> 
```
注册页面获取验证码按钮，需要填入正确邮箱才能获取验证码。
```js
<a-col :span="12">
    <a-button :disabled="fieldError(form,'email')">{{$t('button.register.get_captcha')}}</a-button>
</a-col>
```
```fieldError``` 方法
```js
export function fieldError(form,field) {
    return form.getFieldError(field)
}
```
#### 倒计时按钮
为了避免无限制获取验证码，需要限制获取点击按钮次数。获取成功后，需要隔60秒才能重新获取。实现一个倒计时按钮，提示剩余时间。

使用window.setInterval()实现倒计时。开启倒计时后，按钮禁止点击,倒计时结束，清除计时器，按钮恢复到可点击状态。 代码如下。
```js
 <a-form-item>
    <a-row :gutter="8">
        <a-col :span="12">
            <a-input :placeholder='$t("form.register.captcha")' v-decorator="['captcha',{ rules: registerCaptchaRule}]" />
        </a-col>
        <a-col :span="12">
            <a-button :disabled="fieldError(form,'email') || !countDown.canClick " @click="getCaptcha">
                {{countDown.get_captcha}}
            </a-button>
        </a-col>
    </a-row>
</a-form-item>

```
```js
    export default {
        name: "Register",
        data() {
           return {
                countDown: {
                    get_captcha:i18n.t("button.register.get_captcha"),
                    totalTime: 60,
                    //判断是否可以点击
                    canClick: true,
                },

            };
        },
       methods: {
           getCaptcha() {
                if (!this.countDown.canClick) {
                    return
                }
                this.countDown.canClick = false
                this.countDown.get_captcha = this.countDown.totalTime + i18n.t("button.register.get_captcha_waiting") ;
                let clock = window.setInterval(() => {
                    this.countDown.totalTime--
                    this.countDown.get_captcha = this.countDown.totalTime + i18n.t("button.register.get_captcha_waiting") ;
                    if (this.countDown.totalTime < 0) {
                        window.clearInterval(clock)
                        this.countDown.get_captcha = i18n.t("button.register.get_captcha");
                        this.countDown.totalTime = 60
                        this.countDown.canClick = true
                    }
                }, 1000);
            }
        }

    };
```

## 弹窗提示
部分重要信息需要弹出窗口，确认后才能继续操作。比如注册前需要提醒阅读用户协议。如果没有勾选，弹出窗口提示需要先统一才能继续操作。
使用[Modal 对话框](https://www.antdv.com/components/modal-cn/)实现弹窗提醒。
定义模态窗口
```js
<a-modal :title='$t("modal.alert")' v-model="visible" @ok="closeConfirmAgreement">
    <p>
       <span>{{$t('modal.agree')}}</span>
       <a href=""> {{$t('link.register.agreement')}}</a>
    </p>
</a-modal>
```
添加显示和关闭模态窗口方法
```js
    export default {
        name: "Register",
        data() {
           return {
               visible: false
            };
        },
       methods: {
            handleRegister(e) {
                e.preventDefault();
                this.form.validateFields((err, values) => {
                    if (!values.agree) {
                        this.showConfirmAgreement()
                        return
                    }
                    if (!err) {
                        console.log(values)
                    }
                });
            },
            showConfirmAgreement() {
                this.visible = true
            },
            closeConfirmAgreement() {
                this.visible = false
            }
            
        }

    };
```
## 发起网络请求
使用[axios](https://github.com/axios/axios/projects)发送http请求,在package.json中添加axios依赖。
安装axios
```
npm install --save axios
```
axios发送post请求
```js
    axios
        .post(api, param)
        .then(response => {
		console.log("success")
       	})
        .catch(error => {
          console.log("fail");
        });
```

模拟登录,发送前要先校验参数，参数没有错误才能发起http请求 。
```js
//submit 指定数据验证成功后回调事件
 <a-form id="login" :form="form" @submit="handleLogin">
 </a-form>
```
```js
    //引入axios
    import axios from 'axios'
    export default {
        name: "Login",
        data() {
            return {
                form: this.$form.createForm(this, {name: 'login'}),
            };
        },
        mounted() {
            this.$nextTick(() => {
                //加载页面禁用button
                this.form.validateFields();
            });
        },
        methods: {
            handleLogin(e) {
                e.preventDefault();
                this.form.validateFields((err, values) => {
                    if (!err) {
                        //没有错误，调用登录方法
                        this.login(values);
                    }
                });
            }
            ,
            login(values) {
                axios
                    .post('login', values)
                    .then(response => {
                        console.log("success")
                    })
                    .catch(error => {
                        console.log("fail");
                    });
            }
        }
    };
```


