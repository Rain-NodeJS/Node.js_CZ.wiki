
## res.render(view [, locals] [, callback])
### 参数
#### view: 
视图路径

> 需要在应用中进行如下设置才能让 Express 渲染模板文件：
> * views, 放模板文件的目录，比如： app.set('views', './views') 
> * 默认目录名称就是views
> * view engine, 模板引擎，比如： app.set('view engine', 'jade')


#### locals(可选): 
其属性定义视图的局部变量。
#### callback(可选): 如果提供的话，
该方法返回可能的错误和呈现的字符串，但不执行自动响应。当出现错误时，该方法将调用内部的下一个（错误)

```js

// 发送编译完成的模板到客户端
res.render('index');

// 如果指定了回调函数, 那么必须显示的发送模板字符串到客户端
res.render('index', function(err, html) {
  res.send(html);
});

// 发送一个本地变量到客户端
res.render('user', { name: 'Tobi' }, function(err, html) {
  // ...
});

```



## res.send([body])
发送HTTP响应

> res.send()只能用一次, 和res.end()一样, 但是res.send()可以自动设置响应头, 而res.end()不可以.

####body 参数可以是 Buffer, String, Object, Array

```js
res.send(new Buffer('whoop'));
res.send({ some: 'json' });
res.send('<p>some html</p>');
res.status(404).send('Sorry, we cannot find that!');
res.status(500).send({ error: 'something blew up' });
```

> 此方法对简单的非流响应执行许多有用的任务, 例如:
> 提供HTTP响应头的  Content-Length 字段
> 提供HTTP响应头
> 提供HTTP缓存策略
> 等等

#### Buffer
当参数是一个Buffer对象，该方法设置Content-Type响应头字段`application/octet-stream`，除非先前定义如下图所示：

```js
res.set('Content-Type', 'text/html');
res.send(new Buffer('<p>some html</p>'));

```

#### String 
当参数是一个String时, 该方法设置Content-Type响应头字段`text/html`

```js res.send('<p>some html</p>');```

#### Array or Object
当参数是一个Array 或 Object 时, Express用JSON表示响应。响应头中就不存在Content-Type类型了.

```js
res.send({ user: 'tobi' });
res.send([1,2,3]);
```




***

## 视频

大多数情况下，渲染内容用`res.render()`，将会根据views中的模板文件进行渲染。如果不想使用views文件夹，想自己设置文件夹名字，那么
```js 
app.set("views","aaaa");
```

>  如果想写一个快速测试页，当然可以使用res.send()。这个函数将根据内容，自动帮我们设置了Content-Type头部和200状态码。send()只能用一次，和end一样。和end不一样在哪里？能够自动设置MIME类型。

>  如果想使用不同的状态码，可以：
```js	
res.status(404).send('Sorry, we cannot find that!');
```

> 如果想使用不同的Content-Type，可以：
```js	
res.set('Content-Type', 'text/html');
```
