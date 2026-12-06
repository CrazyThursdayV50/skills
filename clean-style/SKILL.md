---
name: clean-style
description: >
  按六边形架构写后端代码，也就是简洁架构里的端口与适配器。目录是 domain、application、infrastructure。入站是 HTTP、RPC、消息消费和定时任务，出站是数据库、消息发布和外部系统。源码依赖只指向内层。端口定义在 application，适配器实现在 infrastructure。跨边界只传简单数据，不把实体或数据库行传过边界。
  在代码风格是六边形、简洁架构、整洁架构或端口与适配器，要定后端项目目录或代码架构，要划定用例、实体、入站适配器、出站适配器或依赖方向，或者用户运行 /clean-style 时使用。
  Use when the code style is hexagonal, clean architecture, or ports and adapters, when laying out a backend's directories, when placing use cases, entities, inbound or outbound adapters, or dependency direction, or when the user runs /clean-style.
---

# 按六边形架构写代码

写代码或改代码、并且代码风格是六边形（端口与适配器、简洁架构）时，按下面的层次和依赖写。

项目里已经有这些目录时，沿用项目的名字，把同一类代码放进对应的那一级。没有时按这里建。

## 目录

这是后端服务的目录，不放页面、展示器和视图模型。从外到内是基础设施、用例、领域。多出来的层仍然只依赖更靠内的层。

```
domain/
  model/                         实体、值对象。可以是带方法的对象，也可以是一组数据结构和函数
  event/                         领域事件
application/
  port/
    inbound/                     入站端口。一个用例一个接口，以及这个用例的入参和出参
    outbound/                    出站端口。仓储、外部系统、消息发送。名字用领域要的能力，不用数据库或供应商的名字
  service/                       用例实现。实现入站端口，调用领域对象和出站端口
infrastructure/
  adapter/
    inbound/                     入站适配器：HTTP、RPC、消息消费、定时任务。只做协议转换和委派
    outbound/                    出站适配器：仓储实现、外部系统客户端、消息发布。SQL 写在仓储实现里
  persistence/                   持久化模型。和领域对象分开
  config/                        依赖组装和框架配置。只有这里同时知道各层的具体类型
```

越往内，策略越高、越抽象。越往外，细节越具体。`application/service` 放这个用例的规则，并调用 `domain/model` 上的关键业务规则。用例的细节变了，改 `application`。协议、数据库或外部系统变了，只改 `infrastructure`。

## 依赖

源码依赖只指向更靠内的一层。内层代码不提及外层声明的任何名字，包括函数、类、变量，以及其他有名字的东西。

内层不使用外层的数据格式。框架生成的类型留在外层。外层的变更不导致内层改代码。

控制流从入站适配器进用例，用例再调用出站端口。源码依赖仍然向内。用例要访问数据库、消息或外部系统时，调用 `application/port/outbound` 里的接口，由 `infrastructure/adapter/outbound` 实现。每个边界都这样跨。

## 跨边界的数据

跨过边界时只传简单数据：结构体、简单传输对象、函数参数、哈希表，或一个没有外层依赖的对象。形状以内层用着顺手为准。

不把业务实体传出它的边界。不把数据库的行或记录对象传进内层。这些跨边界的数据结构自己也不依赖外层。

## 一个请求怎么走

入站适配器把协议里的输入装成用例的入参，调用入站端口。

用例实现解析这份入参，经出站端口取出领域对象，调用领域对象上的规则，再经出站端口保存。持久化模型和领域对象的转换发生在出站适配器。

用例返回出参。入站适配器把出参写成协议的响应。协议要求的字段格式在入站适配器里做。
