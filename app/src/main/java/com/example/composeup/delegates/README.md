# Kotlin 委托机制 · 属性委托类型、适用场景与选型

本目录用纯 Kotlin 示例（无 UI、无第三方依赖）把 `by` 的三种用法讲清楚：

- **标准库内置属性委托**：`lazy` / `observable` / `vetoable` / `notNull` / `by map` / `by mutableMap`
- **自定义属性委托**：`ReadWriteProperty` / `ReadOnlyProperty` / `provideDelegate`
- **类委托**（`class Foo(impl) : Interface by impl`）：最容易被和属性委托混在一起，单独列出

运行方式：直接点 `DelegatesDemo.kt` 里 `main()` 左侧的运行按钮，控制台会按编号依次打印每种委托的触发过程。

> 这个模块刻意不做成 Compose 页面：属性委托的差异体现在「**getter/setter 的执行时机**」上，
> 控制台日志比界面更能看清 `lazy` 何时初始化、`vetoable` 何时否决、`provideDelegate` 何时绑定。
> 与 Compose 的结合点放在最后一节「Compose 里的 by」单独说明。

---

## 一、一句话心智模型

```
val/var 属性 by 委托对象
```

`by` 把「读这个属性」和「写这个属性」这两件事，**外包**给 `委托对象` 的两个方法：

| 属性 | 需要委托对象提供 | 编译器翻译成 |
| --- | --- | --- |
| `val x by d` | `getValue` | `x` 的读取 → `d.getValue(thisRef, ::x)` |
| `var x by d` | `getValue` + `setValue` | 读取 → `d.getValue(...)`；赋值 → `d.setValue(..., 新值)` |

所以「属性委托有哪些类型」这个问题，本质是在问：
**这段读写逻辑由谁提供？** —— 标准库提供、你提供、还是把整个接口交给别人提供（类委托）。

---

## 二、类型全景表

| # | 类型 | 语法 | 触发/生效时机 | 适用场景 | 不适用场景 | 示例类 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `lazy` | `val x by lazy { ... }` | 首次读取时计算一次，之后复用缓存 | 昂贵初始化、单例、只读配置、`companion object` 单例 | 需要重置/刷新、初始化依赖运行期参数 | `AppConfig` / `LazyModes` |
| 2 | `observable` | `var x by Delegates.observable(init) { p, old, new -> }` | **赋值完成后**回调，可拿到旧值 | 打日志、埋点、属性变化后通知刷新 | 想阻止非法值（改不掉） | `UserProfile` |
| 3 | `vetoable` | `var x by Delegates.vetoable(init) { p, old, new -> Boolean }` | **赋值前**回调，返回 `false` 即否决 | 数据校验、边界保护、状态机守卫 | 想「自动修正」而非「拒绝」 | `BankAccount` / `Thermostat` |
| 4 | `notNull` | `var x: T by Delegates.notNull()` | 读取前必须已赋值，否则抛异常 | 两阶段初始化、反序列化、框架稍后注入 | 可以接受默认值、可空类型 | `OrderProcessor` |
| 5 | `by map` | `val x by map` | 每次读取都查 `map[属性名]` | JSON / 键值对 → 强类型对象、动态数据 | key 可能缺失且不可控（会抛异常） | `Person` |
| 6 | `by mutableMap` | `var x by mutableMap` | 读查 Map，写回 Map | 动态表单、配置草稿、属性只是 Map 的视图 | 需要校验、需要类型安全存储 | `DraftForm` |
| 7 | 自定义 `ReadWriteProperty` | `var x by PrefInt(store, 14)` | 每次读写都走你实现的 `getValue/setValue` | 持久化（SharedPreferences/DataStore）、统一校验、单位换算 | 一次性逻辑（不如直接写 getter） | `PrefInt` / `ClampedInt` |
| 8 | 自定义 `ReadOnlyProperty` | `val x by LoggingLazy { ... }` | 首次读取计算，之后走你的缓存 | 带日志/统计的懒加载、只读派生值 | 需要 setter | `LoggingLazy` |
| 9 | `provideDelegate` | `var x by ConfigField(registry, "light")` | **属性绑定到委托的那一刻**（对象构造时）触发一次 | 绑定即校验、绑定即注册、按属性元信息生成委托 | 每次读写都需要介入（那是 `getValue` 的活） | `ConfigField` |
| 10 | 类委托 | `class Foo(impl) : Api by impl` | 未重写的方法自动转发给 `impl` | 装饰器模式：加日志/缓存/限流 | 需要改变接口语义、需要多继承 | `LoggingUserRepository` |

