**RESTful**

[source](/tetojs/teto.js/blob/master/src/utils/rest.js)

***

**用法示例**

[models/tokens.js](/tetojs/teto.js/blob/master/src/app/user/models/tokens.js)

```js
import ENV from 'utils/env'
import REST from 'utils/rest'

export default class extends REST {

  __resource = {
    api: '/tokens',
    idVar: 'access_token',
    ...ENV.UC_RES
  }

}
```

[actions/tokens.js](/tetojs/teto.js/blob/master/src/app/user/actions/tokens.js)

```js
import Tokens from '../models/tokens'

export function postToken (payload) {
  return {
    type: 'POST_TOKEN',
    payload: new Tokens().POST(payload)
  }
}

export function deleteToken (payload) {
  return {
    type: 'DELETE_TOKEN',
    payload: new Tokens().DELETE(payload)
  }
}
```

***

**已实现**

1. 自动添加头信息 `Authorization`

**待实现**

1. 自动添加头信息 `Dispatcher`（开发中，用于通过本地服务端代理访问跨域目标接口，主要用于 IE 8/9）