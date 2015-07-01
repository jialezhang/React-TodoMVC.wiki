1. ### Flux 对于 Store 的解释

Store 包含着 APP的 状态（state） 和 逻辑（logic）部分。他们的角色和传统 MVC 中的 Model 有点类似，但是他们却管理着很多对象的状态。 Store 和 Backbone 的 collection 也不一样，它并不仅仅只是管理一堆 ORM-Style 的对象，而是在 APP 特定域中 管理整个 APP 的状态;

一个 Store 在 dispathcer 上面 注册 （register） 自己并且提供了一个回调函数 （callback）， 这个回调函数接受一个数据 payload 作为参数。这个 payload 包含了一个带有属性（attribute） 的动作 （action），这个属性标识出动作的类型（type）。在 Store 注册时提供的回调函数下，一个依据动作类型可更改状态被用于同 payload 交流并且提供合适的钩子（hooks）到 Store 的内部方法中； 这样就能允许一个动作可以通过 dispatcher 更新 Store 的状态（state）；总之，当所有的 Store 都更新完毕， 它们（stores）会广播 （broadcast）一个事件表明自己的状态已经改变，所有它们的视图就能更新自己的状态（state）并且更新视图了；

1. ### Alt 关于 Store 的实现

这些被 alt.createStore 返回的 Store 不会拥有在你 StoreModel 中定义的方法，因为 flux Stores 没有直接的 setter。然而，在你 StoreModel 中定义的所有静态方法（static methods）都会被转移到这个对象中；

请注意：在 StoreModel 中定义的静态方法（Static Method） 只是一些为了作为公共方法暴露给你的 alt instance 的合成语法糖。这也就是说，this 将被绑定到 Store 的实例中。所以在 Constructor 中使用 StoreModel#portPublicMethods 显式的暴露方法是很推荐的做法；