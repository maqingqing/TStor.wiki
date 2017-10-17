# 文档7：gluster快照操作手册	

## gluster中的LVM操作：

### 1、建立物理卷：

    #pvcreate  /dev/sdb

    提示物理卷创建成功：Physical volume "/dev/sdb" successfully created

### 2、为物理卷划分卷组并指定卷组名：

    #vgcreate  VolGroup  /dev/sdb 

    提示创建操作成功：Volume group "VolGroup" successfully created

### 3、查看一下VG空闲：

    #vgs
    VG   #PV #LV #SN  Attr   VSize  	VFree
    VolGroup   1   1   0  wz--n- 	446.64g 56.02g

### 4、划分LV：

由第3步显示出的结果可看出还有56.02G的磁盘空闲空间，方可建立一个40G的lv，lv名称为lvpool，操作如下：

    #lvcreate  -L  40G  -T  VolGroup/lvpool

    或：lvcreate -L 40G -n lvpool VolGroup

提示逻辑卷创建成功：Logical volume "lvpool" created

接下来开始为逻辑卷划分4个lv，每个lv为10G，操作如下：

    #lvcreate  -V  10G  -T  VolGroup/lvpool  -n  lv1

    #lvcreate  -V  10G  -T  VolGroup/lvpool  -n  lv2

    #lvcreate  -V  10G  -T  VolGroup/lvpool  -n  lv3

    #lvcreate  -V  10G  -T  VolGroup/lvpool  -n  lv4

### 5、查看逻辑卷和卷组信息：

#lvs  /dev/VolGroup/lvpool  &&  lvs  /dev/VolGroup/lv{1..4}

LV   VG   Attr   LSize Pool Origin    Data%

Meta%  Move Log Cpy%Sync Convert

lvpool VolGroup twi-aotz--  40.00g       0.00   0.52

 LV    	VG    Attr    LSize    Pool   Origin 

Data%  Meta%  Move Log Cpy%Sync Convert

    lv1  VolGroup Vwi-a-tz--   10.00g  lvpool        			0.00

    lv2  VolGroup Vwi-a-tz--   10.00g  lvpool       			0.00

    lv3  VolGroup Vwi-a-tz--   10.00g  lvpool        			0.00

    lv4  VolGroup Vwi-a-tz--   10.00g  lvpool        			0.00

### 6、格式化LV:

    #mkfs.xfs  /dev/VolGroup/lv1

    #mkfs.xfs  /dev/VolGroup/lv2

    #mkfs.xfs  /dev/VolGroup/lv3

    #mkfs.xfs  /dev/VolGroup/lv4

CentOS6操作系统版本上若没有xfs系统格式，要进行xfs安装：

    rpm  -ivh  xfsprogs-3.1.1-19.el6.x86_64.rpm

    rpm  -ivh  xfsdump-3.0.4-4.el6_6.1.x86_64.rpm 

### 7、创建LV的挂载目录：

    #mkdir  /mnt/vol1 

    #mkdir  /mnt/vol2 

    #mkdir  /mnt/vol3 

    #mkdir  /mnt/vol4

### 8、为LV进行挂载：

    #mount /dev/VolGroup/lv1   /mnt/vol1 

    #mount /dev/VolGroup/lv2   /mnt/vol2 

    #mount /dev/VolGroup/lv3   /mnt/vol3

    #mount /dev/VolGroup/lv4   /mnt/vol4

在/etc/fstab文件下可添加开机自动挂载：

    /dev/VolGroup/lv1  /mnt/vol1  xfs	 defaults 1 2

    /dev/VolGroup/lv2  /mnt/vol2  xfs	 defaults 1 2

    /dev/VolGroup/lv3  /mnt/vol3  xfs	 defaults 1 2

    /dev/VolGroup/lv4  /mnt/vol4  xfs	 defaults 1 2

### 9、连接peer:

连接peer前提要配置好网络连接和防火墙规则。

CentOS7.2操作系统网络配置：

1、四个主机依次添加相应网络IP和主机名：

    vim /etc/hosts:

    192.168.0.107		pc1

    192.168.0.108		pc2

    192.168.0.105		pc3

    192.168.0.102		pc4

2、四台主机通过Infiniband连接进行网络配置：

在/etc/sysconfig/network-scripts/下创建ifcfg-ib0文件:

    vim ifcfg-ib0:

    DEVICE=ib0

    ONBOOT=yes

    BOOTPROTO=static

    IPADDR=192.168.0.107

    NETMASK=255.255.255.0

    GATEWAY=192.168.0.1

    NM_CONTROLLED=no

CentOS7.2操作系统防火墙规则配置：

    firewall-cmd --permanent --add-port=24007/tcp

3、重启网络：

    systemctl restart network或service network restart

4、建立peer连接：

    gluster peer probe pc2

    gluster peer probe pc3

    gluster peer probe pc4

### 10、查看peer信息：

    gluster peer info