记忆口诀：

> **lazy 拖、observable 通知、vetoable 把关、notNull 补非空、Map 做视图、
> 自定义委托管复用、provideDelegate 管绑定期、类委托管装饰器。**

---

## 三、逐个类型：场景与关键点

### 1. `lazy` —— 延迟初始化

```kotlin
class AppConfig private constructor() {
    val settings: Map<String, String> by lazy {
        println("[lazy] 首次访问，正在从磁盘加载配置...")
        loadFromDisk()
    }
}
```

- **场景**：读磁盘/解析文件、创建开销大的对象、`companion object` 单例。
- **关键点**：初始化只执行一次；`val` 专用；初始化 lambda 里不要抛异常又依赖重试（失败会缓存异常状态？—— 实际上失败后下次读取会重新尝试，但 `SYNCHRONIZED` 模式会再次加锁执行）。
- **线程安全模式**：
  - `SYNCHRONIZED`（默认）：只初始化一次，多线程安全；
  - `PUBLICATION`：并发初始化，但最终只保留最先发布的值（可重复计算）；
  - `NONE`：不加锁，只在确定单线程访问（如主线程 UI 缓存）时使用。

### 2. `observable` —— 赋值之后的通知

```kotlin
var nickname: String by Delegates.observable("游客") { prop, old, new ->
    println("${prop.name}: \"$old\" -> \"$new\"")
}
```

- **场景**：属性变化后同步日志、埋点、刷新其它模块、维护派生状态。
- **关键点**：回调发生在**新值已写入之后**，你无法拒绝这次修改；回调里再次给同一属性赋值要小心递归。

### 3. `vetoable` —— 赋值之前的守门员

```kotlin
var balance: Int by Delegates.vetoable(0) { _, _, newValue -> newValue >= 0 }
```

- **场景**：余额不允许透支、温度限制在 16..30、状态机不允许回退。
- **关键点**：与 `observable` 的差别只有一条 —— **在赋值前触发，返回 `false` 就不赋值**；
  否决是「静默丢弃」，调用方不会收到异常，需要提示时应自己打日志/回调。
- 若想让非法值「收敛到边界」而不是「拒绝」，用自定义委托（见 `ClampedInt`）更合适。

### 4. `notNull` —— 非空的两阶段初始化

```kotlin
var retryTimes: Int by Delegates.notNull()
```

- **场景**：对象构造时拿不到值，稍后由 `onCreate`、依赖注入、反序列化补齐。
- **与 `lateinit` 的区别**：
  - `lateinit` 只支持非空引用类型，**不支持** `Int` / `Long` / `Boolean` 等基本类型；
  - `Delegates.notNull()` 支持基本类型，正好补上这个缺口；
  - 两者读取未初始化值都会抛异常（`UninitializedPropertyAccessException` / `IllegalStateException`）。
- 能用默认值或可空类型时，优先用它们，别滥用「延迟赋值」。

### 5/6. `by map` 与 `by mutableMap` —— 把 Map 当属性存储

```kotlin
class Person(map: Map<String, Any?>) {
    val name: String by map
}

class DraftForm(data: MutableMap<String, Any?>) {
    var title: String by data
}
```

- **场景**：JSON、动态配置、表单草稿 —— 「结构在运行时才确定，但又想用强类型字段访问」。
- **关键点**：
  - key 就是**属性名**；`val` 用 `Map`，`var` 用 `MutableMap`；
  - 读不存在的 key 会抛 `NoSuchElementException`，构造时要保证 Map 内有初值；
  - 委托属性**没有 backing field**，反射拿不到这个字段，序列化框架可能识别不到，需额外处理；
  - 类型不匹配会在读取时 `ClassCastException`，适合「数据可信、结构简单」的场合，复杂模型建议直接用序列化库。

