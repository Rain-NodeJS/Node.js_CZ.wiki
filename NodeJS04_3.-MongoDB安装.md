## 安装Homebrew
[Homebrew官网](https://brew.sh/index_zh-cn.html)

## 安装MongoDB

[MongoDB官网教程](https://docs.mongodb.com/getting-started/shell/tutorial/install-mongodb-on-os-x/)

> 使用Homebrew安装

```js
Rain-Pro:~ rain$ brew install mongodb
```

``` js
Rain-Pro:~ rain$ brew install mongodb 安装命令
==> Installing dependencies for mongodb: openssl
==> Installing mongodb dependency: openssl
==> Downloading https://homebrew.bintray.com/bottles/openssl-1.0.2l.sierra.bottl
######################################################################## 100.0%
==> Pouring openssl-1.0.2l.sierra.bottle.tar.gz
==> Caveats
A CA file has been bootstrapped using certificates from the SystemRoots
keychain. To add additional certificates (e.g. the certificates added in
the System keychain), place .pem files in
  /usr/local/etc/openssl/certs

and run
  /usr/local/opt/openssl/bin/c_rehash

This formula is keg-only, which means it was not symlinked into /usr/local,
because Apple has deprecated use of OpenSSL in favor of its own TLS and crypto libraries.

If you need to have this software first in your PATH run:
  echo 'export PATH="/usr/local/opt/openssl/bin:$PATH"' >> ~/.bash_profile

For compilers to find this software you may need to set:
    LDFLAGS:  -L/usr/local/opt/openssl/lib
    CPPFLAGS: -I/usr/local/opt/openssl/include

==> Summary
🍺  /usr/local/Cellar/openssl/1.0.2l: 1,709 files, 12.2MB
==> Installing mongodb
==> Downloading https://homebrew.bintray.com/bottles/mongodb-3.4.9.sierra.bottle
######################################################################## 100.0%
==> Pouring mongodb-3.4.9.sierra.bottle.tar.gz
==> Caveats
To have launchd start mongodb now and restart at login:
  brew services start mongodb
Or, if you don't want/need a background service you can just run:
  mongod --config /usr/local/etc/mongod.conf
==> Summary
🍺  /usr/local/Cellar/mongodb/3.4.9: 19 files, 284.9MB
Rain-Pro:~ rain$ 

```

> 如果已经安装过MongoDB, 使用命令更新 `brew upgrade mongodb`, 确保mongodb是最新版本.

```js
Rain-Pro:~ rain$ brew upgrade mongodb
Error: mongodb 3.4.9 already installed 因为安装的mongodb已经是最新版本了.
Rain-Pro:~ rain$ 

```

## 运行MongoDB

> 1. 创建默认目录(在系统的根目录下)

```js
Rain-Pro:Desktop rain$ sudo mkdir -p /data/db 
```

> 2. 更改目录权限
```
Rain-Pro:Desktop rain$ sudo chown -R `id -u` /data/db 
```

> 3. 运行MongoDB(使用默认的数据目录 /data/db)

```js
Rain-Pro:Desktop rain$ mongod
```

> 4. 找到存储mongod命令的目录, 运行mongod
存储mongod命令的目录是一个压缩包, 目前还不知道这种方法如何运行

> 5. **常用方法**: 指定一个数据目录, ./db是指定的数据目录路径, --dbpath 是mongodb的命令参数.
```js
Rain-Pro:Desktop rain$ mongod --dbpath ./db
```

> 数据目录就是存储数据库的地方.



整体运行: 
```js

Rain-Pro:Desktop rain$ sudo mkdir -p /data/db  1. 创建默认目录(在系统的根目录下)
Rain-Pro:Desktop rain$ sudo chown -R `id -u` /data/db  2. 更改目录权限
Rain-Pro:Desktop rain$ mongod  3. 运行MongoDB(使用默认的数据目录 /data/db)
2017-10-18T19:44:56.288+0800 I CONTROL  [initandlisten] MongoDB starting : pid=65615 port=27017 dbpath=/data/db 64-bit host=Rain-Pro.local
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] db version v3.4.9
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] git version: 876ebee8c7dd0e2d992f36a848ff4dc50ee6603e
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.2l  25 May 2017
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] allocator: system
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] modules: none
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] build environment:
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten]     distarch: x86_64
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten]     target_arch: x86_64
2017-10-18T19:44:56.289+0800 I CONTROL  [initandlisten] options: {}
2017-10-18T19:44:56.289+0800 I STORAGE  [initandlisten] wiredtiger_open config: create,cache_size=3584M,session_max=20000,eviction=(threads_min=4,threads_max=4),config_base=false,statistics=(fast),log=(enabled=true,archive=true,path=journal,compressor=snappy),file_manager=(close_idle_time=100000),checkpoint=(wait=60,log_size=2GB),statistics_log=(wait=0),
2017-10-18T19:44:56.669+0800 I CONTROL  [initandlisten] 
2017-10-18T19:44:56.669+0800 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2017-10-18T19:44:56.669+0800 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2017-10-18T19:44:56.669+0800 I CONTROL  [initandlisten] 
2017-10-18T19:44:56.669+0800 I CONTROL  [initandlisten] 
2017-10-18T19:44:56.669+0800 I CONTROL  [initandlisten] ** WARNING: soft rlimits too low. Number of files is 256, should be at least 1000
2017-10-18T19:44:56.809+0800 I FTDC     [initandlisten] Initializing full-time diagnostic data capture with directory '/data/db/diagnostic.data'
2017-10-18T19:44:56.932+0800 I INDEX    [initandlisten] build index on: admin.system.version properties: { v: 2, key: { version: 1 }, name: "incompatible_with_version_32", ns: "admin.system.version" }
2017-10-18T19:44:56.932+0800 I INDEX    [initandlisten] 	 building index using bulk method; build may temporarily use up to 500 megabytes of RAM
2017-10-18T19:44:56.946+0800 I INDEX    [initandlisten] build index done.  scanned 0 total records. 0 secs
2017-10-18T19:44:56.947+0800 I COMMAND  [initandlisten] setting featureCompatibilityVersion to 3.4
2017-10-18T19:44:56.947+0800 I NETWORK  [thread1] waiting for connections on port 27017  ***MongoDB的端口号是27107***

```




> mkdir -p 什么意思

参数P代表parents，表示递归创建目录。

列如：

如果要创建目录A并创建目录A的子目录B，没有用-p的情况下是mkdir 2次

如果用-p 可以直接创建2个目录 mkdir -p 目录A/子目录B就可以。

不写会报错
```
Rain-Pro:Desktop rain$ mkdir ./data/db
mkdir: ./data: No such file or directory
```


> ```chown -R `id -u` /data/db```  什么意思

> http://www.it1352.com/535712.html




***


## 视频

视频中是window8系统的安装, 不适合 Mac.

#### Mac下安装MongoDB 

* [Mac下使用brew安装mongodb](http://hcysun.me/2015/11/21/Mac下使用brew安装mongodb/)

* [mac下mongodb的安装和使用(使用终端操作)](http://blog.csdn.net/qq_34629352/article/details/78166482)

> 注意: 在Mac下安装MongoDB, 需要先安装Home-brew. 

官网：https://www.mongodb.com/

手册：https://docs.mongodb.org/manual/