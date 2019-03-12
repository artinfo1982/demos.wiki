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
## gflags的使用
1. 简单使用
```C++
#include <iostream>
#include <gflags/gflags.h>

// 定义参数变量的默认值，如果命令行不带任何参数，将使用默认值
DEFINE_string(host, "127.0.0.1", "host");
DEFINE_int32(port, 12306, "port");

int main()
{
  gflags::ParseCommandLineFlags(&argc, &argv, true);
  std::cout << "host: " << FLAGS_host << ", port: " << FLAGS_port << std::endl;
  return 0;
}
```
编译：
```shell
g++ test.cpp -o test -lgflags
```
运行：
```shell
# 不带参数(使用默认值)
./test
# 带参数(使用输入的参数值)
./test -host "1.1.1.1" -port 2222
# 一个横杠和两个横杠的效果一样
./test --host "1.1.1.1" --port 2222
```
DEFINE_XXX()的第三个参数是注释，内容不限，可以写多个""""""，例如：
```C++
DEFINE_string(host, "127.0.0.1", "host""aaa""bbb");
DEFINE_int32(port, 12306, "port""111""222");
```
可以像使用一般的变量一样，使用gflags定义的变量，例如：
```C++
FLAGS_port++;
std::cout << "new port: " << FLAGS_port << std::endl;
```

2. 支持的类型
```text
DEFINE_bool
DEFINE_int32
DEFINE_int64
DEFINE_uint64
DEFINE_double
DEFINE_string
```