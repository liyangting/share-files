### 1. vue2和vue3的区别
 - 响应式原理的不同
    - vue2: 使用的是object.defineProperty。无法检测对象属性的添加或删除；无法监控数组的下标变化。需要$set去手动更新
    - vue3: 使用的是ES6的proxy。可以直接监听对象和数组的变化，性能更好。支持动态的添加或删除属性
 - 组合式API和选项式API
    - vue2: 用的是选项式(optionsAPI)，代码按照data、computed、watch、methods的顺序写的，比较分散。逻辑比较复杂时，代码太碎片化了，不好复用。依赖this指向，this指向的是实例
    - vue3: 用的是组合式(compositionAPI),引入setUp语法糖。可以将同一功能的逻辑，一些状态和方法写在一起，便于复用。没有this,直接通过变量访问，更纯粹
- 生命周期：
    - vue2: 创建实例时，会执行created和mounted，在数据发生改变时，会执行updated和mounted。
    - vue3: 
        - 移除了beforecreate和created， 合并成setup函数.setup在组件实例初始化时就会执行，可以直接在这里进行数据初始化和接口请求
        - 挂载前后和更新前后，都加了on前缀
        - 销毁前后的两个钩子：beforeDestroy和destroyed 更改为onBeforeUnmount和onUnmounted，为了语义更准确，表示卸载，而不是销毁
        - 如果在vue3中同时使用了选项式和组合式，生命周期的执行顺序应该是什么样的？
            1、setup
            2、beforeCreate和created 
            3、onBeforeMount / beforeMount
            4、onMounted / mounted
            5、onBeforeUpdate / beforeUpdate
            6、onUpdated / updated
            7、onBeforeUnmount / beforeDestroy
            8、onUnmounted / destroyed
            原则：compositionAPI的同名钩子通常比opptionsAPI的钩子执行早，会先执行。除了setup,本身就是最早的

- 性能提升：
    - vue2: 由于使用的是object.defineProperty，性能比较低。在处理大量数据时，性能会受到影响。即使没有用到，所有的选项也会被打包进去，导致体积增加。
    - vue3: 使用的是ES6的proxy，性能更好。支持Tree Shaking(摇树优化)，未使用的模块不会被打包进去。
### 2. vue3的hooks模式
- 概念：自定义组合式函数。利用compositionAPI，将一些常用的功能封装成hooks函数，方便复用,以use开头
- hooks和minxs的区别：
    1. hooks是显式导入，变量来源清晰 --- minxs是隐式混入，变量来源不清晰
    2. hooks没有名称冲突，每个hooks返回独立的变量，互不干扰 --- 多个mixin有同名变量时会覆盖，不好排查
    3. hooks支持ts，可以自动推断返回值类型  --- minxs不支持ts
    4. hooks每次调用都是创建新的实例(闭包原理)，状态完全隔离 --- 容易共享状态，产生bug,排查困难
    5. 组件A和组件B调用同一个hooks时，都会创建一个新的执行上下文，其中ref也是新创建的，所以拿到的是两份不同的内存引用，互不干扰

### 3. vue3 中的 nextTick？
- 概念：nextTick是一个异步更新队列。
- 作用：vue的dom是异步更新的，修改数据后dom不会立刻变化，而是进入一个异步队列等待批量更新，在下次DOM更新完成之后，执行延迟回调。
- 使用场景：
    修改了数据，想立即获取更新后的dom元素。 因为dom更新是异步的，直接获取的话还是旧的dom元素。
    ```
    data.value = 'new value'; 
    nextTick(() => {
        console.log('dom更新完成');
    })
    ```
- 原理：基于es6的promise(微任务)实现，
- 快速记忆：数据变化 -> dom异步更新 -> 想获取新的dom元素 -> 调用nextTick    

### 4. compositionAPI 和 optionsAPI的区别？
- options api 太分散了，依赖this, mixin有命名冲突问题
- composition api更简单，没有this，hooks没有命名冲突问题,返回的都是独立的变量，互不干扰

### 5. vue3中的ref 和 reactive的区别？
- 接受的数据类型不同：
    - ref: 通吃。可以定义基本类型，也可以定义对象。
    - reactive: 只能定义对象或者数组。如果定义一个基本类型，它不会变成响应式的。
- 原理：
    - ref: 如果是基本数据类型，通过object.defineProperty的getter和setter进行劫持，如果是对象，它内部其实还是调用了reactive
    - reactive: 直接用的proxy代理，能监听动态的删减
- 使用场景：
    - ref: 在js代码中读写要加```.value```;但是html模板中vue会自动解包，不用加。
    - reactive: 无论是在js还是html中，都是当普通对象使用，不用加````.value```
```js
const state = reactive({
    count: 0
})
state = {count: 1} // ❌ 错误做法，直接替换了整个对象，变量指向变成了新的内存地址，vue监听不到这个变化，断开了proxy代理

state.count = 1 // ✅ 正确做法，修改属性值，会触发响应式更新
// 或者 使用Object.assign()
Object.assign(state, {count: 1}) 

