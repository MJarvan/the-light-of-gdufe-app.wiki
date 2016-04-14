### Architecture

我们的移动app采用的是经典的mvc框架

|层次    |作用       |设计原则   |
|------|------------------------------------------|----------------------------|
|模型层(model)|封装了应用的一系列数据, 并定义了操作, 处理这些数据的逻辑和计算规则。|通过Notification,KVO对控制器进行反馈|
|视图层(view)|视图对象是一个应用中, 用户可以看到的对象. 视图对象知道如何绘制自己, 也能够响应用户的操作. 视图对象的主要目的之一是将应用模型对象中的数据显示出来, 并允许用户编辑该数据|视图通过不能直接操作模型层, 通过target-action, delegate, dataSource和控制器进行反馈|
|控制器层(controller)|控制器层是在视图层和若干个模型层的中间人|控制器层是在视图层和若干个模型层的中间人|

![MVC](http://img.blog.csdn.net/20140722141042126?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvdXh5aGVhdmVu/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

### 代码结构
