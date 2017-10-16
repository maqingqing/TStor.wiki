## 文档5：通过yum缓存安装包，离线安装手册

### CentOS6.5(64位)操作系统yum缓存安装包安装glusterfs：

先启用yum缓存，要配置yum保留已下载的文件而不是删除，设置/etc/yum.conf中的keepcache选项为1(其之前默认选项为0,为0是让缓存一直为空，为1是在安装或者升级后,可以在目录 /var/cache/yum 下就会有下载的 rpm 包。)，这样证明打开了缓存。打开缓存之后，每个yum缓存操作都可能从仓库下载软件包数据，要保证缓存包含了软件包数据，否则缓存不能成功。

通过解压glusterfs-3.7.11.tar.gz文件得到glusterfs-3.7.11文件，进入glusterfs-3.7.11文件之后可通过./configure命令来进行调试，可出现缺少相应安装包的提示。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/01.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/02.png)

然后可通过cp命令把这些需要的软件包数据复制到系统缓存目录中，yum下载软件包的默认下载目录由cachdir指定，即：/var/cache/yum/x86_64/6/base/packages/。在packages文件里面会看到所需要的安装包，这些安装包都是在连网情况下下载下来的。断开网络可通过“su -c 'yum -C list 软件包名'”或“yum –C list 软件包名”命令从主机系统本地进行搜索是否有缓存的软件包，也可以通过” yum -y软件包名“ 这个命令直接安装。这里缓存的包分别是：gcc、gcc-c++、automake、flex、bison、sqlite-devel、openssl-devel、libxml2-devel。这里还有一个epel的源包也要顺便复制到/var/cache/yum/x86_64/6/目录下。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/03.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/04.png)

这里还有一个名为liburcu-bp软件包需要注意，因为在离线安装gluster在执行./configure调试命令的时候会提示找不到liburcu-bp这个软件包。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/05.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/06.png)

此时可通过事先下载的userspace-rcu软件包进行安装，进入userspace-rcu文件夹，用./bootstrap命令运行调出config文件。再通过./configure命令进行调试，最后通过make -j和make install命令进行编译下载安装了。
之后可能会遇到在使用./configure进行调试gluster的时候还是会提示找不到liburcu-bp软件包，这样的话可以通过往/etc/profile/文件的最后添加
“export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig/:$PKG_CONFIG_PATH”指定安装路径的命令可解决问题。再通过reboot命令重启一下系统使其生效。这些步骤完成以后再进入glusterfs-3.7.11文件里面进行./configure调试运行，这时提示没有错误信息。接着通过make -j && make install来进行glusterfs的编译安装。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu5/07.png)

最后通过service glusterd start命令就可成功开启glusterd服务，输入gluster命令可进行测试一下，提示可以正常进入gluster命令了，输入exit可正常退出gluster命令行模式。这样证明glusterfs通过yum离线缓存安装包安装成功。

注：清除缓存目录(/var/cache/yum)下的软件包，使用命令：

          yum clean package