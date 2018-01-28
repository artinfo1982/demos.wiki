# **hadoop安装（单机版）**
在 http://hadoop.apache.org/releases.html 下载最新版的hadoop，下文以3.0.0为例。   
将下载的 hadoop-3.0.0.tar.gz 上传到Linux任意路径下（创建用户省略，根据需要自行处理），解压。   
修改 ~/hadoop-3.0.0/etc/hadoop/core-site.xml：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <!---->
                <value>hdfs://192.168.1.129:9000</value>
        </property>
</configuration>
```
修改 ~/hadoop-3.0.0/etc/hadoop/hdfs-site.xml：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>1</value>
        </property>
</configuration>
```
# **hadoop安装（集群）**
可以在gtest的github上下载其最新版本：  