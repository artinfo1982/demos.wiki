# **gtest简介**
gtest是google开发的一套C++单元测试框架，可以跨平台运行。   
gtest的能力绝不仅仅局限于C++单元测试，其实它是一个完备的测试框架，基于gtest，可以完成包括性能、可靠性等多种复杂测试。
# **gtest编译&安装**
可以在gtest的github上下载其最新版本：   
https://github.com/google/googletest/releases   
将源码包上传到linux上，解压后进入googletest文件夹，执行以下命令，生成gtest-all.o文件：   
g++ -isystem ./include -I./ -pthread -c src/gtest-all.cc   
执行以下命令，生成libgtest.a文件：   
ar -rv libgtest.a gtest-all.o
这样，生成的静态库libgtest.a和googletest的include文件夹，就成为我们后续使用时，编译依赖的库文件