### 7/8. 自定义 `ReadWriteProperty` / `ReadOnlyProperty`

```kotlin
class PrefInt(private val store: PrefStore, private val default: Int) :
    ReadWriteProperty<Any?, Int> {
    override fun getValue(thisRef: Any?, property: KProperty<*>) = store.getInt(property.name, default)
    override fun setValue(thisRef: Any?, property: KProperty<*>, value: Int) = store.putInt(property.name, value)
}
```

- **场景**：同一段读写逻辑要在多个属性间复用 —— 持久化、范围约束、单位换算、加密字段、统计读写次数。
- **关键点**：
  - `thisRef` 是「谁 by 了它」，泛型第一个参数可以收窄成具体宿主类型（如 `ReadWriteProperty<ViewModel, Int>`）；
  - `property.name` 是属性名，也是天然的存储 key；
  - **不要**在委托构造时把属性名缓存成字段再复用同一个委托实例 —— 属性名是在 `getValue/setValue` 的 `property` 参数里才拿到的，缓存会串 key；
  - 委托属性不能再写自定义 getter/setter，也不能加 `lateinit`。

**`provideDelegate` 是第三种自定义入口**：

```kotlin
class ConfigField(private val registry: ConfigRegistry, private val default: String) {
    operator fun provideDelegate(thisRef: Any?, prop: KProperty<*>): ReadWriteProperty<Any?, String> {
        require(prop.name.first().isLowerCase()) { "字段名必须小写开头" } // 绑定即校验
        registry.register(prop.name, default)                             // 绑定即注册
        return InMemoryString(default)                                    // 真正负责读写
    }
}
```

- 求值顺序：先 `provideDelegate(...)` 返回真正的委托对象，之后每次读写才走该对象的 `getValue/setValue`；
- 它只在**绑定那一刻执行一次**，所以适合做「构造期校验 / 注册表 / 按注解生成委托」，不适合做每次读写的逻辑；
- 必须是 `operator fun`，返回值类型就是最终委托类型。

### 9. 类委托 —— 装饰器，不是属性委托

```kotlin
class CachingUserRepository(private val impl: UserRepository) : UserRepository by impl {
    override fun getUser(id: Int): String = cache.getOrPut(id) { impl.getUser(id) }
}
```

- **场景**：在不写一堆转发方法的前提下给接口加日志、缓存、重试、限流；
  装饰器可以像套娃一样叠加：`Logging(Caching(Remote))`。
- **与属性委托的区别**：

| | 属性委托 | 类委托 |
| --- | --- | --- |
| 委托对象 | 一个属性的 getter/setter | 一个接口的全部方法实现 |
| 语法 | `val/var x by d` | `class Foo(impl) : Api by impl` |
| 解决的问题 | 复用「读写逻辑」 | 复用「接口转发」，实现装饰器 |
| 能否重写 | 不能（一个属性只有一套读写） | 能，重写你想增强的方法即可 |

---

## 四、选型决策

```
读写逻辑是标准的「懒加载 / 监听 / 校验 / 延迟非空 / Map 视图」吗？
├─ 是 → 直接用标准库委托（lazy / observable / vetoable / notNull / map）
│        ├─ 要「阻止非法值」→ vetoable
│        └─ 要「自动修正值」→ 自定义委托（ClampedInt）
└─ 否 → 这段逻辑会在多个属性间复用吗？
         ├─ 是 → 自定义 ReadWriteProperty / ReadOnlyProperty
         └─ 否 → 直接写 getter/setter 更简单，别为委托而委托

需要在「属性绑定委托」时做校验或注册吗？
└─ 是 → 用 provideDelegate（构造期失败，比读写期失败更早暴露问题）

要给整个接口加横切行为吗？
└─ 是 → 类委托（装饰器），不是属性委托
```

---

## 五、常见坑

