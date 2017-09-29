# 使用icomoon制作IconFont
## 关于IconFont
IconFont，叫图标字体，字体我们都知道，对应的文字。为什么要用图标字体，我们在网站上常用很多icon小图标，来丰富点缀网页，但是他们很多，我们需要用精灵图来整合它们，它们的缺点是没一种颜色需要一张对应的图（这里指的纯色的icon，颜色丰富的还是需要用图片）。W3C发布字体引入这功能，@font-face，兼容性很很广，连淘汰的ie6也可以支持，为此就有图标字体诞生了，ie6不支持png24图片需要用很多hack来完成兼容，图标字体就可以绕开这个问题，做一款字体很麻烦，很多字体都可以卖钱，例如：方正。 这样麻烦我们还要去做，还好有人给我们做了转换工具，帮助我们快速完成。

## IconFont制作
这里引入[字体图标制作详解](http://mux.alimama.com/posts/1025)，这是阿里妈妈MUX出品，他们同时制作一个开源[iconfont](http://www.iconfont.cn/)制作转换工具社区，里面有很多人在里面添砖加瓦，有一个庞大的图标库，非常赞。今天的主角是[icomoon](https://icomoon.io/)，只从我知道它的存在了，就一种用它。

## 获取svg
AI中绘制好的图形另存为SVG，PS cc也可以导出svg，不过没有AI好，这是自己制作图标。
我们现在已经有简书这个网站了，该怎么获取svg了，就不用自己去找图标了。

![](https://user-images.githubusercontent.com/6111778/30793052-be18d9a0-a1f1-11e7-8408-9d41034bf1c8.png)

1. 打开谷歌的开发者工具，最右边的三个点 => More Tools => Search，这样就打开了搜索面板，这个搜索很强大的，你在里面输入内容回车，只要当前页面里面有的，html，css，js关键字，都会被搜索出来。
2. 输入关键字，`iconfont` (因为简书使用的是[iconfont](http://www.iconfont.cn/))
3. 会显示对应的内容，图标字体是css引入的，那么直接选合适的css文件，点击文件内容，(注意：点击文件名会收起）会在Sources面板自动打开该文件，因为文件是压缩的，点文件左下角的括号，就可以展开了。
4. 就可以看到以下代码了：
```css
@font-face {
    font-family: iconfont;
    src: url(//cdn2.jianshu.io/assets/fonts/web/iconfont-15631c85e8dc5addfa0c9728d3ce2088.eot);
    src: url(//cdn2.jianshu.io/assets/fonts/web/iconfont-15631c85e8dc5addfa0c9728d3ce2088.eot) format("embedded-opentype"),url(//cdn2.jianshu.io/assets/fonts/web/iconfont-c3edb33d1d8968f8162506a1d3627992.woff) format("woff"),url(//cdn2.jianshu.io/assets/fonts/web/iconfont-a61e7efa02f0bc07c77e02ae47781de7.ttf) format("truetype"),url(//cdn2.jianshu.io/assets/fonts/web/iconfont-3ba99e75b9a156132cf7901140f24eb3.svg) format("svg")
}

```
我们只需要获取`//cdn2.jianshu.io/assets/fonts/web/iconfont-3ba99e75b9a156132cf7901140f24eb3.svg`在浏览器打开，你会看到一片空白，不要怀疑人生，直接`ctrl+s`,另存为到桌面即可，浏览器会自动下载该文件，你也可以存在任意位置，只要方便我们接下来使用就行。

## 使用icomoon
打开[icomoon](https://icomoon.io/)官网，外国网站，访问速度还不错，打开很快，如果你英文好，就看看页面里面的内容说的啥，英文不好的跳过了，直接点击右上角的【IcoMoon APP】那个紫色的按钮，就会进到这个[页面](https://icomoon.io/app/#/select)。

> ps：icomoon这个网站还是angular1.3.6做的。

选择`Import Icons`紫色的按钮，选择我们在简书下载的那个svg文件，
![image](https://user-images.githubusercontent.com/6111778/31001145-2cd4e9f4-a514-11e7-8cdd-3c255d4b8fbf.png)

> The glyphs in your SVG font were loaded.Use this font's metrics and metadata when exporting fonts?
 英文不好的我：您的SVG字体中的字形已加载。导出字体时，请使用此字体的指标和元数据？

直接`yes`就好。

![image](https://user-images.githubusercontent.com/6111778/31001188-94b6d76c-a514-11e7-8d06-de2185f5db88.png)

全部加载进了来了，为了以后做第三方登录认证，我搞了github图标进来，怎么操作，页面往下拉，找到github的logo，不要说不认识哦。

![image](https://user-images.githubusercontent.com/6111778/31001263-172ae580-a515-11e7-8669-156a5be34cd4.png)

最上面选择它，把图标移到最顶层

然后切换到选中按钮，把需要全部勾上，那个打印机就不需要了。

![image](https://user-images.githubusercontent.com/6111778/31001446-45ad2c14-a516-11e7-8c21-add76f2beafb.png)

一共选了127个图标。

接下来就要选择生成的格式了，左边是生成svg和png，向下兼容，不支持svg的就用png代替，右边的是生成字体文件的
![image](https://user-images.githubusercontent.com/6111778/31001472-895bdfb4-a516-11e7-832b-a8b52b095379.png)

它们各有不同，有优势也有劣势，字体有字体局限，只能使用text相关的属性，svg改变样式就麻烦了，自己掂量吧。这里选字体。

点击右边，两边点击进去都是一样的，都是字体相关的属性修改，比如命名，这个是class使用的。

![image](https://user-images.githubusercontent.com/6111778/31001533-14e853aa-a517-11e7-9132-e338b5084447.png)

这里拿github图标来举例：

点击`Get Code` 就可以在弹窗里面看到怎么使用字体图标了。

![image](https://user-images.githubusercontent.com/6111778/31001606-bd947a4c-a517-11e7-8429-0409b28f6454.png)

如果觉得这些class的命名，你都看的爽，就直接下一步了，`Download`按钮下载了。它会给你一个对应的压缩包。

打开压缩包：

![image](https://user-images.githubusercontent.com/6111778/31001670-272914c2-a518-11e7-8066-710651fa8bfe.png)


```
style.css  生成好的css 不要我去改一行代码 **注意** 去看一下里面，如果某个字体图标`color`属性，最好去掉，不然会影响显示。保持一致。
selection.json 一个map映射，没多大价值
Read Me.txt   说明文件
demo.html    演示文件 可以直接打开看，就知道对应图标是哪个class
fonts    生成的四种font文件
demo-files  演示依赖
```

我们需要`style.css`和`fonts`即可，把他放入我们项目里面，怕文件冲突，我把`style.css`改成`icon.css`。

## 结语：
我们选用它，而不选用阿里妈妈字体图标库，我不知道阿里妈妈字体图标库现在有木有更改，我用的时候，如果给新项目添加一个图标特别麻烦，只从有人给我介绍了`icomoon`，我就一直用它，工具选自己顺手的，才能提高效率。







