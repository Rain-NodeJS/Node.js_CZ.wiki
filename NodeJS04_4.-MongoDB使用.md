[MongoDB官网教程](https://docs.mongodb.com/manual/mongo/#exit-the-shell)

## 运行MongoDB

> 开启终端(A终端), 运行命令
```js
Rain-Pro:Desktop rain$ mongod --dbpath ./db
```

## 进入MongoDB数据库操作界面
> 另开启一个终端(B终端), 运行命令

> 注意: 要保持MongoDB进程一直开启(A终端中的进程不能关闭).

```js
Rain-Pro:~ rain$ mongo
```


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

#### 显示正在使用的数据库 `db`
```js  
> db   显示正在使用的数据库
test   test 是默认使用的数据库
```

#### 显示可用数据库列表 `show dbs`

```js
> show dbs
admin  0.000GB
local  0.000GB
> 

```

#### 切换(或新建)数据库  `use 数据库名称`

> 如果 use 一个不存在的数据库就是创建一个新的数据库

```
> use rainDB  创建新的数据库 rainDB
switched to db rainDB
> show dbs 此时是不会显示新创建的数据库 rainDB, 因为集合中没有文档, 所以并没有真正创建
admin  0.000GB
local  0.000GB
```

#### 查看(新建)数据库中的集合

```js
> db
> rainDB
> db.student.insertOne({'name': 'xiaoming', 'age': 12, 'sex': 'nan'});   // student是新集合名称, 创建的同时, 在集合中新建文档. 
{
	"acknowledged" : true,
	"insertedId" : ObjectId("59e74b161886090fb97ebbff")
}

```
> `db.collection.insert()`   在集合中创建一个新的文档(其实相当于在数据库的表中创建新的一行数据)

> `db.collection.insertOne()`  在集合中插入一个新的文档.

#### 查看集合中的文档 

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
> 

```

#### 整体

```js

> show dbs      // 显示所有可用的数据库
admin  0.000GB
local  0.000GB
test   0.000GB
> use student   // 创建并切换到 student数据库
switched to db student
> show dbs      // 显示当前所用可用的数据库, 发现并没有student数据库, 因为student数据库中还没有创建任何数据
admin  0.000GB
local  0.000GB
test   0.000GB
> db            // 显示当前数据库 是 student 数据库
student
> db.university.insert({name: 'Tom', age: 21, sex: 'man'})   // 在 student 的数据库 中创建一个新的集合, 集合名称是university, 并
                                                                在集合中创建一个新文档(文档就是JSON数据)
WriteResult({ "nInserted" : 1 })
> db.university.find()   // 查询 university 集合中的文档
{ "_id" : ObjectId("59e7fed40990d13d855aa05e"), "name" : "Tom", "age" : 21, "sex" : "man" }
> show dbs      // 此时, student数据库在当前可用数据库的列表中.    
admin    0.000GB
local    0.000GB
student  0.000GB
test     0.000GB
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





















