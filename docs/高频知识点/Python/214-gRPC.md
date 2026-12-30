## 214-gRPC

Django vs gRPC（极简版）是什么

* **Django**：Web 框架，走 HTTP，JSON。给浏览器、APP、前端用。自带 ORM、后台管理、权限。
* **gRPC**：RPC 通信框架，走 HTTP2，Protobuf 二进制。**只用于后端服务之间互相调用**，gRPC 不适合直接给浏览器访问。

核心区别

1. Django：对外，人 / 前端访问；gRPC：对内，服务调服务。
2. Django 用 JSON；gRPC 用二进制，更快、体积更小。
3. Django 功能齐全；gRPC 只管通信，数据库、业务逻辑要自己写。

项目搭配

1. 小项目：只用 Django，不用 gRPC。
2. 中大型：Django 对外接前端，Django 作为 gRPC 客户端，调用内部 gRPC 服务。
