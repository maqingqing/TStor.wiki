# 文档12：Tstor安装注意事项

## 1、infiniband网卡驱动安装：

通过解压MLNX_OFED_LINUX-4.0-1.0.1.0-rhel7.3-x86_64.tgz安装包，得到MLNX_OFED_LINUX-4.0-1.0.1.0-rhel7.3-x86_64文件，进入该文件后，执行./mlnxofedinstall命令后会有下图中的错误，接着在./mlnxofedinstall
后面加上- -skip-distro-check，还是有下图中错误，按照提示又在后面加上了- -add-kernel-support。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/01.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/02.png)

执行./mlnxofedinstall --skip-distro-check --add-kernel-support后提示Run:yum install python-devel。此处在联网的情况下通过yum –y install python-devel命令下载安装即可。

下载安装完成python-devel后再执行
./mlnxofedinstall --skip-distro-check --add-kernel-support命令，

如下图所示：

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/03.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/04.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/05.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/06.png)

最后执行systemctl opensmd start命令即可开启子网管理器：

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu12/07.png)

## 2、安装glusterfs：

glusterfs软件包顺序如下:

注：安装前要先卸载服务器上自带的通用glusterfs软件包。

    rpm -ivh lib* --force

    rpm -ivh python* --force

    rpm -ivh ruby* --force

    rpm -ivh corosync* --force

    psmisc-22.20-11.el7.x86_64.rpm

    resource-agents-3.9.5-82.el7.x86_64.rpm

    perl-TimeDate-2.30-2.el7.noarch.rpm

    rpm -ivh pacemaker* --force
		
    dbench-4.0-10.el7.x86_64.rpm

    pcs-0.9.152-10.el7.centos.x86_64.rpm

    sqlite-devel-3.7.17-8.el7.x86_64.rpm

    userspace-rcu-0.7.16-1.el7.x86_64.rpm
		
    glusterfs-1alpha-0.0.el7.centos.src.rpm

    glusterfs-libs-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-cli-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-client-xlators-1alpha-0.0.el7.centos.x86_64.rpm

    python-gluster-1alpha-0.0.el7.centos.noarch.rpm

    glusterfs-extra-xlators-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-debuginfo-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-api-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-fuse-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-rdma-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-server-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-geo-replication-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-devel-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-regression-tests-1alpha-0.0.el7.centos.x86_64.rpm

    glusterfs-resource-agents-1alpha-0.0.el7.centos.noarch.rpm

    nfs-ganesha-2.3.3-1.el7.x86_64.rpm

    nfs-ganesha-gluster-2.3.3-1.el7.x86_64.rpm

    glusterfs-ganesha-1alpha-0.0.el7.centos.x86_64.rpm

## 3、防火墙：

关16台服务器的防火墙：

for  i  in `seq –w 00 15`;do ssh root@tstore$i “systemctl stop firewalld”;done;

## 4、volume：

### 创建volume:

创建一个四组32+16的disperse的逻辑卷，利用create.sh和creat.sh文件进行操作，执行creat.sh即可。

注：create.sh和creat.sh要放在同一目录下。

### 清空操作：

每台服务器上/disk/disk1/目录下必须为空，不为空时使用如下命令进行清空操作：

    for i in `seq 0 11`;do rm –rf /disk/disk$i/*; done;

    for i in `seq 0 11`;do rm –rf /disk/disk$i/.glusterfs /disk/disk$i/.trashcan /disk/disk$i/*;done;

    ls –al:显示所有文件(包括隐藏文件)

### gluster相关操作：

重启glusterd:

    for i in `seq -w 00 15`;do ssh tstore$i”service glusterd restart”;done;

查看16台机器的volume状态：

    for  i  in `seq –w 00 15`;do ssh root@tstore$i “gluster volume status”;done;

查看每台机器上的磁盘状态：

    ls /dev/disk/by-id / |grep ata

    ls /dev/disk/by-id/ | grep ata | tail –n 12


把mount.sh文件拷贝到服务器，执行./mount.sh，进行磁盘的格式化与挂载操作。

查看/var/lib/glusterd/vols文件下是否为空:

     ls –al:显示所有文件(包括隐藏文件)

删除/var/lib/glusterd/peers文件下的peer信息:

    rm –rf /var/lib/glusterd/peers/*

## Tstor网站部署：

### 替换及修改配置文件：

用nginx.conf文件替换/etc/nginx/nginx.conf文件。

systemctl start nginx开启服务。

在/root/glfs-web/app目录下找到config.py和log.py文件进行替换。

把smb.config.bak文件放到/etc/samba目录。

在/root/glfs-web/app/ 目录下找到config.py和log.py这两个文件，并替换。

在/root/app/config.py文件中将CONFIG_LOCAL_HOST参数改为本地ip或者主机名称。

## 打开网站：

输入IP和端口(5000)即可打开Tstor网站。

## 网站运行前提:

知道集群中的节点信息(pool list)，可以使用snmp获取每个节点的磁盘信息。