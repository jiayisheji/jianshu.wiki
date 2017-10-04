# Angular Component Toast

## Toast是什么
Toast翻译成中文叫烤面包片，是不是很搞笑。如果介绍完它的效果，可能觉得不搞笑了，很贴切。

> Toast是包含用户点击消息。Toast类会帮助你创建和显示这些。Android中的Toast是一种简易的消息提示框。当视图显示给用户，在应用程序中显示为浮动。和Dialog不一样的是，它永远不会获得焦点，无法被点击。用户将可能是在中间键入别的东西。Toast类的思想就是尽可能不引人注意，同时还向用户显示信息，希望他们看到。而且Toast显示的时间有限，Toast会根据用户设置的显示时间后自动消失。--- ps：来源百度百科

我们看上面文字介绍大概可以总结一下Toast是什么：Toast是来自Android消息提示框。

## 消息提示框
说起消息提示框，我们不得不说浏览器提供三个方法：

- alert：警告框
- confirm：提示框
- prompt：对话框

上面几个是`winodw`对象提供给我们的，我们平常调试都会用他们，用他们有什么也没有什么不好的，就是样子丑了一点，每个浏览器界面还长得不一样。

那有什么不好的地方：
1. 如果ui设计师要自己画一个炫酷的提示框，我们就懵逼了（臣妾做不到呀）。
2. 一点这些框出现在页面所有的东西都不能点击，只能关闭按钮才能做其他事情。
3. 它总是显示顶部居中的位置。
4. 不能再框里放想要的内容，只能放纯文本。

因为这些缺陷，各种大牛就整理一下通用的规范：例如：Modal，Alert，Toast，Notification，Snackbars，Dialog等

`Dialog`已经成为`W3C`规范，对应的标签，样式，行为交互。Dialog简单理解和Modal是一个东西，他们叫法不一样而已。

`Alert`是一个直接显示页面上的提示框。

`Toast` or `Notification` or `Snackbars` 可以理解是一个相对屏幕定位的`Alert`。

说起消息提示框，我们来看看各大常用前端UI组件库，他们怎么定义消息提示框。这里主要说界面和样式，不涉及交互效果。

### Bootstrap
`Bootstrap`是一个很出名的ui库，统一风格标准ui库，ui组件整体偏后台管理系统和原型系统风格。是一个快速搭建网站不错的选择。它整合Angular框架UI组件库

[Alert](https://v4.bootcss.com/docs/4.0/components/alerts/)，它是`Bootstrap`很早就有直接显示在界面消息提醒，在配合表单验证来使用看着很不错。

[Modal](https://v4.bootcss.com/docs/4.0/components/modal/)，是`Bootstrap`很受欢迎的组件之一，功能比较强大，扩展性比较好。我也比较喜欢用。

`Bootstrap`自带消息提醒框只有这2个。

### Ant Design
`Ant Design`是蚂蚁金服体验技术部出品，里面有很多设计风格，设计标准指南。很受前端同学喜欢，它整合目前浏览器框架UI组件库，（React/Angular）。

[Alert](https://ant.design/components/alert-cn/)，它整体效果类似`Bootstrap`。

[Modal](https://ant.design/components/modal-cn/)，弹出效果还不错，至于功能还没有使用过，这里不做评价。

[Message](https://ant.design/components/message-cn/)，它就是一个定位在顶部中间位置的`Alert`。显示一定时间后消失。

[Notification](https://ant.design/components/notification-cn/)，它就是一个定位在页面任意位置的`Alert`。显示一定时间后消失。

`Ant Design`自带消息提醒框只有这4个。

### Material Design
Google I/O 2014 发布的 `Material Design` 势必将会成为统一 `Android Mobile`、`Android Table`、`Desktop Chrome` 等全平台设计语言规范，对从业人员意义重大。和`Ant Design`类似，`Material Design`也是一套设计规范。（打不开原版，国内开源贡献者中文版）

[Dialog](http://design.1sters.com/material_design/components/dialogs.html)，它整体你会看着比较另类，`Bootstrap`风格看多了而已。

[Snackbar 与 Toast](http://design.1sters.com/material_design/components/snackbars-and-toasts.html)，谷歌把它们合在一起，说明它们有很多相同的地方。

`Material Design`自带消息提醒框只有这3个。

## Toast设计
Toast是一种针对操作的轻量级反馈机制，常以一个小的弹出框的形式，出现在屏幕上方或者屏幕右上方。它们出现在屏幕所有层的最上方，包括浮动操作按钮。然后像烤面包一样，一片一片的独立的消息显示效果，成功，失败，警告，等待，信息等提示。每个效果都对应不同的显示时间，当到达这个时间以后就关闭。

我们来模拟一下：
1. 需要有一个容器，来装载消息队列。
2. 这个容器在最顶层，相对屏幕定位。
3. 在屏幕显示的位置
4. 每个消息都是一个消息块，依次显示出来，像烤面包一样。
5. 需要有一个type，来表示这个什么消息框。
6. 需要有一个icon吗，根据对应的type显示。
7. 需要有一个title，来标识一下标题。纯文本
8. 需要有一个body，表示填充内容，这个内容是什么，可以是一段文字，可以是html代码，可以是一个子组件，更大程度满足自定义扩展
9. 需要有一个消失的时间，可以自定义也可以默认
10. 需要有关闭的按钮，也要有对应的事件，需要去捕捉关闭事件，供组件监听并做后续交互效果。
11. 需要一个销毁策略

基本就这些需要场景。接下来我们就需要用代码来完成这些场景。

## 组件分类
现在都是组件化，那么组件也需要分类：
### 独立组件
可以拆分提取出来的独立组件，独立服务，独立的模板，独立样式，独有逻辑。不涉及业务代码，这类组件为单独模块封装，以后可以方便提取，下一个项目需要用同样的功能，只有把模块移过去就好了，这就是开源UI库起点。

### 公共组件
这是在业务中需要多次用到，可以颗粒化，把他们拆分成公共组件，在其他地方使用，他们也是一样有独立服务，独立的模板，独立样式，独有逻辑。他们修改只需要改一个地方，引入的位置全部修改。减少重复劳动。

### 业务组件
这是对于某一个业务的组件，重用性比较小，一般作为容器存在。也是相对比较独立，它是拼装其他组件的集合。

> 这里把`Toast`定义为独立组件。为以后做自己组件库做准备，目标远大。

## 组件设计
我们前面讲过，根据最佳实践，也是Angular提供的模块化设计思路，我们分了shared（共享模块）、pages（业务模块）、core（核心模块）。
它们对应不同的功能。我们把独立组件都放在`core`下。

### 建立对应的文件
根据上面分析，我们有一个容器包裹消息队列，一个消息块。那么就需要2个组件文件了。我们需要他们组建在一起，模块化，独立模块。还需要有单独样式，操控他们的逻辑。

```
toast
   index.ts   // 快捷导出
   toast.ts   // 接口
   toast.module.ts  // 模块
   toast.service.ts   // 服务
   toast.component.ts  // 消息容器组件
   toast.component.css // 消息容器组件css
   toast.component.html // 消息容器组件html
   toast-item   // 消息块
      toast-item.component.ts  // 消息块组件
      toast-item.component.css  消息块组件css
      toast-item.component.html 消息块组件html
```









