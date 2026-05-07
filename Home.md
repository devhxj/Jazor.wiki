# Jazor Wiki

> 用 C# 写 JavaScript —— 一个编译器作者的探索之旅

## 关于这个 Wiki

这不是一份干巴巴的技术文档。这里记录了一个想法如何从零开始，经过 440 次提交、跨越近两年时间，变成一个拥有 29 个项目、12 万行生产代码、3000 个测试的编译器。

这个 Wiki 既是技术参考，也是项目的故事。

## 开始阅读

| 章节 | 内容 |
|------|------|
| [[项目故事]] | Jazor 的起源、为什么做、怎么做的、经历了哪些关键转折 |
| [[与同类项目对比]] | Jazor vs WootzJs / h5 / SharpKit / Bridge.NET / Blazor 的技术选择对比 |
| [[快速开始]] | 从安装到写出第一个模块的完整指南 |
| [[架构概览]] | 编译管线的全貌：从 C# 源码到 `.mjs` 文件 |
| [[编译器]] | SemanticWalker、AstConverter、宿主语义映射的内部机制 |
| [[CLR 运行时]] | .NET BCL 类型如何映射到 JavaScript |
| [[Vue 3 集成]] | 用 C# 编写 Vue 3 组件 — 为什么选择 `h()` 而不是模板 |
| [[Pinia 集成]] | Pinia Store 的类型化 C# 绑定 |
| [[MSBuild 参考]] | 所有 MSBuild 配置属性 |
| [[演进路线]] | 项目的发展历程和未来方向 |

## 一分钟了解 Jazor

Jazor 是一个基于 Roslyn 的 C# 到 JavaScript 编译器。它的核心理念很简单：

```csharp
// 你写 C#
[ECMAScriptModule("shared/greetings.mjs")]
public static class GreetingModule
{
    public static string Compose(string name) => $"Hello, {name}";
}
```

```javascript
// 编译器生成 JavaScript
export function compose(name) {
  return `Hello, ${name}`;
}
```

但"简单"的背后，是一个完整的语义编译管线——不是文本替换，不是语法糖翻译，而是基于 Roslyn `IOperation` 的真正语义级 lowering。

## 项目规模

- 29 个项目
- ~122K 生产代码行 / ~164K 测试代码行
- ~3,000 总测试数
- 445 次提交（2024.12 - 2026.05）
- 几乎完全由一个人开发
