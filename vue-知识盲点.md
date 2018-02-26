1. 如何在事件处理函数中同时获取父组件和子组件的参数

在子组件向父组件通过事件传递数据时，往往需要在处理函数中，同时需要父组件的参数和子组件的参数，如何解决这个问题呢? 比较笨的方法是，父
组件先把值传递子组件，子组件在触发事件时再传递回来。比较好的解决方案是，使用$event或arguments，如`<child @change="handleChange(args0, $event)" />` $event对处理一个参数比较好，如果想接受多个参数就需要使用arguments了。需要注意的是$event这里并不表示DOM事件，而是子组件传递回来的数据，这是因为Vue在底层对模板编译时，会对所有事件默认添加$event参数。这个和React的参数传递相比就隐晦的多，React就是简单的函数调用，通过bind或柯里化就能搞定，这也可能就是模板的劣势吧！

2. Vue源码数据依赖几个疑惑

* 为什么在构建Observer类时，需要声明一个dep属性

  这是因为Vue只能对已存在的属性进行收集，当属性修改了就可以更新了。为了能够动态添加删除属性，Vue使用set和del函数单独完成，当对象新添加一个属性时，需要通过$set这种方式添加，删除一个属性时，需要通过$del这种方式删除。为了保证页面的正确性，当添加删除属性时需要对页面重新渲染，这也是为什么需要在构建Observer类时，需要声明一个dep属性原因。

* 为什么在defineReactive中如果属性的值（childOb）是对象时，也要进行收集

  这个和上一个问题是同一个问题，一个对象除了每一个属性要收集依赖，对象自身也需要收集依赖，目的也是为了当添加删除属性时需要对页面重新渲染。具体代码在core->observer->index.js->set或del函数的最后ob.dep.notify()通知更新。

* 为什么在dep.js中用队列的形式维护Dep.target而不是直接赋值

  这是因为便于维护，在某些场景下数据之间可能存在相互引用，target需要记录上次访问的watcher对象，当使用完毕后还原到上一个watcher对象。如，计算属性a需要计算属性b,当使用a时，target指向a的watcher，从getter中取值，这时会使用b，这时target指向b的watcher，当b取值结束，需要将target指向a的watcher，继续执行后续的逻辑。这种模式正好满足先进先出也就是队列的模式。

* Vue是如何触发更新的

  Vue在初始化数据的时候，会调用observe函数，该函数主要对data的属性进行遍历，通过defineReactive对每一个属性进行依赖收集，在defineReactive中是通过Object.defineProperty对属性的get和set重写，在vue初始化完毕后，在mountComponent中会实例化一个watcher对象，
`vm._watcher = new Watcher(vm, updateComponent, noop)
 var updateComponent = () => {
   vm._update(vm._render(), hydrating)
 }`
因为watcher的lazy=false，所以会立即调用_watcher的getter方法，也就是updateComponent方法，在执行_render方法时，这时的Dep.target===vm._watcher，所有的响应式数据的dep都会把这个依赖添加到自己依赖数组中，当数据修改时，会调用dep.notify() —> _watcher.update —> _watcher.run —> _watcher.get(即updateComponent)

* Watcher中的dirty属性有什么作用

* Vue的computed是如何实现的

* Watcher中的依赖收集是如何维护的，为什么这么复杂

* 不同的Watcher是如何更新的



