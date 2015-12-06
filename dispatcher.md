**目的**

* 为了兼容 IE 8/9（它们不支持 CORS，所以需要本地服务器代理）
* 为了做需要 Bearer token 能做的事（有些接口出于安全考虑，不支持通过 Mac token 方式访问）

**开发调试**

* dev server 提供了 dispatcher 中间件
* 你只需要在根目录下创建一个文件 .shouldnotpublic
* **小心**！不要将密码暴露在不安全的环境中！
   
```js
export default {
  login_name: 'login name like abc@xyz',
  password: 'password encrypted with md5'
}
```