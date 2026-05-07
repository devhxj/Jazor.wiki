# Jazor Wiki

> 用 C# 写 JavaScript —— 一段 15 年 C# 旅程的注脚

## 写在前面

这个项目背后是一个写了 15 年 C# 的开发者。

从 .NET Framework 1.0 到如今的 .NET 10，从刚入行到为人父母，C# 陪我走过了整个职业生涯。它是我最熟悉的语言，也是我用起来最舒服的工具。

Jazor 是我对 C# 的一份寄托——你可以把它当作我的毕业作品。以后也许会因为生活的原因离开 C#，但在离开之前，我想留下一些东西，证明我曾经认真地思考过 C# 还能做什么。

这个 Wiki 记录的不仅仅是一个编译器的技术细节，也是这段旅程的故事。

## 阅读

| 章节 | 内容 |
|------|------|
| [[项目故事]] | 15 年 C# 旅程、Blazor 经历、为什么做 Jazor、AI 协作 |
| [[与同类项目对比]] | Jazor vs Blazor / WebSharper / Fable / Bridge.NET 等 |
| [[快速开始]] | 从安装到写出第一个模块 |
| [[架构概览]] | 编译管线全貌 |
| [[编译器]] | SemanticWalker、AstConverter 内部机制 |
| [[CLR 运行时]] | .NET BCL 类型如何映射到 JavaScript |
| [[Vue 3 集成]] | 为什么选择 h() 而不是模板 |
| [[Pinia 集成]] | Pinia Store 的类型化绑定 |
| [[MSBuild 参考]] | 配置属性参考 |
| [[演进路线]] | 从 2023 到今天的发展历程 |

## 一分钟了解

Jazor 做的事情很简单——你写 C#，它生成 JavaScript：

```csharp
[ECMAScriptModule("shared/greetings.mjs")]
public static class GreetingModule
{
    public static string Compose(string name) => $"Hello, {name}";
}
```

```javascript
export function compose(name) {
  return `Hello, ${name}`;
}
```

但"简单"的背后，是一个完整的语义编译管线——基于 Roslyn `IOperation` 的真正语义级 lowering，不是文本替换，不是语法翻译。

## 一些数字

```
C# 经验：  15 年（.NET Framework 1.0 → .NET 10）
提交数：   445
项目数：   29
代码量：   ~122K 生产 / ~164K 测试
测试数：   ~3,000
```
