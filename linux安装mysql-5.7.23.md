1.在mysql官网下载mysql-5.7.23.tar.gz，上传到linux服务器的任意路径，比如/opt下，解压
2.重命名
```shell
mv /opt/mysql-5.7.23-xxx /opt/mysql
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
/opt/mysql/bin/mysqld --initialize --user=mysql --basedir=/opt/mysql --datadir=/opt/mysql-data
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
[mysql]
default-character-set=utf8
```
7.修改root用户localhost权限以及设置密码
```shell
/opt/mysql/bin/mysqld_safe --user=mysql --skip-grant-tables --skip-networking &
/opt/mysql/bin/
```