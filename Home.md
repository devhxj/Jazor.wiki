欢迎使用 **Jazor** Wiki！Jazor 是一个基于 Roslyn 的 C# 到 JavaScript 编译器，通过 `IOperation` 到 ECMAScript AST 的 lowering，在构建时生成 `.mjs` 文件。

## Jazor 是什么？

Jazor 让你用 **C# 语法** 编写 JavaScript 模块，同时享有完整的类型安全。只需在 C# 类上标注 `[ECMAScriptModule]`，编译器就会在构建时生成标准的 ECMAScript 模块（`.mjs`）。

```csharp
using ECMAScript;

[ECMAScriptModule("shared/greetings.mjs")]
public static class GreetingModule
{
    public static string Prefix() => "Hello";
    public static string Compose(string name) => $"{Prefix()}, {name}";
}
```

生成的 JavaScript：

```javascript
export function prefix() {
  return "Hello";
}
export function compose(name) {
  return `${prefix()}, ${name}`;
}
```

## 核心特性

- **语义驱动编译** — 基于 Roslyn `IOperation` lowering 到 ECMAScript AST，而非语法级翻译
- **C# 14 语言覆盖** — 变量声明、模式匹配、async/await、字符串插值、元组、循环等
- **CLR 运行时模块** — 常用 BCL 类型（`string`、`List<T>`、`Dictionary<TKey, TValue>`、`Task<T>`）映射到 JS
- **静态分析安全** — `Jazor.Analyzer` 在编译时强制白名单边界
- **ECMAScript 模块发射** — `.mjs` 输出，自动解析跨模块导入，支持 Source Map
- **Vue 3 / Pinia / Vue Router 集成** — 前端框架 API 的类型化 C# 绑定
- **MSBuild 集成** — 通过标准 MSBuild 属性配置发射、打包和输出

## Wiki 页面导航

| 页面 | 说明 |
|------|------|
| [[快速开始]] | 安装、项目配置和第一个模块 |
| [[架构概览]] | 编译管线和项目结构 |
| [[编译器]] | 编译管线内部机制（`SemanticWalker`、`AstConverter`） |
| [[CLR 运行时]] | BCL 类型映射和运行时模块系统 |
| [[Vue 3 集成]] | Vue 3 Composition API 的类型化 C# 绑定 |
| [[Pinia 集成]] | Pinia 状态管理的 Store 绑定 |
| [[MSBuild 参考]] | MSBuild 属性和配置选项 |

## 项目状态

Jazor 目前处于**实验阶段**。编译器核心和 ECMAScript 模块发射是最稳定的部分。

- 29 个项目
- ~122K 生产代码行
- ~164K 测试代码行
- ~3,000 总测试数

## 资源

- **仓库**：[github.com/devhxj/Jazor](https://github.com/devhxj/Jazor)
- **NuGet**：[Jazor](https://www.nuget.org/packages/Jazor)
- **许可证**：MIT
