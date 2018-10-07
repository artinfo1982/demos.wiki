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
```