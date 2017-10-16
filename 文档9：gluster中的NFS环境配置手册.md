## 文档9：gluster中的NFS环境配置手册

1、通过service glusterd start命令把glusterd服务启动。

2、通过service nfs stop命令把系统自带的NFS服务关掉，这样做是为了避免与Gluster-NFS服务端口产生冲突。

3、通过gluster volume create test 192.168.56.{104,102}:/home/brick/ force 命令建立一个名为test的逻辑卷，创建成功会提示volume create:test:success:please start the volume to access data。

注：pc1 IP:192.168.0.104		pc2 IP:192.168.0.102

4、根据上面创建卷成功的提示，可通过service volue start test命令把test逻辑卷启动。

5、通过gluster volume set test nfs.disable off命令把nfs.disable参数设置成off。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu9/01.png)

6、通过gluster volume get test all查看nfs.disable参数是否为off。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu9/02.png)

7、CentOS7.2下防火墙规则：

分别使用如下命令进行配置：

    firewall-cmd --zone=public --add-service=rpc-bind --permanent

    firewall-cmd --zone=public --add-service=nfs --permanent

    firewall-cmd --permanent --add-port=24007/tcp

    firewall-cmd --permanent --add-port=38465/tcp

    firewall-cmd --permanent --add-port=38465/udp

    firewall-cmd –permanent –reload

8、使用以上命令进行配置完之后，通过命令systemctl restart firewalld.service把防火墙进行重启。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu9/03.png)

9、在pc2机器上通过mount -t nfs  pc1:/test /mnt/nfs/

把test逻辑卷挂载到/mnt/nfs/目录下。

10、通过mount挂载命令或者是df -Th命令可以查看到gluster-nfs挂载是否成功。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu9/04.png)