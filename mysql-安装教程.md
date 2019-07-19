1菜鸟教程安装
https://www.runoob.com/mysql/mysql-install.html

2安装好后先改下密码
首先在cmd中输入mysql -uroot -p，之后输入旧的密码打开mysql命令行
之后输入set password for 用户名@localhost = password('新密码'); 来设置新的密码。

3在控制台打开sql 连接，net start mysql

4使用sqlyog 连接后报错
SQLyog连接数据库报错plugin caching_sha2_password could not be loaded

打开cmd：mysql -uroot -p 

进入mysql依次执行下面语句

ALTER USER 'root'@'localhost' IDENTIFIED BY 'password' PASSWORD EXPIRE NEVER; #修改加密规则 

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'; #更新一下用户的密码 

FLUSH PRIVILEGES; #刷新权限

alter user 'root'@'localhost' identified by 'xzx123456';#重置密码，xzx123456就是变更后的密码，自己的密码自己更改下哦
