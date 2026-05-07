# Vue 3 集成

`ECMAScript.Vue3` 为 Vue 3 的 Composition API 和 `h()` 渲染函数提供了类型化的 C# 绑定，支持在纯 C# 中编写 Vue 组件。

## 核心 API

### 组件定义

```csharp
using ECMAScript;
using static ECMAScript.Vue3;

[ECMAScriptModule("app/counter.mjs")]
public static class CounterModule
{
    public static IVueComponent Counter
        => DefineComponent(new VueComponentOptions
        {
            Setup = () =>
            {
                var count = Ref(0);
                return () => H("div", new VueObject { Class = "counter" },
                [
                    H("p", $"Count: {count.Value}"),
                    H("button", new VueObject
                    {
                        Events = new VueDictionary
                        {
                            ["click"] = (Action)(() => count.Value++)
                        }
                    }, "点击增加")
                ]);
            }
        });
}
```

### 响应式 API

| C# API | Vue 3 等价 |
|--------|-----------|
| `Ref(0)` | `ref(0)` |
| `Reactive(obj)` | `reactive(obj)` |
| `Computed(() => ...)` | `computed(() => ...)` |
| `Watch(source, callback)` | `watch(source, callback)` |

### 生命周期钩子

| C# API | Vue 3 等价 |
|--------|-----------|
| `OnMounted(() => ...)` | `onMounted(() => ...)` |
| `OnUnmounted(() => ...)` | `onUnmounted(() => ...)` |
| `OnUpdated(() => ...)` | `onUpdated(() => ...)` |

### h() 渲染函数

`H(tag, props, children)` 直接映射到 Vue 3 的 `h()`：

```csharp
H("div",
  new VueObject { Class = "container", Id = "app" },
  [
    H("h1", "标题"),
    H("p", $"计数: {count.Value}"),
    H(ChildComponent)
  ])
```

### 应用创建

```csharp
var app = CreateApp(RootComponent);
app.Mount("#app");
```

## 运行时导入

`ECMAScript.Vue3` 类型使用 `[ECMAScript("npm:vue@3")]` 标注，编译器会生成：

```javascript
import { ref, computed, watch, onMounted, h, createApp, defineComponent } from "npm:vue@3";
```

## 状态

Vue 3 集成处于**可用（Working）** 级别 — 稳定可用，支持组件编写。

## 测试

Vue 3 绑定测试是编译器测试套件的一部分，验证 C# 绑定能够编译为正确的 JavaScript 输出。
