* 一共23种
* 通用的有 10种；
* 默认宽高不同，padding 和边框；：focus不同；
  `padding: 0;
   border: 1px solid;`
* placeholder属性 样式的修改

  `::-前缀-placeholder `

* password 不同

ie下回默认增加眼睛。也只有第一次输入的时候才有；后面的就没了；

 使用伪元素去掉
 `::-ms-reveal { display: none; }`

 如何都有眼睛呢？
 
 要借助js来实现；具体的方式就是点击来切换type类型
 
* file类型的
样式差别非常大；ms 和webkit 提供修改；但最好的方式是使用lable标签模拟实现；


* checkbox/radio 样式也是差别很大；

仍然使用label模拟；

如何模拟我要写个专门的代码整理；



* button按钮  

 各个浏览器也是差别很大；包括padding /   box-sizing / border等；
 ie8-下box-sizing是content-box;其他是border-box
* image 用图片作为提交按钮会一起发送点击在图片上的x和y坐标，这样可以与服务器端图片地图结合使用，如果图片有name属性，也会随坐标发送

***
新增

* color  safari和IE不支持
*  _**tel  这个能直接呼出数字键盘**_

* email和url  safari没用;ie9-不支持；

* search  chrome下输入后有个叉叉；可以修改其样式；不过更好的是模拟或者干脆不用；

* number  ios下没用；仍然可以输入非数字；pc 版chrome 有上下箭头；

* **range**这个其实蛮有用的 [自定义滑块](http://blog.csdn.net/u013347241/article/details/51560290);移动上基本没问题；ie低版本就要模拟实现了；

* **日期类date** 一共6种；ie ff（旧）不支持；chrome 不支持datetime；

  webkit 内核支持一些样式控件修改；简单实用可以；但如果要通用性的话还是要模拟；

***
其他

textarea 、 select；

**progress**、keygen(没卵用)、_meter_


***
参考链接

[23种type类型的input](https://www.cnblogs.com/xiaohuochai/p/5179909.html)

[伪元素表单控件默认样式重置与自定义大全](http://www.zhangxinxu.com/wordpress/2013/06/%E4%BC%AA%E5%85%83%E7%B4%A0-%E8%A1%A8%E5%8D%95%E6%A0%B7%E5%BC%8F-pseudo-elements-style-form-controls/)

[type=file的样式美化](http://www.haorooms.com/post/css_input_uploadmh)

[js模拟低版本checkbox样式](https://www.w3cways.com/1635.html)