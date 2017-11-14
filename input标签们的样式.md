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

* image 用图片作为提交按钮会一起发送点击在图片上的x和y坐标，这样可以与服务器端图片地图结合使用，如果图片有name属性，也会随坐标发送
(第一次知道这回事，没试过)

***
参考链接

[23种type类型的input](https://www.cnblogs.com/xiaohuochai/p/5179909.html)

[伪元素表单控件默认样式重置与自定义大全](http://www.zhangxinxu.com/wordpress/2013/06/%E4%BC%AA%E5%85%83%E7%B4%A0-%E8%A1%A8%E5%8D%95%E6%A0%B7%E5%BC%8F-pseudo-elements-style-form-controls/)

[type=file的样式美化](http://www.haorooms.com/post/css_input_uploadmh)

[js模拟低版本checkbox样式](https://www.w3cways.com/1635.html)