## 安装Homebrew
[Homebrew官网](https://brew.sh/index_zh-cn.html)

## 安装MongoDB

[MongoDB官网教程](https://docs.mongodb.com/getting-started/shell/tutorial/install-mongodb-on-os-x/)

``` java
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





```
mkdir -p
参数P代表parents，表示递归创建目录。
列如：
如果要创建目录A并创建目录A的子目录B，没有用-p的情况下是mkdir 2次
如果用-p 可以直接创建2个目录 mkdir -p 目录A/子目录B就可以。
```


## 视频

视频中是window8系统的安装, 不适合 Mac.

#### Mac下安装MongoDB 

* [Mac下使用brew安装mongodb](http://hcysun.me/2015/11/21/Mac下使用brew安装mongodb/)

* [mac下mongodb的安装和使用(使用终端操作)](http://blog.csdn.net/qq_34629352/article/details/78166482)

> 注意: 在Mac下安装MongoDB, 需要先安装Home-brew. 

官网：https://www.mongodb.com/

手册：https://docs.mongodb.org/manual/