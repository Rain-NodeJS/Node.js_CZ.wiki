* 中间件定义
	* **中间件（Middleware）** 是一个函数，它可以访问请求对象（request object (req)）, 响应对象（response object (res)）, 和 web 应用中处于请求-响应循环流程中的中间件，一般被命名为 next 的变量。
* 中间件的功能
	* 执行任何代码。
	* 修改请求和响应对象。
	* 终结请求-响应循环。
	* 调用堆栈中的下一个中间件。
* Express 应用可使用如下几种中间件：
	*	应用级中间件
	*	路由级中间件
	*	错误处理中间件
	*	内置中间件
	*	第三方中间件
 
* 应用级中间件
	*  应用级中间件绑定到 app 对象 使用 app.use() 和 app.METHOD()
* 路由级中间件
	*  路由级中间件绑定的对象为 express.Router()。 `var router = express.Router();`
	*  路由级使用 router.use() 或 router.VERB() 加载。

* 错误处理中间件
	* 使用 4 个参数: (err, req, res, next)。
	* 错误处理中间件有 4 个参数，定义错误处理中间件时_必须使用这 4 个参数_。即使不需要 next 对象，也必须在签名中声明它，否则中间件会被识别为一个常规中间件，不能处理错误。 

* 内置中间件
	* 从 4.x 版本开始，, Express 已经不再依赖 Connect 了。
	* _**除了 express.static, Express 以前内置的中间件现在已经全部单独作为模块安装使用了**_。请参考 中间件列表。 
	* _express.static_ 是 Express **唯一内置**的中间件。它基于 serve-static，负责在 Express 应用中提托管静态资源。

* 第三方中间件
	* 通过使用第三方中间件从而为 Express 应用增加更多功能。
	*  安装所需功能的 node 模块，并在应用中加载，可以在应用级加载，也可以在路由级加载。 	
		






***

## 视频

如果我的的get、post回调函数中，没有next参数，那么就匹配上第一个路由，就不会往下匹配了。
如果想往下匹配的话，那么需要写next()

```js
app.get("/",function(req,res,next){
    console.log("1");
    next();
});

app.get("/",function(req,res){
    console.log("2");
});
```


下面两个路由，感觉没有关系, 但是实际上冲突了，因为admin可以当做用户名 login可以当做id ：
```js
app.get("/:username/:id",function(req,res){
    console.log("1");
    res.send("用户信息" + req.params.username);
});

app.get("/admin/login",function(req,res){
    console.log("2");
    res.send("管理员登录");
});
```

**解决方法1**：交换位置。 也就是说，express中所有的路由（中间件）的顺序至关重要。
匹配上第一个，就不会往下匹配了。 具体的往上写，抽象的往下写。

```js
app.get("/admin/login",function(req,res){
    console.log("2");
    res.send("管理员登录");
});

app.get("/:username/:id",function(req,res){
    console.log("1");
    res.send("用户信息" + req.params.username);
});
```

**解决方法2： **

```js

app.get("/:username/:id",function(req,res,next){
    var username = req.params.username;
    //检索数据库，如果username不存在，那么next()
    if(检索数据库){
        console.log("1");
        res.send("用户信息");
    }else{
        next();
    }
});

app.get("/admin/login",function(req,res){
    console.log("2");
    res.send("管理员登录");
});
```

> 总结: 路由get、post这些东西，就是中间件，中间件讲究顺序，匹配上第一个之后，就不会往后匹配了。next函数才能够继续往后匹配。


***

app.use()也是一个中间件(个人理解: 从官网的中间件定义文档看, 似乎app.use不是中间件)。与get、post不同的是，他的网址不是精确匹配的。而是能够有小文件夹拓展的。
比如网址：  http://127.0.0.1:3000/admin/aa/bb/cc/dd

```js
app.use("/admin",function(req,res){ 
    res.write(req.originalUrl + "\n");   //    /admin/aa/bb/cc/dd
    res.write(req.baseUrl + "\n");  //   /admin
    res.write(req.path + "\n");   //    /aa/bb/cc/dd
    res.end("你好");
});
```

如果写一个/

```js
//当你不写路径的时候，实际上就相当于"/"，就是所有网址
app.use(function(req,res,next){
    console.log(new Date());
    next();
});
```

> app.use()就给了我们增加一些特定功能的便利场所。
实际上app.use()的东西，基本上都从第三方能得到。


> 大多数情况下，渲染内容用`res.render()`，将会根据views中的模板文件进行渲染。如果不想使用views文件夹，想自己设置文件夹名字，那么
```js app.set("views","aaaa");```

>  如果想写一个快速测试页，当然可以使用res.send()。这个函数将根据内容，自动帮我们设置了Content-Type头部和200状态码。send()只能用一次，和end一样。和end不一样在哪里？能够自动设置MIME类型。

>  如果想使用不同的状态码，可以：
```js	res.status(404).send('Sorry, we cannot find that!');```

> 如果想使用不同的Content-Type，可以：
```js	res.set('Content-Type', 'text/html');```



















































