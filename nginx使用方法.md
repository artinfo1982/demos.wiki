# **nginx的编译安装**
nginx编译时，依赖zlib、pcre、openssl（如果需要支持HTTPS的话），可以分别下载上述软件包和nginx一起交叉编译，也可以预先编译好上述软件再编译nginx。   
下载nginx源代码后，解压，修改源代码路径/auto/cc/gcc文件，将下面这行注释：   
```text
# debug
#CFLAGS="$CFLAGS -g"
```
预先编译好