# MSBuild 参考

Jazor 通过 MSBuild 属性和目标集成到 .NET 构建系统。

## 属性

| 属性 | 默认值 | 说明 |
|------|--------|------|
| `JazorCompile` | `true` | 启用 `[ECMAScriptModule]` 类型的编译。 |
| `JazorEmit` | `Exe` 为 `true`，`Library` 为 `false` | 构建后发射 `.mjs` 文件。 |
| `JazorOutDir` | `$(IntermediateOutputPath)jazor\$(TargetFramework)\modules\` | 发射的 `.mjs` 文件输出目录。 |
| `JazorBundle` | `false` | 将所有发射的模块打包为单个 JS 文件（使用内置 Deno 运行时）。 |
| `JazorBundleOut` | `$(OutDir)jazor\app.js` | 打包后的 JS 文件输出路径。 |
| `JazorCleanEmit` | `true` | 从输出目录中移除过期的 `.mjs` 文件。 |
| `JazorFailOnPathConflict` | `true` | 如果两个模块声明了相同的输出路径，则构建失败。 |

## 典型配置

### 库项目（仅声明模块）

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <JazorEmit>false</JazorEmit>
</PropertyGroup>
```

### 宿主项目（发射 .mjs 文件）

```xml
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <TargetFramework>net10.0</TargetFramework>
  <JazorEmit>true</JazorEmit>
  <JazorOutDir>$(MSBuildProjectDirectory)\wwwroot\jazor\</JazorOutDir>
</PropertyGroup>
```

### 打包模式

```xml
<PropertyGroup>
  <JazorBundle>true</JazorBundle>
  <JazorBundleOut>$(OutDir)jazor\app.js</JazorBundleOut>
</PropertyGroup>
```

## 构建流程

1. **还原** — `dotnet restore` 解析包含 Jazor 在内的 NuGet 包
2. **编译** — C# 编译产生包含 `[ECMAScriptModule]` 类型的程序集
3. **分析** — `Jazor.Analyzer` 验证白名单边界
4. **发射** — `Jazor.Emit` 扫描程序集，编译模块，写入 `.mjs` 文件
5. **打包**（可选）— 基于 Deno 的打包器生成单个 JS 文件

## 输出结构

```
wwwroot/jazor/
├── jazor-manifest.json          # 模块注册表
├── shared/
│   ├── greetings.mjs            # 编译后的模块
│   └── greetings.mjs.map        # Source Map
├── stores/
│   ├── counter-store.mjs
│   └── counter-store.mjs.map
└── app/
    ├── root.mjs
    └── root.mjs.map
```
