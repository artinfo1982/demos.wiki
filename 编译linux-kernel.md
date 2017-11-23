# **说明**
通过下载最新kernel源代码，手动设置编译选项，达到裁剪内核、去除不必要的模块和用不到的服务，减少linux kernel本身的系统资源消耗，增强kernel的稳定性和安全性的目的，使之可以在现网长久运行。

# **编译内核的一般步骤**
```text
1.下载最新版kernel，网址：https://www.kernel.org
2.将kernel源代码压缩包上传至目标服务器的/usr/src下
3.因为现在的kernel源代码都采取了tar.xz高压缩比的格式来压缩，需要系统安装了xz的相关包，运行tar -Jxvf linux-x.x.x.tar.xz -C /usr/src解压
4.进入解压后的linux-x.x.x目录，make mrproper（目的是清理之前环境的make残留）
5.make menuconfig（以菜单的方式提供手动选择编译选项），保存生成.config文件。具体菜单的详细解释见下文
6.make（编译内核，视机器CPU的性能，编译时间或长或短，一般在20-50分钟）
7.make modules_install（安装编译好的模块）
8.make install（安装编译好的内核镜像至/boot）
9.修改/boot/grub/menu.lst或者grub.conf，将新编译的内核所在的启动项调整成默认的
```

# **内核裁剪的一般原则**
```text
1.线上系统的linux一般是多核、大内存、千兆甚至万兆有线网卡、大容量硬盘，对于有线网络和磁盘的并发I/O性能要求很高，有较高的安全性的要求，对显卡、声卡等的要求很低甚至可以说没有。
2.编译用于线上系统的内核时，去除对声卡、显卡（保留字符界面）、无线、红外的支持。
3.根据线上系统对网络、文件系统的具体要求，决定选用只针对具体特定线上系统的网卡（例如Intel的某种型号）、文件系统（例如可以仅保留ext3+ext4组合，或者ext3+xfs组合）、CPU（具体某一种型号的CPU），决定是否保留对ipv6的支持，决定是否保留对NFS的支持以及是否需要增加对NFSv4的支持等。
4.关闭所有用于线上系统的内核的审计、profile、debug功能，在出厂前将内核调整到最优。
```

# **内核编译项详解**
以下内容会随着kernel具体版本的不同而不同，此处以在32位个人笔记本电脑上编译kernel 4.3.3为例，讲解一般需要改动哪些内核编译参数，在64位服务器上有个别编译参数略有不同。限于篇幅，仅列出修改项。

```text
1 General setup
Auditing support（不选，关闭内核审计）
Profiling support（不选，关闭内核profile）
Kprobes（不选，关闭内核probe）

2 Enable the block layer
Partition Types（子选项中仅保留以下几项必须的分区类型，其余的都不选）
Advanced partition selection
PC BIOS (MSDOS partition tables) support
BSD disklabel (FreeBSD partition tables) support
Minix subpartition support
Solaris (x86) partition table support
Unixware slices support
Sun partition tables support
EFI GUID Partition support
SYSV68 partition table support
Command line partition support

3 Processor type and features
Preemption Model (No Forced Preemption (Server))---选择server
如果你的CPU是Intel的，则去除本页所有非Intel的选项
kernel crash dumps（不选）

4 Power management and ACPI options
ACPI (Advanced Configuration and Power Interface) Support（不选）
CPU Frequency scaling（子选项中去除所有非Intel的选项，如果不是Intel处理器的话）

5 Networking support
CAN bus subsystem support（不选）
IrDA (infrared) subsystem support（不选）
Bluetooth subsystem support（不选）
Wireless（所有子选项不选）
WiMAX Wireless Broadband support（不选）
RF switch subsystem support（不选）
Plan 9 Resource Sharing Support (9P2000)（不选）
Networking options（子选项去除ipv6、nfs、802无线等用不到的项，根据需要可以添加一些新内核在网络层开发的新特性）

6 Device Drivers（根据实际情况，删除显卡、声卡、不涉及的网卡类型，用不到的硬件设备例如红外、射频、蓝牙、SD卡、固态盘等）
Misc devices（去除用不到的硬件型号）
IEEE 1394 (FireWire) support（不选）
Macintosh device drivers（不选）
Network device support（子选项中去除所有本机不涉及的网卡类型）
Input device support（去除游戏手柄、触摸屏等驱动，joy、games、Miscellaneous devices等）

7 Firmware Drivers（去除包含DELL的选项，如果你用的不是DELL服务器的话）

8 File systems（根据项目需要选择，此处假设仅需要ext3+ext4，其余的都删除）
Native language support（根据需要选择，此处假设仅保留对英语、汉语、UTF-8字符集的支持）

9 Kernel hacking（子选项都不选）

10 Security options（子选项都不选）

11 Virtualization（不选）
```