# 前言
简书消息提醒使用的是[jquery-noty](https://github.com/needim/noty)这个jquery插件，但是它并不能直接支持Angular，我们有2种方式，一种是用组件来封装，继续使用这个插件，一种是整体重写，使用Angular的方式，虽然造轮子很痛苦，但是可以让你快速熟悉Agular核心知识。也是一个快速上手Angular的途径之一。
简书使用的是这个[https://cdn.bootcss.com/jquery-noty/2.4.1/packaged/jquery.noty.packaged.js](https://cdn.bootcss.com/jquery-noty/2.4.1/packaged/jquery.noty.packaged.js)文件。总共源码也不到2千行，它里面分3大块，核心代码，显示位置配置，显示主题配置。