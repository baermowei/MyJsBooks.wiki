# meta标签使用(目前只讨论对样式表现影响的属性)


* viewpoint的使用

<meta name="viewport" content="initial-scale=1, maximum-scale=3, minimum-scale=1, user-scalable=no">

ios10+ 会失效、解决的方式使用js监听缩放，微信下倒是没问题；


`document.addEventListener('touchmove', function(event) {`
    `event = event.originalEvent || event;`
    `if(event.scale > 1) {`
        `event.preventDefault();`
    `}`
`}, false);`

* 设置图标 link图标

设置各种link标签。兼容ie8- 和 ios所有设备大小；

 [link图标的所有设置](https://bitsofco.de/all-about-favicons-and-touch-icons/)



* 设置状态栏的背景色；只有ios有效// 不过目前已经不支持了；ios10亲测不支持了；

* 忽略将数字识别成电话/email等
之前在ios里面遇到过；安卓没有；
        
`<meta name="format-detection" content="telphone=no, email=no"/>`


* 关闭google翻译

`    <meta name="google" value="notranslate" />`


* 横屏竖屏
 目前只能真的某一个浏览器例如QQ，uc设置；没有通用的手段； 
 
一般也就是使用css结合js处理；

***
参考：

 [比较全的meta详解](http://www.cnblogs.com/libin-1/p/5979300.html)
 [常用meta标签](http://blog.csdn.net/qq_16559905/article/details/51182085)
 
[meta标签整理](http://www.qdfuns.com/notes/39982/5fd926f58508f2811c660e8e8a9e505b.html)


*** 

扩展思考：
 如何强制横屏或竖屏? 目前没有看到很好的解决方法；


[横屏竖屏的提示js](http://www.xuanfengge.com/move-pages-anyway-screen-tips.html)


[如何强制横屏](https://www.cnblogs.com/liuqiaoqin/p/6638062.html)


 
