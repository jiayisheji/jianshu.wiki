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

### 搭建文件
书写简单代码让对应的文件都串联起来，不会出现Error问题。我们就可以继续。。。

index.ts
```ts
export * from './toast.module';
export * from './toast.service';
```
模块需要导入到`core`里，服务需要给其他组件依赖注入使用。

toast.ts
```
export interface Toast {
}
```
我们暂时也不知道需要什么类型接口，后面在完善。


在配置模块之前，先看模块配置说明：
```ts
export interface NgModule {
    /**
     * Defines the set of injectable objects that are available in the injector
     * of this module.
     *
     * ## Simple Example
     *
     * Here is an example of a class that can be injected:
     *
     * ```
     * class Greeter {
     *    greet(name:string) {
     *      return 'Hello ' + name + '!';
     *    }
     * }
     *
     * @NgModule({
     *   providers: [
     *     Greeter
     *   ]
     * })
     * class HelloWorld {
     *   greeter:Greeter;
     *
     *   constructor(greeter:Greeter) {
     *     this.greeter = greeter;
     *   }
     * }
     * ```
     * providers: 这个选项是一个数组,需要我们列出我们这个模块的一些需要共用的服务,才可以在这个模块的各个组件中通过依赖注入使用.
     */
    providers?: Provider[];
    /**
     * Specifies a list of directives/pipes that belong to this module.
     *
     * ### Example
     *
     * ```javascript
     * @NgModule({
     *   declarations: [NgFor]
     * })
     * class CommonModule {
     * }
     * ```
     * declarations: 数组类型的选项, 用来声明属于这个模块的指令,管道等等.才可以在这个模块中使用它们.
     */
    declarations?: Array<Type<any> | any[]>;
    /**
     * Specifies a list of modules whose exported directives/pipes
     * should be available to templates in this module.
     * This can also contain {@link ModuleWithProviders}.
     *
     * ### Example
     *
     * ```javascript
     * @NgModule({
     *   imports: [CommonModule]
     * })
     * class MainModule {
     * }
     * ```
     * imports: 数组类型的选项,我们的模块需要依赖的一些其他的模块,就可以直接使用别的模块提供的一些指令,组件等等
     */
    imports?: Array<Type<any> | ModuleWithProviders | any[]>;
    /**
     * Specifies a list of directives/pipes/modules that can be used within the template
     * of any component that is part of an Angular module
     * that imports this Angular module.
     *
     * ### Example
     *
     * ```javascript
     * @NgModule({
     *   exports: [NgFor]
     * })
     * class CommonModule {
     * }
     * ```
     * exports: 数组类型的选项,我们这个模块需要导出的一些组件,指令,模块等;把自己共享给别人使用 
     */
    exports?: Array<Type<any> | any[]>;
    /**
     * Specifies a list of components that should be compiled when this module is defined.
     * For each component listed here, Angular will create a {@link ComponentFactory}
     * and store it in the {@link ComponentFactoryResolver}.
     * entryComponents: 数组类型的选项,指定一系列的组件,这些组件将会在这个模块定义的时候进行编译
     * Angular会为每一个组件创建一个ComponentFactory然后把它存储在ComponentFactoryResolver
     */
    entryComponents?: Array<Type<any> | any[]>;
    /**
     * Defines the components that should be bootstrapped when
     * this module is bootstrapped. The components listed here
     * will automatically be added to `entryComponents`.
     * bootstrap: 数组类型选项, 指定了这个模块启动的时候应该启动的组件.当然这些组件会被自动的加入到entryComponents中去
     */
    bootstrap?: Array<Type<any> | any[]>;
    /**
     * Elements and properties that are not Angular components nor directives have to be declared in
     * the schema.
     *
     * Available schemas:
     * - `NO_ERRORS_SCHEMA`: any elements and properties are allowed,
     * - `CUSTOM_ELEMENTS_SCHEMA`: any custom elements (tag name has "-") with any properties are
     *   allowed.
     *
     * @security When using one of `NO_ERRORS_SCHEMA` or `CUSTOM_ELEMENTS_SCHEMA` we're trusting that
     * allowed elements (and its properties) securely escape inputs.
     * schemas: 不属于Angular的组件或者指令的元素或者属性都需要在这里进行声明.
     */
    schemas?: Array<SchemaMetadata | any[]>;
    /**
     * An opaque ID for this module, e.g. a name or a path. Used to identify modules in
     * `getModuleFactory`. If left `undefined`, the `NgModule` will not be registered with
     * `getModuleFactory`.
     * id: 字符串类型的选项,模块的隐藏ID,它可以是一个名字或者一个路径;用来在getModuleFactory区别模块,如果这个属性是undefined，那么
     * 这个模块将不会被注册.
     */
    id?: string;
}
```
toast.module.ts
```
@NgModule({
  imports: [
    CommonModule
  ],
  declarations: [
    ToastComponent,
    ToastItemComponent
  ],
  providers: [
    ToastService
  ],
  entryComponents: [
    ToastComponent,
    ToastItemComponent
  ],
  exports: [
    ToastComponent,
    ToastItemComponent
  ]
})
```
`CommonModule`是包含所有基本Angular指令的模块，其他导入导组件出这里就不解释了。上面有Angular提供解释。

其他页面就写很简单了，例如toast-item组件，只需要在初始化，打印'app-toast-item'即可。
```ts
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-toast-item',
  templateUrl: './toast-item.component.html',
  styleUrls: ['./toast-item.component.css']
})
export class ToastItemComponent implements OnInit {

  constructor() { }

  ngOnInit() {
    console.log('app-toast-item')
  }

}

```
页面跑起来，跑起来没有问题才能继续。
> 这里说个**重点**: 一般模块只需要用`exports`导出组件，模块，管道等即可，但是这种独立模块需要加上`entryComponents`,不然就会报错，说你用的这个组件不是一个元素。

### 消息容器
#### 1. 显示在屏幕之上
```css
:host{
  position: fixed;
  z-index: 999999;
  pointer-events: auto;
}
```
我们只需要给它固定定位，然后加上一定高的层级。
#### 2. 显示在屏幕各个位置
```css
:host{
  position: fixed;
  z-index: 999999;
  pointer-events: auto;
  &.left {
    left: 12px;
  }
  &.top {
    top: 12px;
  }
  &.right {
    right: 12px;
  }
  &.bottom {
    bottom: 12px;
  }
  &.center {
    left: 50%;
    transform: translateX(-50%);
  }
  &.middle{
    top: 45%;
  }
}
```
我们只需要定义这个6个位置，就可以随意组合了，想要的效果了。如果不满意还可以自己定义。

