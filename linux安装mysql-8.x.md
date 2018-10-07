1.在mysql官网下载最新的mysql 8.x版本（例如mysql-8.0.12-linux-glibc2.12-x86_64.tar.xz），上传到linux服务器的任意路径，比如/opt下，解压（先xz -d xx.tar.xz，再tar -xvf xx.tar）
2.重命名
```shell
mv /opt/mysql-8.0.12-xxx /opt/mysql
```
3.创建数据目录
```shell
mkdir /opt/mysql-data
```
4.创建mysql组、用户
```shell
groupadd mysql
useradd -r -s /sbin/nologin -g mysql mysql -d /opt/mysql
chown -R mysql.mysql /opt/mysql
chown -R mysql.mysql /opt/mysql-data
```
5.初始化mysql
```shell
/opt/mysql/bin/mysqld --lower-case-table-names=1 --initialize --user=mysql --basedir=/opt/mysql --datadir=/opt/mysql-data
```
6.编辑/etc/my.cnf
```text
[mysqld]
port=3306
user=mysql
basedir=/opt/mysql
datadir=/opt/mysql-data
tmpdir=/tmp
socket=/tmp/mysql.sock
lower_case_table_names=1
character-set-server=utf8
log-error=/opt/mysql-data/log/mysqld.log
symbolic-links=0
pid-file=/opt/mysql-data/pid/mysqld.pid
skip-log-bin
table_open_cache=1024
thread_cache_size=128
bulk_insert_buffer_size=32M
[mysql]
default-character-set=utf8
```
7.创建两个目录
```shell
mkdir /opt/mysql-data/log
mkdir /opt/mysql-data/pid
touch /opt/mysql-data/log/mysqld.log
chown -R mysql.mysql /opt/mysql-data/log
chown -R mysql.mysql /opt/mysql-data/pid
```
8.修改root用户localhost权限以及设置密码
```shell
/opt/mysql/bin/mysqld_safe --user=mysql --skip-grant-tables --skip-networking &
/opt/mysql/bin/mysql -u root
mysql> use mysql;
mysql> update user set host = '%' where user = 'root';
mysql> flush privileges;
mysql> alter user 'root'@'%' identified by 'Huawei@123';
mysql> flush privileges;
mysql> quit
```
9.杀掉mysqld_safe进程
10.后台启动mysqld
```shell
nohup /opt/mysql/bin/mysqld > /dev/null &
```
11.创建用户、表空间、赋权限
```shell
/opt/mysql/bin/mysql -u root -p
mysql> create user 'cd'@'%' identified with mysql_native_password by 'huawei';
mysql> create database if not exists cddb default charset utf8 collate utf8_general_ci;
mysql> grant all privileges on `cddb`.* to 'cd'@'%' with grant option;
mysql> flush privileges;
mysql> quit
```
12.放大针对同一个IP在一段时间内连接错误的最大次数限制
如果程序在短时间内不断重连，达到最大次数限制后，就会报如下的错误：
Host 'xx.xx.xx.xx' is blocked because of many connection errors; unblock with 'mysqladmin flush-hosts'
【解决方案】
使用root登录mysql
```text
mysql> set global max_connect_errors=10000;
mysql> flush privileges;
mysql> quit
```