1. **`observable` 改不掉值**：它在赋值后触发，只能旁观；要拦截用 `vetoable`。
2. **`vetoable` 的否决是静默的**：返回 `false` 后属性保持原值，调用方不会收到异常，需要提示时自己处理。
3. **`notNull` 读前未赋值会崩**：异常发生在读取时而不是构造时，务必保证初始化路径唯一。
4. **`by map` 缺 key 会抛异常**：`Map` 委托读缺失 key 直接 `NoSuchElementException`，与 `map["k"]` 返回 `null` 的行为不同。
5. **委托属性没有 backing field**：反射、序列化、`copy()` 等依赖字段的机制可能不认；`by map` 尤其明显。
6. **`lazy` 默认加锁**：高频读取且确定单线程时可用 `LazyThreadSafetyMode.NONE`，但一旦跨线程就是数据竞争。
7. **`provideDelegate` 只执行一次**：把「每次赋值都要做」的逻辑写进去不会生效，那是 `setValue` 的职责。
8. **不要缓存 `property.name` 到共享委托实例**：多个属性共用同一个委托对象时，构造期缓存的属性名会串。
9. **委托与 `lateinit` / 自定义 getter 互斥**：一个属性不能既 `by` 又写 getter/setter，也不能 `lateinit by`（`lateinit` 本身就是另一套机制）。

---

## 六、Compose 里的 `by` 也是属性委托

项目里随处可见的写法：

```kotlin
var text by remember { mutableStateOf("") }
```

它用的正是**属性委托协议**，只是 `getValue/setValue` 由 Compose Runtime 以**扩展函数**形式提供：

```kotlin
// androidx.compose.runtime
inline operator fun <T> State<T>.getValue(thisObj: Any?, property: KProperty<*>): T = value
inline operator fun <T> MutableState<T>.setValue(thisObj: Any?, property: KProperty<*>, value: T) { this.value = value }
```

也就是说：委托对象是 `MutableState`，`remember { }` 只负责让它在重组间存活；
`by` 让每次赋值都走 `MutableState.value`，从而触发 Snapshot 变更与重组。

由此可得两条实践结论：

- **Compose 里优先用内置的 `by`**，不要自己包一层委托去读写 `MutableState`，否则容易绕过快照系统导致「值变了但 UI 不刷新」；
- **`remember` 不是委托**（它是 `@Composable` 函数），`by remember { mutableStateOf() }` 里真正被 `by` 的是 `MutableState`。

`by lazy` 在 Compose 中同样常用：ViewModel 里的单例仓库、`viewModels()` / `activityViewModels()` 的 KTX 扩展
（`val vm: XxxViewModel by viewModels()`）本质上都是属性委托。

---

## 七、文件结构与职责

```
delegates/
├── StandardPropertyDelegates.kt   标准库内置委托：lazy / observable / vetoable / notNull / by map / by mutableMap
├── CustomPropertyDelegate.kt      自定义委托：PrefInt（持久化）/ ClampedInt（范围）/ LoggingLazy（只读）/ provideDelegate（绑定即校验注册）
├── ClassDelegation.kt             类委托：UserRepository 装饰器链（日志 + 缓存）
├── DelegatesDemo.kt               唯一入口 main()：按 8 个编号依次串联全部场景并打印日志
└── README.md                      本文件：类型矩阵、适用场景、选型与坑
```

依赖方向单向：`DelegatesDemo` → 三个示例文件，示例文件之间互不引用，可单独 `main()` 拆开运行。

---

## 八、速查卡

| 我想要…… | 用…… |
| --- | --- |
| 用到时才初始化、只算一次 | `by lazy { }` |
| 赋值后打日志 / 埋点 | `Delegates.observable` |
| 非法赋值直接拒绝 | `Delegates.vetoable` |
| 基本类型的延迟非空初始化 | `Delegates.notNull()` |
| JSON / Map → 强类型只读字段 | `val x by map` |
| 属性与 MutableMap 双向同步 | `var x by mutableMap` |
| 属性自动持久化到 SharedPreferences/DataStore | 自定义 `ReadWriteProperty` |
| 属性自动限制在区间内 | 自定义 `ReadWriteProperty`（`ClampedInt`） |
| 构造对象时就校验字段名 / 注册字段 | `provideDelegate` |
| 给接口统一加日志 / 缓存 | 类委托 `: Api by impl` |
| 每次读写都要执行的可复用逻辑 | 自定义 `ReadWriteProperty` |