```
### 6. vue3中的computed 和 watch的区别？
- computed: 计算属性，就是为了计算出一个新值。比如说根据两个字段的变化，计算出一个新的值，所以必须有返回值。如果依赖的数据发生变化，会重新计算，返回计算的新结果，否则直接返回旧值。内部只能是同步的，不能有异步操作，否则会导致死循环。
- watch: 监听属性。是为了观察某个数据的变化再做某件事。支持异步，比如说id变化时去发起一个网络请求。没有返回值，重点是执行副作用。没有缓存，数据一变化就会执行。
### 7. watch和watchEffect的区别？
- watch: 监听属性，当属性变化时，执行回调函数
- watchEffect: 监听属性，当属性变化时，执行回调函数。但是回调函数是同步的，不能有异步操作。
### 8. 虚拟Dom的理解？
- 是什么：用 JavaScript 对象描述真实 DOM 的结构，例如标签名、属性、子节点。
- 为什么用：
    1. 不直接频繁操作真实 DOM，先把变化算清楚，再一次性更新。
    2. 同一套描述可以渲染到浏览器、服务端或原生端。
    3. 让开发者用声明式的方式写页面，不用手动查找和修改节点。
- 基本流程：模板编译成渲染函数 -> 执行得到 vnode 树 -> 新旧 vnode 对比（patch/diff）-> 只更新有变化的地方。
- diff 的基本思路：
    1. 只比较同一层节点，不跨层移动。
    2. 节点类型不同，直接替换。
    3. 列表通过 key 判断节点是否复用，减少移动和重建。
    4. Vue3 在编译阶段会标记动态节点（patchFlag）、提升静态节点，减少运行时比较。
- 注意：虚拟 DOM 不一定比手动操作 DOM 快，它的优势是可维护性、跨平台和批量更新。节点很少、更新很明确的场景，直接操作 DOM 可能更快。

### 9. 组件之间有哪些通信方式？
1. **props / emit**：父子组件最常用。父传数据用 props，子通知父用 emit。
2. **v-model**：props + emit 的语法糖，适合表单类组件。
3. **provide / inject**：跨层级传递，避免一层层透传。注入的响应式对象要保持响应式，不要直接解构。
4. **attrs**：父组件传了但子组件没声明为 props 的属性，可以通过 `useAttrs()` 拿到，常用于二次封装组件。
5. **ref + defineExpose**：父组件通过 ref 调用子组件暴露的方法，适合弹窗、表单校验。
6. **插槽（slot）**：父组件向子组件传 UI 结构，不是传数据。
7. **Pinia**：跨页面、跨模块共享状态。
8. **事件总线**：可以用 mitt，但项目中要控制使用范围，避免事件满天飞、难以排查。

选择建议：父子优先 props/emit；跨层级用 provide/inject；全局状态用 Pinia；不要为了省事把所有东西都塞进全局状态。

### 10. Vue3 项目里常做哪些性能优化？
1. **减少响应式开销**：大对象、只读数据用 `shallowRef`、`shallowReactive` 或 `markRaw`，避免深层代理。
2. **用好缓存**：派生数据用 `computed`，不要用 `watch` 手动算；方法里避免重复计算。
3. **减少不必要更新**：拆分组件，让状态尽量靠近使用它的组件；列表项使用稳定 key。
4. **静态内容优化**：`v-once` 渲染一次，`v-memo` 按条件跳过更新。
5. **长列表**：使用虚拟滚动，只渲染可视区域。
6. **按需加载**：路由懒加载、异步组件、图片懒加载。
7. **缓存页面**：用 `KeepAlive` 保留频繁切换页面的状态，但要控制缓存范围。
8. **请求优化**：合并请求、缓存结果、防抖节流、取消重复请求。
9. **构建优化**：生产构建分包、压缩、CDN，分析包体积。
10. **先测量再优化**：用 Performance 面板确认瓶颈在渲染、计算还是网络，不要凭感觉加优化。

### 11. Vue3 + TS 常用写法
1. **ref 类型**：`const count = ref<number>(0)`，复杂对象可以写 `ref<User | null>(null)`。
2. **props 类型**：`defineProps<{ title: string; list?: Item[] }>()`。
3. **默认值**：用 `withDefaults` 给可选 props 设默认值。
4. **emits 类型**：`defineEmits<{ change: [value: string]; close: [] }>()`。
5. **事件对象**：原生事件用 `Event` 或更具体的 `MouseEvent`、`KeyboardEvent`。
6. **泛型组件**：`<script setup lang="ts" generic="T">`，适合表格、下拉框这类通用组件。
7. **组合式函数**：返回值显式标注类型，调用方更容易获得提示。

```vue
<script setup lang="ts">
interface Item {
  id: string
  name: string
}

const props = withDefaults(
  defineProps<{
    title: string
    list?: Item[]
  }>(),
  {
    list: () => [],
  },
)

const emit = defineEmits<{
  select: [item: Item]
  close: []
}>()

function handleSelect(item: Item) {
  emit('select', item)
}
</script>
```

**注意：** `defineProps`、`defineEmits` 是编译宏，不需要 import；类型写在泛型里，运行时不会做校验，接口数据仍然要用运行时校验兜底。
