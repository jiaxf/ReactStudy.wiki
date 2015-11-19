React入门
========

运行React需要的3个库： react.js、react-dom.js、Browser.js

> react.js时React的核心库

> react-dom.js是提供与DOM相关的功能

> Browser.js的作用时将JSX语法转换为JavaScript语法，这一步较耗时间，世界上线时可以放到服务器完成，

`$ babel src --out-dir build`

React组件的生命周期
========


组件的生命周期分为三个状态：

 - Mounting：已插入真实DOM
 - Updating：正在被重新渲染
 - Unmounting：已移出真实DOM

React为每个状态都提供了俩种处理函数，will函数在进入状态之前调用，did函数在进入状态之后调用，三种状态共计五种处理函数。

 * componentWillMount()
 * componentDidMount()
 * componentWillUpdate(object nextProps, object nextState)
 * componentDidUpdate(object prevProps, object prevState)
 * componentWillUnmount()

React还提供俩种特殊状态的处理函数

 - componentWillReceiveProps(object nextProps): 已加载组件收到新的参数时调用
 - shouldComponentUpdate（object nextProps, object nextState): 组件判断是否重新渲染时调用