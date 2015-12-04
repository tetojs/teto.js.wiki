**用于存放路由配置信息**

[routes/index.js](/tetojs/teto.js/blob/master/src/routes/index.js)

```js
import user from './user'
import weibo from './weibo'
import about from './about'

export default {
  ...user,
  '/': {
    title: '首页',
    icon: 'home',
    component: 'home/components/index',
    indexroute: 'home/components/_indexroute/index',
    childroutes: {
      ...weibo,
      ...about,
      '*': {
        component: 'error/components/index'
      }
    }
  }
}
```

***

**简要说明**

1. 直接采用 `path` 作为键名，子路由的 `path` 不要包含父，参见 [react-router](https://github.com/rackt/react-router/blob/master/docs/guides/basics/RouteConfiguration.md)
1. `component` 与 `indexroute` 指向 `app` 目录下以 `.async.js(x)` 结尾的文件
1. `title` 为链接文本，`icon` 为图标，后续可能会添加更多配置项，比如 classNames
1. 子路由配置采用 `...` 运算符合入到父级

***

**用于生成导航信息**

[utils/route.js](/tetojs/teto.js/blob/master/src/utils/route.js)

**用法**
```js
{ route.getLinks('/', true) }
{ route.getLinks('', false) }
{ route.getLinks(this.props.scope + '/', false) }
```