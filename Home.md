Welcome to the noradle-http wiki!

功能作用
----------
* 将 http request header 转成 oracle 容易读取的格式
* 将 http 请求信息(来自request line,header, body如 json) 中的信息分解解析成 name-value
* 配置 noradle pl/sql 执行环境信息，特别是确定执行哪个存储过程

也可以考虑通过其他 http2application 协议来服务
--------------------------------------------

* SCGI
  - refer node.js SCGI server implementation, https://github.com/orlandov/node-scgi
* FCGI
  - FCGI give the oppotunity that nginx make connection to bind to oracle server process fixedly，dispatch performance is higher