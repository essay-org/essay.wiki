欢迎来到vueblog Wiki!

### 文档更新  
| 版本 | 日期 | 作者 | 备注 |
| ------- | ---- | ------ | --------------- |
| v0.1.0  | 2017-11-28 | wmui | 添加文档说明 |

### 接口说明  
- 地址：`http://domain.com/v1`
- 例如：`http://localhost:8080/v1`
- 数据：后端统一返回json格式数据
- 接口设计：遵循RESTful标准

### 参数说明
| 参数名 | 说明|
| ---- | ----- |
| Limit | 每页显示多少条信息 |
| Page | 显示第几页的数据 |
| ID | 文章的发布日期 |
| TagName | 标签名字 |
| Keyword | 要搜索的关键字 |
| Date | 归档日期 |
### 管理员登录

| Name | Value |
| ---- | ----- |
| Method | `POST` |
| URL | `/login` |

执行此请求需要传入以下格式数据：
```js
{
    username: "your username",
    password: "your password"
}
```
登录成功后后台会返回token，token中包含了用户名和用户唯一ID   

### 获取已发布文章
| Name | Value |
| ---- | ----- |
| Methods  | `GET` |
| URL | `/posts?limit=%Limit&page=%Page`  |

示例： http://localhost:8080/v1/posts?limit=5&page=1

### 获取管理员信息
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/administrator` |

示例： http://localhost:8080/v1/administrator

### 获取文章详情
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/article?id=%ID` |

示例： http://localhost:8080/v1/article?id=1498872859244

### 获取所有标签
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/tags` |

示例： http://localhost:8080/v1/tags

### 获取某标签下的文章
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/tag?tag=%TagName&limit=%Limit&page=%Page` |

示例： http://localhost:8080/v1/tag?tag=javascript&limit=5&page=1

### 搜索
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/search?q=%Keyword&limit=%Limit&page=%Page` |

示例： http://localhost:8080/v1/search?q=文章&limit=5&page=1

### 归档日期信息
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/archives` |

示例： http://localhost:8080/v1/archives

### 获取归档下的文章
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/archive?date=%Date&limit=%Limit&page=%Page` |

示例： http://localhost:8080/v1/archive?date=201706&limit=5&page=1  

### 获取所有文章(已发布和草稿)
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/articles?limit=%Limit&page=%Page` |

执行此请求需要在请求头部添加token  
示例： http://localhost:8080/v1/articles?limit=5&page=1  

### 发表文章和保存为草稿
| Name | Value |
| ---- | ----- |
| Method | `POST` |
| URL | `/article` |

执行此请求需要传入以下格式数据：  
```js
{
    title: "文章标题",
    content: "文章内容",
    tag: "css,css3",
    state: "draft",
    date: 1496841740682
}
```

`state:"draft"`表示保存为草稿，`state:"publish"`表示发布文章  
1496841740682表示当前的时间戳，如果你是修改已发布文章，这里是原文章发布日期    
执行此请求需要在请求头部添加token   

### 更新管理员信息
| Name | Value |
| ---- | ----- |
| Method | `PUT` |
| URL | `/administrator` |

执行此请求需要传入以下格式数据： 
```js
{
  intro: "简介",
  nickname: "昵称"
}
```
执行此请求需要在请求头部添加token  

### 更新管理员头像
| Name | Value |
| ---- | ----- |
| Method | `POST` |
| URL | `/avatar` |

执行此请求需要传入一个FormData对象，属性名为avatar  
```
let image = new FormData()
image.append('avatar', this.$refs.avatarInput.files[0])
```
执行此请求需要在请求头部添加token  

### 修改密码
| Name | Value |
| ---- | ----- |
| Method | `put` |
| URL | `/password` |

执行此请求需要传入以下格式数据： 
```js
{
  oldPass: "old password",
  newPass: "new password"
}
```
执行此请求需要在请求头部添加token  

### 删除文章
| Name | Value |
| ---- | ----- |
| Method | `DELETE` |
| URL | `/article?id=%ID` |

执行此请求需要在请求头部添加token  
