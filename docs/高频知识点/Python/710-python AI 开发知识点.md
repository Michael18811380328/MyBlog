## 710-python AI 开发知识点

1. **Python 基础（Django 开发高频）​**
   * 可变 / 不可变对象（list、dict 默认传引用，AI 经常踩坑）
   * 函数参数：默认参数陷阱（默认参数用可变对象）、`*args/**kwargs`
   * 迭代器 /yield 生成器：处理大量数据库数据，避免一次性加载全部数据导致内存爆掉
   * 异常处理：`try/except`，禁止裸`except`；区分业务异常和系统异常
   * 模块导入、包管理，虚拟环境，依赖版本冲突识别
2. **Django 核心**
   * ORM（最重要）

     * QuerySet 惰性查询原理；什么时候会触发数据库执行
     * 常见坑：N+1 查询问题，`select_related` / `prefetch_related`使用场景
     * filter、exclude、annotate、aggregate，理解作用，细节参数不用背
     * 迁移 migrate 原理，迁移文件风险
   * 请求生命周期：HttpRequest、HttpResponse，request 对象常用属性
   * 视图：FBV/CBV 适用场景；CBV 的基础执行逻辑
   * 路由系统：url 路由匹配，name 反向解析 reverse
   * 模板：模板变量渲染、模板继承；XSS 自动转义机制
   * 表单 Form/ModelForm：数据校验，clean 方法，接收前端数据校验
   * 中间件：执行顺序，适合做哪些拦截逻辑（登录校验、请求处理）
   * 权限、用户认证基础；session/cookie 基础概念
3. 工程相关

   * Django 项目配置拆分、环境区分（开发 / 生产）
   * 数据库事务 `transaction.atomic` 适用场景、回滚机制
