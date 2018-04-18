- 关键字过滤方法：

此处想要过滤显示某种http请求，则可以写成：

如果只关心POST，则写成为：

http.host contains weixin

如果关心所有（POST和GET）请求，则可以写成：

http.request.uri contains "weixin"