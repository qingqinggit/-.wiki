安装mongoDB
1.下载地址http://www.mongodb.org/downloads，注意这里要按照自己的系统下载，我的系统是64位 win8.1，所以下载的是64位的msi文件；

2.下载完成后双击安装，安装过程都是下一步点到尾，最后结束安装；

3.这时候MongoDB server已经安装到你的系统中了，默认会在c盘的program files文件夹下，在该文件夹下找到MongoDB文件夹，进去进入到bin 目 录

4创建数据文件存放路径，在磁盘中随便创建一个文件夹用来存放MongoDB的数据文件如下所示（我是在D盘中创建 的）：
mkdir data\db

这时在我的D盘先创建了一个data文件夹里面有一个db文件夹用来存放MongoDB的数据文件。

5.指定数据存放路径

在命令行下，进入到刚才的bin目录下，

C:cd Program Files\MongoDB\Server\3.0\bin

具体路径依自己安装的路径为主，使用该目录下的mongod.exe来注册数据存放目录

mongod.exe --dbpath d:\data

这里的dbpath就是自己创建的数据存放目录，这时候命令行中出现一大堆文字代表注册成功


理论上，这个时候就已经算是mongoDB 安装配置完毕了，可以在命令行中使用刚才bin路径下的mongod.exe去启动它，

C:\Program Files\MongoDB\Server\3.0\bin\mongod.exe

6.成功：



访问localhost：27017 ，

It looks like you are trying to access MongoDB over HTTP on the native driver port.

启动成功

mongoDB 可视化工具

下载地址：https://robomongo.org/download

链接地址

https://www.cnblogs.com/liuyanpeng/p/7735698.html

http://www.cnblogs.com/myzhibie/p/4445577.html
