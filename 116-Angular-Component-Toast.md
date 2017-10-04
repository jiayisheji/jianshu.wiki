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









