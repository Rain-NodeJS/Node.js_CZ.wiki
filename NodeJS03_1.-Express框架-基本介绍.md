* Express 入门 
  * 安装
  * 简单应用

* Express 路由 
	* 	路由路径可以是字符串, 字符串模式或者正则表达式
	*  路由句柄可以为请求处理提供多个回调函数, 其行为**类似中间件**
	*  涉及的API: request.params, response.send()
	*  http://www.expressjs.com.cn/starter/basic-routing.html
	*  http://www.expressjs.com.cn/guide/routing.html
* Express 静态文件
	* http://www.expressjs.com.cn/starter/static-files.html	

* Express 模板引擎
	* http://www.expressjs.com.cn/guide/using-template-engines.html

> 注意: 可以通过官网文档学习以上内容, 挺详细的.

***

## 视频简介

Express框架是后台的Node框架，所以和jQuery、zepto、yui、bootstrap都不一个东西。
Express在后台的受欢迎的程度，和jQuery一样，就是企业的事实上的标准。




● 原生Node开发，会发现有很多问题。比如：

*  呈递静态页面很不方便，需要处理每个HTTP请求，还要考虑304问题
* 	路由处理代码不直观清晰，需要写很多正则表达式和字符串函数
* 	不能集中精力写业务，要考虑很多其他的东西

我们自己可以把第一天的作业，就是那个静态文件服务给封装成为模块。封装的越多，就自己做出了类似Express的东西。

● EXPRESS的哲学是在你的想法和服务器之间充当薄薄的一层。这并不意味着他不够健壮，或者没有足够的有用特性，而是尽量少干预你，让你充分表达自己的思想，同时提供一些有用的东西。

英语官网：http://expressjs.com/
中文官网：http://www.expressjs.com.cn/

***


整体感知，Express框架。

安装Express框架，就是使用npm的命令。

```
npm init (一定要先创建package.json文件, 测试时手动创建的文件 --save的时候并没有自动添加依赖项)
npm install --save express
```

--save参数，表示自动修改package.json文件，自动添加依赖项。


***

Express有着经验的路由能力, 正则提取数据能力足够一般工作使用;

路由能力：

```javascript

var express = require("express");

var app = express();

app.get("/",function(req,res){
    res.send("你好");
});

app.get("/haha",function(req,res){
    res.send("这是haha页面，哈哈哈哈哈哈");
});

app.get(/^\/student\/([\d]{10})$/,function(req,res){
    res.send("学生信息，学号" + req.params[0]);
});

app.get("/teacher/:gonghao",function(req,res){
    res.send("老师信息，工号" + req.params.gonghao);
});

app.listen(3000);

```




Express中静态文件处理很简单.

静态文件伺服能力：

```js
app.use(express.static("./public"));
```


Express与模板引擎的配合, 直观清晰.

模板引擎：