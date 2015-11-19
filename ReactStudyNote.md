React入门
========

运行React需要的3个库： react.js、react-dom.js、Browser.js

> react.js时React的核心库

> react-dom.js是提供与DOM相关的功能

> Browser.js的作用时将JSX语法转换为JavaScript语法，这一步较耗时间，世界上线时可以放到服务器完成，

`$ babel src --out-dir build`

HTML模板
========
使用React的网页源码，模板如下：

```html

<DOCTYPE html>
<html>
  <head>
    <script src="./react.js"></script>
    <script src="./react-dom.js"></script>
    <script src="./browser.min.js"></script>
  </head>
  <body>
    <div id="example"></div>
    <script type="text/babel">
      // ** Our code goes here! **
    </script>
  </body>
</html>
	
```

ReactDOM.render()
=================
ReactDOM.render 是React的基本方法，用于将模板转为HTML语言，并插入指定的DOM节点。

```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('example')
);

```

JSX语法
=======

	JSX语法允许HTML与JavaScript混写，遇到HTML标签（以〈开头），用HTML规则解析；
	遇到代码块（以{开头）,用Javascript规则解析。

React组件
========

React允许将代码封装成组件(component)，然后像插入普通HTML标签一样，在网页中插入这个组件。
React.createClass方法用于生成一个组件类。

>组件的名字必须首字母大写

>组件类必须有自己的render方法，用于输出组件

>组件的用户与原生的HTML标签一样，可以加入属性，组件的属性可以在组件类的this.props对象上获取

>**注：添加组件的属性，class属性需要写成className，for属性需要写成htmlFor，因为class和for是JavaScript的保留字**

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