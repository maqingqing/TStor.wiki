## 文档4：CentOS二进制安装gluster

### 在CentOS6.5(64位)环境下通过二进制安装gluster

因为下面这些rpm包相互有依赖性，所以要按照从1到9的先后顺序安装，特殊情况下顺序可能不太一样。可通过rpm -ivh命令安装：
   
    1、glusterfs-libs-3.7.11-2.el6.x86_64.rpm

    2、glusterfs-3.7.11-2.el6.x86_64.rpm

    3、glusterfs-client-xlators-3.7.11-2.el6.x86_64.rpm

    4、glusterfs-cli-3.7.11-2.el6.x86_64.rpm

    5、glusterfs-api-3.7.11-2.el6.x86_64.rpm

    6、glusterfs-fuse-3.7.11-2.el6.x86_64.rpm

    7、pyxattr-0.5.0-1.el6.x86_64.rpm

    8、userspace-rcu-0.7.7-1..el6.x86_64.rpm

    9、glusterfs-server-3.7.11-2.el6.x86_64.rpm

### 在CentOS6.8(64位)环境下通过二进制安装gluster

通过rpm -ivh命令安装：

    1、glusterfs-libs-3.7.11-2.el6.x86_64.rpm

    2、glusterfs-3.7.11-2.el6.x86_64.rpm

    3、glusterfs-client-xlators-3.7.11-2.el6.x86_64.rpm

    4、glusterfs-cli-3.7.11-2.el6.x86_64.rpm

    5、glusterfs-api-3.7.11-2.el6.x86_64.rpm

    6、glusterfs-fuse-3.7.11-2.el6.x86_64.rpm

    7、pyxattr-0.5.0-1.el6.x86_64.rpm

    8、userspace-rcu-0.7.7-1..el6.x86_64.rpm

    9、glusterfs-server-3.7.11-2.el6.x86_64.rpm

CentOS6操作系统版本通过在安装完以上安装包后通过service glusterd start进行glusterd服务开启。

### 在CentOS7.2(64位)环境下通过二进制安装gluster

通过rpm –ivh命令安装，这些rpm包安装顺序依次为：

    1、glusterfs-libs-3.7.11-2.el7.x86_64.rpm

    2、glusterfs-3.7.11-2.el7.x86_64.rpm

    3、glusterfs-client-xlators-3.7.11-2.el7.x86_64.rpm

    4、glusterfs-cli-3.7.11-2.el7.x86_64.rpm

    5、glusterfs-api-3.7.11-2.el7.x86_64.rpm

    6、glusterfs-fuse-3.7.11-2.el7.x86_64.rpm

    7、pyxattr-0.5.1-5.el7.x86_64.rpm

    8、userspace-rcu-0.7.16-1.el7.x86_64.rpm

    9、psmisc-22.20-11.el7.x86_64.rpm

    10、glusterfs-server-3.7.11-2.el7.x86_64.rpm

安装完以上安装包后用命令systemctl start glusterd.service进行开启glusterd服务测试，开启成功后再用命令systemctl status glusterd.service进行glusterd服务状态查看，显示Active: active (running)则表明服务开启成功。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu4/01.png)

### 安装tstor-glusterfs软件包顺序如下：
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

		nfs-ganesha-gluster-2.3.3-1.el7.x86_64

		glusterfs-ganesha-1alpha-0.0.el7.centos.x86_64.rpm

	安装完成后启动glusterd：

	       systemctl restart glusterd