### 11、在LVM上创建gluster volume：

    gluster  volume  create  distributed  192.168.1.{100,101,102,103}:/mnt/vol1 force

### 12、启动名为distributed的volume:

    gluster volume start distributed

## Snapshot快照实现：

### 13、创建distributed类型的snapshot：

gluster  snapshot  create  snap1  distributed

格式：

    gluster snapshot create <snapname> <volname>  [no-timestamp] [description<description>]  [force]

快照创造时，默认会在用户给定的名称后加上时间戳，可以通过设置[no-timestamp]这个选项不添加以后缀时间戳的命名方式。
注:在创建快照时，快照描述不能超出1024个字符。如果在创建snapshot时没有通过[no-timestamp]命令进行不添加时间戳命令设置(no-timestamp)的话，则操作结果显示带有时间戳的快照名，例：snap-1_GMT-2016.10.18-19-52.12

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/01.png)

创建snapshot成功后，distributed类型的volume Brick挂载点会变。见下图：

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/02.png)

### 14、列出所有的可用快照：

    gluster  snapshot  list  [volname]

volname参数，将列出对应的快照,无该参数将列出所有的快照。

列出包括所有volume：gluster  volume  list 

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/03.png)

### 15、激活snapshot:

    gluster  snapshot  activate   snap1

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/04.png)

### 16、克隆快照：

    gluster  snapshot  clone  snap1-1  snap1

注：克隆快照时，被克隆的快照要处于激活状态。克隆成功的复本和快照共享后端的存储空间，不会额外占用磁盘空间。删除克隆的快照可直接执行gluster volume delete snap1-1命令进行删除，不必先进行停止snap1-1。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/05.png)

### 17、恢复快照：

    gluster  snapshot  restore   snap1

注：在volume离线时，快照才能被恢复。一旦快照被成功恢复后，会被该快照从快照列表中删除。使用gluster  volume  stop  distributed使volume离线即可。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/06.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/07.png)

### 18、查询快照信息：

    gluster  snapshot  info  [(snapname |  volume <volume>)] 

（1）使用snapname参数，会查询对应快照的名称、UUID以及创建时间等信息。

（2）使用volume参数将查询出该volume的所有快照的信息。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/08.png)

### 19、查询快照状态：

    gluster  snapshot  status  [(snapname |  volume <volume>)]

（1）使用snapname参数，会查询对应快照的snapshotbrick path、volume group(LVMdetails)、snapshot bricks状态、bricks的PID、使用空间等信息。

（2）使用volume参数，将查询出该volume的所有快照的状态信息。

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/09.png)

![](https://github.com/maqingqing/TStor/blob/master/documents/img/docu7/10.png)

### 20、激活快照：

    gluster  snapshot  activate  <snapname>

默认情况下，在创建就会激活快照。

### 21、去掉激活快照：

    gluster  snapshot  deactivate  <snapname>

### 22、删除快照：

    gluster  snapshot  delete    (all |<snapname>| volume <volname>)

（1）all参数，GlusterFS系统中所有的快照将被删除。

（2）snapname参数，删除对应name的快照。

（3）volname参数，删除该volume所有的快照。

### 23、snapshot挂载访问数据：

首先要挂载卷：

    mount –t glusterfs localhost:/distributed /mnt/distributed

然后可通过以下两种方式访问数据：

1、mount  -t glusterfs localhost:/snaps/snap1/distributed  /mnt/snapshot

无提示则表示挂载成功。

2、gluster volume set distributed features.uss  enable

提示volume set:success则表示配置成功。

注：通过这种方式访问数据时，比如创建了2个snapshot，若删除其中任何一个Snapshot，则通过ls就访问不了/mnt/distributed/下的.snap这个隐藏文件。提示：ls:cannot open directory .:Transport endpoint is not commected。
这时若停留在.snaps目录下直接ls还是会有错误提示：ls: cannot open directory .:Stale file handle，此时cd ..到上个目录再进入则可以访问。

3、更改.snap路径：

    gluster volume set distributed features.snapshot-directory .history

### 24、配置快照：
    gluster  snapshot config  [volname]([snap-max-hard-limit \] |[snap-max-soft-limit ]) | ([auto-delete<enable|disable>]) | ([activate-on-create <enable|disable>])：
该命令用来显示或设置快照的配置项。

（1）不带参数时，将显示所有卷的快照配置。

（2）volname参数显示该卷对应的快照配置。

（3）snap-max-hard-limit参数为具体配置项时，会对快照这项配置进行覆盖式赋值。

（4）snap-max-soft-limit参数为全局配置，设置卷对应最大快照的个数。

（5）auto-delete参数为全局配置，该项被设置为enable时，当创建新快照，将会删除时间最久远的旧快照。

该项被设置为disabled时，若卷的快照个数已经达到soft-limit上限时，再成功创建新快照，会提示用户；若卷的快照个数达到hard-limit时，将无法创建新快照。

（6）activate-on-create参数，默认值为disabled。若设置为enable，创建快照后就激活该快照。



