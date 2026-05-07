# Pinia 集成

`ECMAScript.Pinia` 为 Pinia Store 编写提供了类型化的 C# 绑定，包括 `createPinia()`、`defineStore()`、`storeToRefs()` 以及常用的 Options API 辅助方法。

## 核心 API

### 创建 Pinia 实例

```csharp
using ECMAScript;
using static ECMAScript.Pinia;

[ECMAScriptModule("stores/index.mjs")]
public static class StoreSetup
{
    public static IPinia PiniaInstance => CreatePinia();
}
```

### 定义 Store

```csharp
[ECMAScriptModule("stores/counter.mjs")]
public static class CounterStore
{
    public static IStoreDefinition UseCounterStore
        => DefineStore("counter", new DefineStoreOptions
        {
            State = () => new VueObject
            {
                ["count"] = 0,
                ["name"] = "我的计数器"
            },
            Getters = new VueObject
            {
                ["doubleCount"] = (Func<IVueObject, int>)(state => state.Get<int>("count") * 2)
            },
            Actions = new VueObject
            {
                ["increment"] = (Action)(() => { /* ... */ })
            }
        });
}
```

### 使用 Store

```csharp
var store = UseCounterStore();
var count = store.State.Get<int>("count");
```

### storeToRefs

```csharp
var refs = StoreToRefs(store);
```

### Options API 辅助方法

| C# API | Pinia 等价 |
|--------|-----------|
| `MapState(storeName, keys)` | `mapState` |
| `MapActions(storeName, keys)` | `mapActions` |
| `MapWritableState(storeName, keys)` | `mapWritableState` |
| `MapStores(storeNames)` | `mapStores` |

## 运行时导入

`ECMAScript.Pinia` 类型使用相应的 Pinia 导入标注，生成：

```javascript
import { createPinia, defineStore, storeToRefs } from "pinia";
```

## 测试

- 绑定测试位于 `src/ECMAScript.Pinia.Test/`
- 测试辅助工具位于 `src/ECMAScript.Pinia.Testing/`

## 状态

Pinia 集成处于**开发中（In Progress）** — 已完成初始落地，正在扩展 API 覆盖范围。参见 [Counter 示例](https://github.com/devhxj/Jazor/tree/main/samples/ECMAScript.Pinia.Counter) 了解可运行的示例。
