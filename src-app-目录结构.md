```
app
├─index.jsx
├─about
│  ├─actions
│  ├─components
│  │  ├─address
│  │  ├─contact
│  │  └─_indexroute
│  ├─models
│  └─reducers
├─error
│  └─components
├─home
│  ├─components
│  │  └─_indexroute
│  └─themes
│      └─styles
├─user
│  ├─actions
│  ├─components
│  │  ├─login
│  │  ├─logout
│  │  └─_indexroute
│  ├─models
│  └─reducers
└─weibo
    ├─actions
    ├─components
    │  ├─add
    │  └─_indexroute
    ├─models
    └─reducers
```

* 一个目录是一个完整的模块
* 一个完整的模块可以包含 `models`、`actions`、`reducers`、`components` 以及 `themes`