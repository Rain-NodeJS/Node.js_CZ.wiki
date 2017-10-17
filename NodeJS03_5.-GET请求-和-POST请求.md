## GET请求
直接使用`req.query`获取路径携带的参数, 并且返回的是JSON对象.


## POST请求
使用`req.body`获取PSOT请求传递的键值对数据.
但是前提需要使用第三方`body-parsing`中间件(或者其他第三方中间件)解析

```js
app.use(bodyParser.urlencoded({extended: false})); // 解析请求头中类型为 application/x-www-form-urlencoded
app.post('/', function (req, res) {
  res.send(req.body);
})

```


### bodyParser.urlencoded([options])
#### options
	可选选项参数, 可以包含以下任何键:
##### extended
默认值为ture, 但是已经过时
官网解释???: 

The extended option allows to choose between parsing the URL-encoded data with the querystring library (when false) or the qs library (when true). The "extended" syntax allows for rich objects and arrays to be encoded into the URL-encoded format, allowing for a JSON-like experience with URL-encoded. For more information, please see the qs library.
Defaults to true, but using the default has been deprecated. Please research into the difference between qs and querystring and choose the appropriate setting.

##### 其他选项参数	


***



## 视频

**GET请求**的参数在URL中，在原生Node中，需要使用url模块来识别参数字符串。在Express中，不需要使用url模块了。可以直接使用`req.query`对象。

**POST请求**在express中不能直接获得，必须使用`body-parser`模块。使用后，将可以用`req.body`得到参数。但是如果表单中含有文件上传，那么还是需要使用`formidable`模块。


Node中全是回调函数，所以我们自己封装的函数，里面如果有异步的方法，比如I/O，那么就要用回调函数的方法封装。

错误：

```js
res.reder("index",{
	"name" : student.getDetailById(234234).name
});

```

正确

```js

student.getDetailByXueHao(234234,function(detail){
	res.render("index",{
		"name" : detail.name
	})
});
```

