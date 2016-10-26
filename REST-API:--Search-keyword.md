### 1. 关键字常规搜索
该Api支持使用关键字的简单搜索，可以通过一些特定的通配匹配符进行查询。

### 2. API格式定义
版本(version) : **v1**

模块名(模块编号) : **search(0010)**

API格式: 

 * 内部 API

  /[ctx]/[version]/keyword

  例子：http://localhost:8080/search/v1/keyword 或 http://localhost:8080/0010/v1/keyword

 * 外部API

 /[version]/[ctx]/keyword

 例子：http://api.r-model.org/v1/search/keyword 或 http://api.r-model.org/v1/0010/keyword


| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |