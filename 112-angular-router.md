# angular-router
> 号称宇宙最强的路由。

这里是官方[教程](https://angular.cn/guide/router)，很长。这里我就长话短说。

## 设置<base href>
```html
<base href="/">
```
index.html文件以及设置好了，我们不需要管了。这是一个html标签，简单理解它是设置相对路径的跟标签。

## 引入核心包
```ts
import { RouterModule, Routes } from '@angular/router';
```

## 常用路由指令及写法：
- routerLink 路径
- queryParams 查询参数
- routerLinkActive 当前激活的路由，可以显示高亮
- router-outlet 插槽，它丢哪里，路由的对应的组件就显示在哪里

### routerLink 路径
几种常用的路径写法：
```html
http://localhost:4200/product
<a routerLink='/product'></a>
http://localhost:4200/product/1
<a [routerLink]=['/product',1]></a> 
http://localhost:4200/product/1/info
<a [routerLink]=['/product',1,'/info']></a>
```
通过写法可以得出，routerLink是将路径分隔成一个数组，用`/`隔开

### queryParams 查询参数
```html
http://localhost:4200/search?q=jiayi
<a [routerLink]=['/search'] [queryParams]="{q: 'jiayi'}"></a>
```
queryParams接受一个对象，里面值就是要查询数据，在路径`?`后面，一般js里面写的比较多。

### routerLinkActive 当前激活的路由
```html
http://localhost:4200/search?q=jiayi
<a [routerLink]=['/search'] [queryParams]="{q: 'jiayi'}" routerLinkActive="active" class="active"></a>
```
如果浏览器的地址和路由匹配，那么就在当前元素添加类`active`,这是最简单的写法了。
```html
<a routerLink="/user/bob" routerLinkActive="class1 class2">Bob</a>
<a routerLink="/user/bob" [routerLinkActive]="['class1', 'class2']">Bob</a>
```
这是添加多个类。

你会看到问题，如果当前结构是这样的：
```html
<ul>
   <li routerLinkActive="active"><a routerLink="/user/bob">Bob</a></li>
   <li routerLinkActive="active"><a routerLink="/user/bob">Bob</a></li>
</ul>
```
### router-outlet 插槽
```html
默认写法：
<router-outlet></router-outlet>
多视图写法：
<router-outlet name='left'></router-outlet>
<router-outlet name='top'></router-outlet>
插槽自定义事件：可以在设置插槽的组件里监听激活和销毁状态
<router-outlet (activate)='onActivate($event)' (deactivate)='onDeactivate($event)'></router-outlet>
```
默认写法很简单，吧这个标签丢哪里，哪里就可以显示对应配置的路由。
多视图写法，是一个比较高级的写法，如果用过angularjs的ui-router就不会陌生，它实现

```
+---------+---------------------------------+
|*Left*   |  Top                            |
|         +---------------------------------+
|         |                                 |
|         |                                 |
|         | Main                            |
|         |                                 |
|         |                                 |
|         |                                 |
+---------+---------------------------------+
```
这就是一个页面，你现在`Main`主要的部分，Left和Top可能结构是不变的，但是每个页面它们的内容不一样，我们就可以用到类似的多视图写法。怎么配置后面路由配置在详细讲解。

## 路由事件
路由事件是一个很重要的东西，我可以捕捉它事件来做不同的事情。比如[Angular官网](https://angular.cn)，最上面的一条红色的进度条，每次在切换时候，都会显示[progress-bar](https://material.angular.io/components/progress-bar/overview)动画效果，切换完成就消失了,这是怎么做到的呢？
其实这个效果，progress-bar动画是这个组件完成的，一段css3动画。显示隐藏这个progress-bar，是由路由事件来完成。我们来看下路由事件：

路由器事件 | 描述
---|---
NavigationStart | 在导航开始时触发
RoutesRecognized | 在路由器解析完URL，并识别出了相应的路由时触发
RouteConfigLoadStart | 在Router对一个路由配置进行惰性加载之前触发。
RouteConfigLoadEnd | 在路由被惰性加载之后触发。
NavigationEnd | 在导航成功结束之后触发。
NavigationCancel | 在导航被取消之后触发。 这可能是因为在导航期间某个路由守卫返回了false。
NavigationError | 在导航由于意料之外的错误而失败时触发。

对此我们可以看出，我们需要哪些事件了，`NavigationStart`事件让`progress-bar`动画显示出来，`NavigationEnd`、`NavigationCancel`、`NavigationError`三个事件触发时，隐藏`progress-bar`动画。在pc端可以做这样的动画，在移动端还可以做过场动画，省的用户等待加载无聊。

## 路由时传递数据
1. 在查询参数中传递数据
```
/product?id=1&name=2 => ActivateRoute.queryParams[id]
```
2. 在路由路径中传递数据
```
{path:/product/:id} => /product/1 => ActivateRoute.params[id] 
```
3. 在路由配置中传递数据
```
{path:product, component:ProductComponent, data:[{name:'jiayi'}] => ActivatedRoute.data[0][name]
```
4. 预先获取路由数据
```
{
   path: 'team/:id',
   component: TeamCmp,
   resolve: {
      team: TeamResolver
   }
} => this.route.data
    .subscribe((data: { team: Team }) => {
      this.team = data.team;
    });
```
resolve有2种返回方式：Promise|Observable，官方直有Promise例子，返回确实Observable，是不是比较扯淡。我当时被这个东西折磨了3个晚上时间，已经解决了。用到它们的时候回专门介绍它们的写法。

路由之间传递参数是一个很重要话题，很多人都会问这个问题，我a路由跳转到b路由，怎么a的参数传递过去，其实除了以上方法还有3个方法
一个是存在本地存储里，一个是通过依赖出入服务，一个是全局变量。
以上各有优势和缺陷，合适的方法做合适的工作。

## ActivatedRoute 路由信息







