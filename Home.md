随着业务需求增加，众多企业面临代码耦合严重、效率低下的问题。在Netflix开源了一套自己的微服务架构后，Spring随即也基于此推出SpringCloud。
目前来说，SpringCloud的门槛相对较低，在了解大致SpringCloud后即可上手，更多的是配置，或者是套路上的东西。当然我这么说只是对于希望快速
上手的同学而言，源码博大精深，有兴趣可以多多研究。自己做微服务的也做了半年了，现在写一个demo，总结一下springcloud的基本用法，让我们的
微服务的小车先开起来。

## 项目构成
项目采用module的形式，一个项目下分多个module，导入项目比较方便。
- Eureka注册中心
- Config配置中心
- Oauth2认证中心
- Zuul网关
- api-admin服务