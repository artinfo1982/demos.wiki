## 简介
gflags是google的开源命令行参数解析器，glog是google的开源日志系统。   
在实际项目中，二者一般结合使用。
## 安装
1. 源码编译gflags和glog
```shell
git clone https://github.com/gflags/gflags
# 进入gflags文件夹
cmake .
make -j 8
sudo make install
git clone https://github.com/google/glog
sudo apt install autoconf automake libtool
# 进入glog文件夹
./autogen.sh
./configure
make -j 8
sudo make install
# 安装完，默认头文件会在/usr/local/include下，lib文件在/usr/local/lib下
```
2. ubuntu下安装glog和gflags
```shell
sudo apt install libgflags-dev libgoogle-glog-dev
```