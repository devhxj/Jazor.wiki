# CLR 运行时

CLR 运行时模块系统（`Jazor.CLR`）将常用 .NET BCL 类型映射到 JavaScript 运行时实现，使使用标准库类型的 C# 代码能够编译为可运行的 JavaScript。

## 工作原理

CLR 类型通过模块源文件中的 `[WhiteList]` 声明进行映射。每个模块声明支持哪些类型和成员，以及它们如何转换为 JavaScript。

```
C# 代码（使用 BCL 类型）
    │
    ▼
SemanticWalker（查找 WhiteList 映射）
    │
    ▼
宿主语义映射（Alias / Inline / Import / Compile）
    │
    ▼
JavaScript 输出
```

## 支持的类型

### 基元类型

| C# 类型 | JS 映射 |
|---------|---------|
| `string` | JavaScript `string` |
| `int`、`long`、`short`、`byte` | JavaScript `number` |
| `double`、`float`、`decimal` | JavaScript `number` |
| `bool` | JavaScript `boolean` |
| `char` | JavaScript `string`（单字符） |

### 常用 BCL 类型

- `List<T>` — 映射到 JavaScript `Array` 方法
- `Dictionary<TKey, TValue>` — 映射到 `Map` 或对象模式
- `Task<T>` — 映射到 `Promise`
- `IEnumerable<T>` — 迭代支持
- `HashSet<T>` — 映射到 `Set`
- `StringBuilder` — 字符串拼接辅助

### 字符串成员

常用 `string` 成员通过内联或导入辅助函数映射：
- `string.IsNullOrEmpty()` / `string.IsNullOrWhiteSpace()`
- `string.Format()` → 模板字面量
- `string.Split()`、`string.Join()`
- `string.Substring()`、`string.Replace()`
- `string.Trim()`、`string.ToLower()`、`string.ToUpper()`
- 实例成员：`.Length`、索引器、`.Contains()`、`.StartsWith()`

## 模块组织

CLR 模块按命名空间组织在 `src/Jazor.CLR/module/` 中：

```
Jazor.CLR/
├── module/
│   ├── StringModule.cs      # System.String 映射
│   ├── MathModule.cs        # System.Math 映射
│   ├── ListModule.cs        # System.Collections.Generic.List<T>
│   ├── DictModule.cs        # Dictionary<TKey, TValue>
│   ├── TaskModule.cs        # System.Threading.Tasks.Task<T>
│   └── ...
└── doc/                     # 模块文档（与源码同目录维护）
```

## 白名单生成

- `src/Jazor.Compiler.Generator/` 扫描 `[WhiteList]` 特性
- `src/Jazor.CLR.Generator/` 生成类型映射和绑定代码
- `src/Jazor.Compiler/WhiteList.cs.Generate.cs` 是自动生成的 — **禁止手工编辑**
- 修改 CLR 模块源码后，需重新生成：
  ```
  dotnet run --project src/Jazor.Compiler.Generator/Jazor.Compiler.Generator.csproj
  ```

## Inline 与 Import 策略

- **`Inline`**：短小、可读的表达式模板。用于映射简单且局部的情况。
- **`Import`**：外部辅助函数。用于行为需要非平凡控制流、重复守卫或跨模块共享的情况。

同一 API 面保持策略一致（`Inline` 或 `Import`），避免具体类型路径与接口路径在行为或可读性上漂移。

## 测试

- CLR 测试约 70 个，位于 `src/Jazor.CLR.Test`
- 每次新增 CLR 映射必须补齐白名单元数据断言和编译发射断言
