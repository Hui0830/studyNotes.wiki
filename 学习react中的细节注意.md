# 一、开发工具(脚手架)
1. create-react-app
2. react-boilerplate
3. react-redux-starter-kit
### create-react-app使用最为简单
* 安装
> npm install -g create-react-app
* 创建应用
> create-react-app appName
* 创建应用时过慢
> 设置国内淘宝代理（
`npm config set registry https://registry.npm.taobao.org`
-- 配置后可通过下面方式来验证是否成功
`npm config get registry`
-- 或`npm info express`）

***

# 二、易于维护组件设计要素（组件划分原则）
1. **高内聚**把逻辑紧密相关的内容放在一个组件中；
2. **低耦合**每个组件要尽量独立，即不同组件之间的依赖要尽量弱化。

***

# 三、react组件数据
1. prop是组件的对外接口，对外用prop；
> 如果一个组件要定义自己的构造函数，一定要记住在构造函数`constructor(props){}`第一行通过super（props）调用父类也就是React.Component的构造函数；如果未调用，那么组件实例被构造后，类实例的所有成员函数无法通过this.props访问到父组件传递过来的prop值。
2. state是组件的内部状态，内部使用state。
3. context
> 到prop的类型不是字符串是，在jsx中必须用{}将prop值包裹如`<child style={{width:"red"}} />`
### propTypes数据检验
1. propTypes
> 从 React v15.5 开始 ，React.PropTypes 助手函数已被弃用，官方建议使用 prop-types 库 来定义contextTypes。[react官方文档](http://www.css88.com/react/docs/typechecking-with-proptypes.html)
**propTypes检测只是一个辅助工具，并不会改变组件的行为，且定义propTypes属性不仅占用代码空间，而且propTypes检查也要消耗CPU计算资源；所以在生产环境一般去掉；现有babel-react-optimize具有自动去除功能（但应确保只在发布产品是使用）**

***
# 四、组件的生命周期
* 装载过程（Mount）：组件第一次在DOM树中的渲染过程；
* 更新过程（Update）：当组件被重新渲染的额过程；
* 卸载过程（Unmount）:组件从DOM中删除的过程。

**1. 装载过程**
  * constructor（可初始化数据）
  * getInitialState
  * getDefaultProps
  * componentWillMount（组件渲染前）
  * render
  * componentDidMount（仅在浏览器端执行，组件已渲染到DOM树，可进行AJAX请求填充内容）
> getInitialState和getDefaultProps只有在使用React.createClass方法创建组件类是才发生作用，es6语法创建不会产生作用（React.createClass已逐渐被Facebook官方废弃）

**2. 更新过程（Update）**
  * componentWillReceiveProps
  * shouldComponentUpdate
  * componentWillUpdate
  * render
  * componentDidUpdate
1. componentWillReceiveProps
> 此生命周期并不是当组件的props发生改变时才调用；实际只要是父组件的render函数被调用，在render函数里被渲染的子组件就会经历更新过程，不管父组件传给子组件的props有没有改变，都会触发子组件的componentWillReceiveProps函数（通过this.setState方法触发的更新不会调用这个函数）
2. shouldComponentUpdate(nextProps,nextState)
> 返回一个布尔值告诉此次更新是否继续，决定一个组件什么时候不渲染；

**3. 卸载过程**
> 此过程只涉及componentWillUnmount函数，主要负责清理工作