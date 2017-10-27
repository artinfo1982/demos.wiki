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
# **gtest的基本用法**
gtest作为一款C++单元测试框架，最主要的当然是其C++单元测试的能力。下面举例说明。   
假设有这样一个被测类，CDemo，是一个最简单的数学运算器，其定义如下：   
```C++
class CDemo
{
        public:
                CDemo(int a, int b):
                        a_(a), b_(b) {}
                int add() {return a_ + b_;}
                int sub() {return a_ - b_;}
                int mul() {return a_ * b_;}
                int div() {return a_ / b_;}
        private:
                int a_;
                int b_;
};
```
说这个被测类简单，是因为在函数的实现十分简单，没有考虑任何异常，比如被除数为0，这也正是需要被测试的原因。   
简化起见，我们将被测类和测试类放在同一个文件中，比如test.cpp，其放在src文件夹下，将googletest中的include和libgtst.a拷贝至和src同级的位置，如下图的树状结构：   
$ tree   
.   
├── include   
│   └── gtest   
│       ├── gtest.h   
│       ├── gtest_pred_impl.h   
│       ├── gtest_prod.h   
│       ├── gtest-death-test.h   
│       ├── gtest-message.h   
│       ├── gtest-param-test.h   
│       ├── gtest-param-test.h.pump   
│       ├── gtest-printers.h   
│       ├── gtest-spi.h   
│       ├── gtest-test-part.h   
│       ├── gtest-typed-test.h   
│       └── internal   
│           ├── custom   
│           │   ├── gtest.h   
│           │   ├── gtest-port.h   
│           │   └── gtest-printers.h   
│           ├── gtest-death-test-internal.h   
│           ├── gtest-filepath.h   
│           ├── gtest-internal.h   
│           ├── gtest-linked_ptr.h   
│           ├── gtest-param-util.h   
│           ├── gtest-param-util-generated.h   
│           ├── gtest-param-util-generated.h.pump   
│           ├── gtest-port.h   
│           ├── gtest-port-arch.h   
│           ├── gtest-string.h   
│           ├── gtest-tuple.h   
│           ├── gtest-tuple.h.pump   
│           ├── gtest-type-util.h   
│           └── gtest-type-util.h.pump   
├── libgtest.a   
└── src   
    └── test.cpp   
未完待续