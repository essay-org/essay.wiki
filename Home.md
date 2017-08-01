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

### 获取已发布文章
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/posts?limit=%Limit&page=%Page`  |

参数说明
| Name | Description |
| ---- | ----- |
| Limit | 每页显示多少条信息 |
| Page | 显示第几页的数据 |

eg: https://vueblog.86886.wang/api/posts?limit=5&page=1

### 获取管理员信息
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/administrator` |

eg: https://vueblog.86886.wang/api/administrator

### 获取文章详情
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/article?id=%ID` |

#### 参数说明
| Name | Description |
| ---- | ----- |
| ID | 文章的发布日期 |

eg: https://vueblog.86886.wang/api/article?id=1498872859244

### 获取所有标签
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/tags` |

eg: https://vueblog.86886.wang/api/tags

### 获取某标签下的文章
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/tag?tag=%TagName&limit=%Limit&page=%Page` |

#### 参数说明
| Name | Description |
| ---- | ----- |
| TagName | 标签名字 |
| Limit | 每页显示多少条信息 |
| Page | 显示第几页的数据 |

eg: https://vueblog.86886.wang/api/tag?tag=javascript&limit=5&page=1

### 搜索
| Name | Value |
| ---- | ----- |
| Method | `GET` |
| URL | `/search?q=%Keyword&limit=%Limit&page=%Page` |

#### 参数说明
| Name | Description |
| ---- | ----- |
| Keyword | 关键字 |
| Limit | 每页显示多少条信息 |
| Page | 显示第几页的数据 |

eg: https://vueblog.86886.wang/api/search?q=文章&limit=5&page=1

