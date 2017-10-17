


## 视频

GET请求的参数在URL中，在原生Node中，需要使用url模块来识别参数字符串。在Express中，不需要使用url模块了。可以直接使用req.query对象。

POST请求在express中不能直接获得，必须使用body-parser模块。使用后，将可以用req.body得到参数。但是如果表单中含有文件上传，那么还是需要使用formidable模块。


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


