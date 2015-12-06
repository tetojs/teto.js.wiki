**必须通过 `store` 提供的 `appendReducer` 与 `modifyReducer`**

* `appendReducer` 实现动态 `combineReducers`
* `modifyReducer` 实现 `meta` 处理（目前仅提供错误信息处理） 

```js
import { appendReducer, modifyReducer } from 'store'

const tokens = modifyReducer((state = {
  meta: {
    state: '',
    message: ''
  },
  token: null
}, action) => {
  switch (action.type) {
    case 'POST_TOKEN':
      return {
        meta: action.meta,
        token: action.payload
      }
    case 'DELETE_TOKEN':
      return {
        meta: action.meta,
        token: null
      }
    default:
      return state
  }
})

export default appendReducer({ tokens })
```