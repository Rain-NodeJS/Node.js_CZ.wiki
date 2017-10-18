[MongoDB官网教程](https://docs.mongodb.com/manual/mongo/#exit-the-shell)

## 使用数据库(进入数据库操作界面)

```js
Rain-Pro:~ rain$ mongo
```
> 注意: 要保持MongoDB进程一直开启. 就是 一定要保持，开机这个终端不能动了，不能关，不能ctrl+c。

运行命令之后: 

```js
Rain-Pro:~ rain$ mongo
MongoDB shell version v3.4.9
connecting to: mongodb://127.0.0.1:27017
MongoDB server version: 3.4.9
Server has startup warnings: 
2017-10-18T20:03:00.954+0800 I CONTROL  [initandlisten] 
2017-10-18T20:03:00.954+0800 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2017-10-18T20:03:00.954+0800 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2017-10-18T20:03:00.954+0800 I CONTROL  [initandlisten] 
2017-10-18T20:03:00.954+0800 I CONTROL  [initandlisten] 
2017-10-18T20:03:00.954+0800 I CONTROL  [initandlisten] ** WARNING: soft rlimits too low. Number of files is 256, should be at least 1000
> 
```

## MongoDB 常用命令

#### 显示正在使用的数据库中的集合 `db`
```js  
> db   显示正在使用的数据库
test   test 是默认使用的数据库
```

#### 显示可用数据库的集合列表 `show dbs`

```js
> show dbs
admin  0.000GB
local  0.000GB
> 

```

#### 在数据库中切换(或新建)的集合  `use 集合名称`

> 如果 use 一个不存在的集合就是创建一个新的集合

```
> use rainDB 在数据库中创建新的集合 rainDB
switched to db rainDB
> show dbs 此时是不会显示新创建的集合 rainDB, 因为集合中没有文档, 所以并没有真正创建
admin  0.000GB
local  0.000GB
```

```js
> use rainDB
switched to db rainDB
> db.rainDB.insertOne({x: 1})  // 向集合中插入文档
{
	"acknowledged" : true,
	"insertedId" : ObjectId("59e747fd1886090fb97ebbfd")
}
> show dbs   //此时才会显示rainDB
admin   0.000GB
local   0.000GB
rainDB  0.000GB
> 


```

> db.新集合名称 也可以创建集合

```js

> db.student.insertOne({'name': 'xiaoming', 'age': 12, 'sex': 'nan'});
{
	"acknowledged" : true,
	"insertedId" : ObjectId("59e74b161886090fb97ebbff")
}
> show dbs
admin    0.000GB
local    0.000GB
rainDB   0.000GB
student  0.000GB
> 


```

> 注意: 无论哪种新建集合的方式, 如果集合中没有文档, 那么这个集合就没有真正被创建.

>  在新创建集合之后需要新建或插入一个文档, 这样集合才能真正创建

> `db.collection.insert()`   在集合中创建一个新的文档(其实相当于在数据库的表中创建新的一行数据)

> `db.collection.insertOne()`  在集合中插入一个新的文档.


#### 查看数据库 

```js
> db.student.find()
{ "_id" : ObjectId("59e74b161886090fb97ebbff"), "name" : "xiaoming", "age" : 12, "sex" : "nan" }
```

#### 删除当前所在的数据库  `db.dropDatabase()`

```js
> show dbs
admin     0.000GB
local     0.000GB
rainDB    0.000GB
rainTest  0.000GB
student   0.000GB
> use rainTest
switched to db rainTest
> db
rainTest
> db.dropDatabase() 删除当前所在的数据库
{ "dropped" : "rainTest", "ok" : 1 }
> show dbs
admin    0.000GB
local    0.000GB
rainDB   0.000GB
student  0.000GB
> 

```


## 测试

```
> show dbs
admin    0.000GB
local    0.000GB
rainDB   0.000GB
student  0.000GB
> db.student.find()  // 现在是在test集合下,  查找不到student集合下的文档
> use student        // 转入student集合下
switched to db student
> db.student.find()  // 可以找到 student集合下的文档
{ "_id" : ObjectId("59e74b161886090fb97ebbff"), "name" : "xiaoming", "age" : 12, "sex" : "nan" }
{ "_id" : ObjectId("59e74d081886090fb97ebc00"), "x" : 1 }
{ "_id" : ObjectId("59e755f32e9ed5f153355f6e"), "name" : "Tom" }
> use test           // 再次切换到test集合下
switched to db test
> db.student.insert({num: '123'})  // 在student的集合里创建一个新的文档.
WriteResult({ "nInserted" : 1 })
> db.student.find()  // 只能找到在test集合里创建的文档 
{ "_id" : ObjectId("59e7568a6846aff972efe08e"), "num" : "123" }
> 
> use student        // 切换到student集合
switched to db student
> db.student.find()  // 找不到在test集合下 在student集合里创建的文档. 
{ "_id" : ObjectId("59e74b161886090fb97ebbff"), "name" : "xiaoming", "age" : 12, "sex" : "nan" }
{ "_id" : ObjectId("59e74d081886090fb97ebc00"), "x" : 1 }
{ "_id" : ObjectId("59e755f32e9ed5f153355f6e"), "name" : "Tom" }
> use test
switched to db test
> db.student.find()
{ "_id" : ObjectId("59e7568a6846aff972efe08e"), "num" : "123" }
> 


```




***


## 视频


> mongo   使用数据库

> mongod  开机

> mongoimport  导入数据



开机命令：
``

> `--dbpath`就是选择数据库文档所在的文件夹。

> 也就是说，mongoDB中，**真的有物理文件，对应一个个数据库**。U盘可以拷走。

一定要保持，开机这个终端不能动了，不能关，不能ctrl+c。 一旦这个终端有问题了，数据库就自动关闭了。

那么，运行环境就是mongo语法了。

列出所有数据库：
`show dbs `

使用某个数据库 `use 数据库名字`

如果想新建数据库，也是use。use一个不存在的，就是新建。

查看当前所在数据库 `db`
























