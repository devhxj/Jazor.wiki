# Vue 3 集成

## 为什么选择 h() 而不是模板

Jazor 的 Vue 3 集成选择了 `h()` 渲染函数而非模板。这不是随意的——有几个原因：

1. **h() 是编译目标**：Vue 的 SFC 模板最终也会编译成 `h()` 调用。Jazor 直接瞄准了这个编译目标。
2. **C# 可以完全表达**：`h()` 的所有参数——标签、属性、子节点——都可以用 C# 的类型系统精确表达。模板语法则需要额外的解析层。
3. **未来扩展性**：`h()` 不绑定任何特定的模板语法。未来可以支持 Razor 模板（RazorVue 方向），也可以支持 JSX 风格。

## 设计理念

来自 Issue #1 中的设计理念：

> 除了命名风格，你可以像写 JavaScript 一样去写代码。`Ref(0)` 对应 `ref(0)`，`H("div", ...)` 对应 `h("div", ...)`。C# 开发者的学习曲线为零。

## 组件定义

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
                    }, "Increment")
                ]);
            }
        });
}
```

对比等价的 Vue 3 JavaScript：

```javascript
import { ref, h, defineComponent } from "npm:vue@3";

export const counter = defineComponent({
  setup() {
    const count = ref(0);
    return () => h("div", { class: "counter" }, [
      h("p", `Count: ${count.value}`),
      h("button", { onClick: () => count.value++ }, "Increment")
    ]);
  }
});
```

API 命名尽量与 Vue 官方标识符对齐——这是 2026 年 5 月的一次重构中确定的策略。

## 响应式 API

| C# | Vue 3 | 说明 |
|----|-------|------|
| `Ref(0)` | `ref(0)` | 响应式引用 |
| `Reactive(obj)` | `reactive(obj)` | 响应式对象 |
| `Computed(() => ...)` | `computed(() => ...)` | 计算属性 |
| `Watch(source, cb)` | `watch(source, cb)` | 侦听器 |

## 生命周期钩子

| C# | Vue 3 |
|----|-------|
| `OnMounted(() => ...)` | `onMounted(() => ...)` |
| `OnUnmounted(() => ...)` | `onUnmounted(() => ...)` |
| `OnUpdated(() => ...)` | `onUpdated(() => ...)` |

## h() 渲染函数

`H(tag, props, children)` 直接映射到 `h()`。支持：

- HTML 标签：`H("div", ...)`
- 组件：`H(ChildComponent)`
- 属性对象：`new VueObject { Class = "container", Id = "app" }`
- 事件：`new VueDictionary { ["click"] = handler }`
- 子节点列表：`[ H("h1", "标题"), H("p", text) ]`

## 运行时导入

`ECMAScript.Vue3` 类型使用 `[ECMAScript("npm:vue@3")]` 标注。编译器自动生成：

```javascript
import { ref, computed, watch, onMounted, h, createApp, defineComponent } from "npm:vue@3";
```

你不需要手写任何 import——编译器会根据你实际使用的 API 自动收集和生成。

## 演进历史

Vue 3 集成经历了几个关键阶段：

1. **最初**：Vue 绑定是内部类型，和编译器混在一起
2. **2026.04.29**：提取为独立的 `ECMAScript.Vue3` 项目
3. **2026.05.05**：API 命名规范化，与 Vue 官方标识符对齐
4. **2026.05.05**：引入 `[ECMAScriptUnion]` 命名联合类型，替代 `Either<...>`

## 状态

Vue 3 集成处于**可用（Working）** 级别——稳定可用。

---

下一步：[[Pinia 集成]] — Pinia Store 的类型化绑定。