#### 3. 每个消息都是一个消息块，依次显示出来
```html
<app-toast-item class="toast"></app-toast-item>
<app-toast-item class="toast"></app-toast-item>
<app-toast-item class="toast"></app-toast-item>
<app-toast-item class="toast"></app-toast-item>
<app-toast-item class="toast"></app-toast-item>
```
因为使用Angular-cli创建的组件，默认会给组件html加上`<p>toast-item works!</p>`
现在页面就会显示
```html
<p>toast-item works!</p>
<p>toast-item works!</p>
<p>toast-item works!</p>
<p>toast-item works!</p>
<p>toast-item works!</p>
```
这是手工添加的，好弱鸡，要自动才行。
```html
<app-toast-item class="toast" *ngFor="let toast of toasts"></app-toast-item>
```
使用内置`*ngFor`(注意一定要有*号)，[ngFor](https://angular.cn/api/common/NgForOf)的写法可以参考这里，类似ES6的for-of写法。
我们去组件里面定义一个数组toasts，随便添加几行数据。来完成上面的效果。
```
toasts:Array<number> = [1,2,3,4,5];
```
如果单单就显示这样太简单了，来玩个复杂的父子传递数据。
```
<app-toast-item class="toast" *ngFor="let toast of toasts" [toast]="toast"></app-toast-item>
```
怎么给组件绑定数据，[单向输入](https://angular.cn/guide/template-syntax#单向输入)，简单说[绑定属性]，(绑定事件)，[(双向绑定)]（注意写法，中括号在外，小括号在内）

你肯定会直接去`toast-item.component.html`
```html
<p>
   toast-item {{toast}} works!
</p>
```
然后浏览器就报错了，webpack编译不会报错，因为写的没有语法错误。
```
Can't bind to 'toast' since it isn't a known property of 'app-toast-item'.
1. If 'app-toast-item' is an Angular component and it has 'toast' input, then verify that it is part of this module.
2. If 'app-toast-item' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component. ("<app-toast-item class="toast" *ngFor="let toast of toasts" [ERROR ->][toast]="toast"></app-toast-item>
```
遇到浏览器报错不要懵逼，这错误很是很人性化提示了，比angularjs好多了，如果看不懂英文拿去谷歌翻译，可以看个大概。简单翻译一下：

不能绑定'toast'，因为它不是'app-toast-item'的已知属性。
1. 如果'app-toast-item'是Angular组件，并且具有'toast'输入，则验证它是该模块的一部分。
2. 如果'app-toast-item'是Web组件，则将'CUSTOM_ELEMENTS_SCHEMA'添加到该组件的'@ NgModule.schemas'以抑制此消息。
3. 允许任何属性向该组件的“@ NgModule.schemas”添加“NO_ERRORS_SCHEMA”。 （“<app-toast-item class =”toast“* ngFor =”toast to toast“[错误 - >] [toast] =”toast“> </ app-toast-item>

简单说'toast'不是一个标准html或者dom属性，Angular不认，除非你去注册这个属性。怎么注册：[通过输入型绑定把数据从父组件传到子组件](https://angular.cn/guide/component-interaction#通过输入型绑定把数据从父组件传到子组件。), 使用`@Input装饰器`。

```
import {Component, Input, OnInit} from '@angular/core';

@Component({
  selector: 'app-toast-item',
  templateUrl: './toast-item.component.html',
  styleUrls: ['./toast-item.component.css']
})
export class ToastItemComponent implements OnInit {
  @Input() toast: object;

  constructor() { }

  ngOnInit() {
    console.log('app-toast-item')
  }
}
```
只需要加上`@Input() toast`即可。

#### @Input()几种写法
1. 直接绑定
```
@Input() toast: object;
```
组件告诉装饰器@Input()，组件说：哥们，我爹给我一个属性，我不认识，你需要加个属性，帮忙注册一下。@Input()回答：没问题。

2. 别名绑定
```
@Input('toast') item: object;
```
组件告诉装饰器@Input()，组件说：哥们，我爹给我一个属性，我不认识，你需要加个属性，帮忙注册一下。@Input()回答：没问题。组件说：哥们，这个属性名太戳了，换个高档点吧。@Input()回答：没问题。

> **重点**：不过tslint好像对第二种报错，推荐使用第一种绑定；

3. 高级绑定
```
private _value = {};

  @Input()
  set toast(value: object) {
    this._value = value || {};
  }

  get toast(): object { return this._value; }
```
组件告诉装饰器@Input()，组件说：哥们，我爹给我一个属性，我不认识，你需要加个属性，帮忙注册一下。@Input()回答：没问题。组件说：哥们，这个属性传进值不知道是个什么东西，你可以帮我处理一下吗。@Input()回答：没问题。

> 总结：如果没有其他需求，第一种足够完成所有需求，如果要拦截父组件中值的变化，并采取行动，请用第三种。**千万不要用第二种**

#### 4. 怎么显示消息容器
弹出型的组件，无论是 Dialog、Notification、Toast 还是其它的，都有一些共通的问题需要解决，
1. 多个弹层同时出现时，z-index的顺序如何确定
2. 多个弹层同时出现时，需要共享遮罩层吗
3. 是否可以自我管理，例如：定时或者点击遮罩层关闭弹层，什么时候销毁。
4. 如何支持快捷方式，例如：用时创建一个，关闭后销毁
5. 模态，是否需要阻止滚动

> 上面列出一个主要问题是组件放在哪。

其实这个问题有大致分2种，命令式驱动，状态式驱动。
- 命令式驱动
命令式驱动：简单理解就是传统dom操作，使用操作dom方式去处理开启、关闭、销毁自身的逻辑
```js
$('.open-modal').on('click', function () {
  var modal = new Modal()
  modal.$appendTo('body')
  modal.open()
});
modal 内部会自动封装一切我们想要逻辑。怎么开启，怎么关闭，怎么销毁，可以监听关闭事件。这块`Bootstrap`的`Modal`做的非常不错很完善。
```

- 状态式驱动
状态式驱动：目前流行数据驱动视图，而不是直接操作dom，基于组件化一些思维就需要去改变了，以状态开驱动显示或者关闭，销毁只是当前插入组件，父容器继续保留。

```js
// 开启
this.openModal = true

// 关掉
this.openModal = false
// <modal> 页面使用自定义标签来控制父容器，需要使用就会去加载对应子容器，把他们显示和关闭。
```

这里我们采用状态式驱动来构建Toast组件。

在页面没有任何消息时候，Toast父容器存在，只有添加消息之后Toast子容器才显示出现，随着时间设置消失。

#### 5. 怎么让消息容器和当前组件交互

