欢迎来到vueblog Wiki!

### 文档更新  
| 版本 | 日期 | 作者 | 说明 |
| ------- | ---- | ------ | --------------- |
| v1.0.0  | 2017-08-01 | wmui | 添加Wiki说明 |

### 接口说明  
- 地址：`http://domain.com/api`
- 例如：`https://vueblog.86886.wang/api`
- 数据：后端统一返回json格式数据
- 接口设计：遵循RESTful标准

### 参数说明
| Name | Description |
| ---- | ----- |
| Limit | 每页显示多少条信息 |
| Page | 显示第几页的数据 |
| ID | 文章的发布日期 |
| TagName | 标签名字 |
| Keyword | 要搜索的关键字 |
| Date | 归档日期 |

### 获取已发布文章
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/posts?limit=%Limit&page=%Page`  |

eg: https://vueblog.86886.wang/api/posts?limit=5&page=1

### 获取管理员信息
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/administrator` |

eg: https://vueblog.86886.wang/api/administrator

### 获取文章详情
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/article?id=%ID` |

eg: https://vueblog.86886.wang/api/article?id=1498872859244

### 获取所有标签
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/tags` |

eg: https://vueblog.86886.wang/api/tags

### 获取某标签下的文章
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/tag?tag=%TagName&limit=%Limit&page=%Page` |

eg: https://vueblog.86886.wang/api/tag?tag=javascript&limit=5&page=1

### 搜索
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/search?q=%Keyword&limit=%Limit&page=%Page` |

eg: https://vueblog.86886.wang/api/search?q=文章&limit=5&page=1

### 归档日期信息
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/archives` |

eg: https://vueblog.86886.wang/api/archives

### 获取某日期下的文章
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/archive?date=%Date&limit=%Limit&page=%Page` |

eg: https://vueblog.86886.wang/api/archive?date=201706&limit=5&page=1

### 获取所有文章(已发布和草稿)
| Name | Value |
| ---- | ----- |
| Method | `get` |
| URL | `/articles?limit=%Limit&page=%Page` |

eg: https://vueblog.86886.wang/api/articles?limit=5&page=1

### 发表文章和保存为草稿
| Name | Value |
| ---- | ----- |
| Method | `post` |
| URL | `/article` |

执行此请求需要传入以下格式数据：  
```json
{
    "title": "文章标题",
    "content": "文章内容",
    "tag": ["css3","css"],
    "state": "draft",
    "date": 1496841740682
}
```

`"state":"draft"`表示保存为草稿，`"state":"publish"`表示发布文章  
1496841740682表示当前的时间戳，如果你是修改已发布文章，这里是原发布时间戳  
执行此请求需要你已经登录，或者说有cookie存在且cookie在有效期    

### 登录
| Name | Value |
| ---- | ----- |
| Method | `post` |
| URL | `/login` |

执行此请求需要传入以下格式数据：
```json
{
    "user": "your username",
    "pass": "your password"
}
```
用户名和密码匹配成功后，后台会生成密钥并设置cookie，并把cookie数据渲染到context中，这样前端就可以通过cookie进行路由拦截了

### 退出登录
| Name | Value |
| ---- | ----- |
| Method | `post` |
| URL | `/logout` |

### 更新管理员信息
| Name | Value |
| ---- | ----- |
| Method | `put` |
| URL | `/administrator` |

执行此请求需要传入以下格式数据： 
```json
{
  "old": {
    "user": "old user name"
  },
  "new": {
    "intro": "new intro",
    "nickname": "new nickname"
  }

}
```

之所以要传入旧用户名，当初设计数据库的时候考虑到多用户注册功能，现在发现完全没这个必要，所以下次更新会简化操作  

### 更新管理员头像
头像的更新用的传统的表单提交，本来是要用ajax上传头像的，但是没有成功，我会在找找方法，如果你有合适的方法，欢迎PR  

### 修改密码
| Name | Value |
| ---- | ----- |
| Method | `put` |
| URL | `/password` |

执行此请求需要传入以下格式数据： 
```json
{
    "oldPass": "old password",
    "pass": "new password"
}

```

### 删除文章
| Name | Value |
| ---- | ----- |
| Method | `delete` |
| URL | `/article?id=%ID` |

### 感谢
感谢所有star,fork,watch,issue,pull request的朋友，是你们给了我持续更新的动力!