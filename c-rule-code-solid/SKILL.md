---
name: c-rule-code-solid
description: >
  用 SOLID 原则写代码，也用它做 code review。五条是单一职责、开闭、里氏替换、接口隔离、依赖倒置。
  在写代码要按 SOLID、做 code review 要查 SOLID、或者用户运行 /c-rule-code-solid 时使用。
  Use when writing code by the SOLID principles, when reviewing code against SOLID, or when the user runs /c-rule-code-solid.
---

# 按 SOLID 写代码、做 Code Review

写代码和做 code review 都按下面五条。做 code review 时，流程用负责 code review 的 skill，SOLID 只查这里。没做到，按建议修改。

## 五条

1. 单一职责：一个类只有一个职责，也只有一个改变的理由。写的时候，出现第二个改变的理由就拆出去。review 时，一个类有两个改变的理由，就提出来。
2. 开闭：类、模块、函数对扩展开放，对修改关闭。新的行为通过扩展加上。已经在工作的代码，不为了加行为去改它。修已有的 bug 时可以改。review 时，为了加行为去改已经在工作的代码，就提出来。修 bug 的修改不算。
3. 里氏替换：子类型要能替换父类型，程序行为仍然正确。用父类型的地方换成子类型，调用方不用知道换过。写的时候就按这个来实现子类型。review 时，换上子类型后调用方要改，或者行为变了，就提出来。
4. 接口隔离：调用方只依赖自己用到的方法。接口按调用方拆开，不要堆成一个大接口。review 时，调用方被迫依赖用不到的方法，就提出来。
5. 依赖倒置：高层模块和低层模块都依赖抽象。抽象不依赖具体实现，具体实现依赖抽象。写的时候依赖指到抽象。review 时，高层直接依赖具体实现，就提出来。
