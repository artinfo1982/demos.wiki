# **nginx的编译安装（不添加任何第三方模块）**
nginx编译时，依赖zlib、pcre、openssl（如果需要支持HTTPS的话），可以分别下载上述软件包和nginx一起交叉编译，也可以预先编译好上述软件再编译nginx。   
下载nginx源代码后，解压，修改源代码路径/auto/cc/gcc文件，将下面这行注释（将debug日志关闭）：   
```text
# debug
#CFLAGS="$CFLAGS -g"
```
nginx的编译步骤，都是./configrue XXX && make && make install，其中XXX表示配置参数，根据不同的选择会不同。   
已经安装zlib、pcre、openssl的系统，configure后的参数如下：   
```text
./configure --prefix=/opt/nginx --sbin-path=/opt/nginx/bin --conf-path=/opt/nginx/conf --error-log-path=/opt/nginx/log --pid-path=/opt/nginx/pid --lock-path=/opt/nginx/lock --with-http_ssl_module --without-mail_pop3_module --without-mail_imap_module --without-mail_smtp_module --with-pcre
```
没有安装过zlib、pcre、openssl的系统，configure后的参数如下（需要分别指出zlib、pcre、openssl的源代码解压路径）：   
```text
./configure --prefix=/opt/nginx --sbin-path=/opt/nginx/bin --conf-path=/opt/nginx/conf --error-log-path=/opt/nginx/log --pid-path=/opt/nginx/pid --lock-path=/opt/nginx/lock --with-http_ssl_module --without-mail_pop3_module --without-mail_imap_module --without-mail_smtp_module --with-pcre=/pcrePath --with-zlib=/zlibPath --with-openssl=/opensslPath
```