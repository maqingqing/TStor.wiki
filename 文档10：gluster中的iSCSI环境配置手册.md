## 文档10：gluster中的iSCSI环境配置手册

### Glusterfs配置：

首先创建 glusterfs 的volume, 

比如创建一个distributed的volume，

用glusterfs native client 挂在到本地的一个目录，

即mount –t  glusterfs	pc1:/distributed	/mnt/vol1

### iscsi 服务端安装配置：

### 安装scsi-target-utils软件包：

    rpm –ivh perl-Config-General-2.61-1.el7.noarch

    rpm –ivh scsi-target-utils-1.0.55-4.el7.x86_64

### 设置tgtd开机启动：

systemctl start tgtd.service

	安装完成后开始配置：

	打开/etc/tgt/targets.conf文件，在里面添加如下代码：

		<target iqn.2017-01.com.pc1>
			<backing-store		/mnt/vol1>
			</backing-store>
		</target>

或：
    <target iqn.2017-01.com.pc1>
			backing-store		/mnt/vol1
		</target>

	配置完成后重启tgtd服务：systemctl restart tgtd

注：

iqn = iSCSI Qualified Name

iSCSI target的名称规则如下：

iqn.2017-02.dev.iscsi-target:iscsidisk

iqn.年份-月份.域名反写.设备识别

### 安装iscsi-initiator-utils软件包：

通过rpm -qa|grep iscsi-initiator-utils命令查出centos7.2操作系统已经安装iscsi-initiator软件包，所以不需要再次安装。

设置iscsid和iscsi开机启动：

	systemctl	 restart iscsid

	systemctl restart iscsi

查看目标主机的target名称：

输入命令：iscsiadm -m discovery -t sendtargets -p pc1

	得到：127.0.0.1:3260,1 iqn.2017-01.com.pc1

连接target：

iscsiadm -m node -T iqn.2017-01.com.pc1  -p  pc1:3260  --login

Logging in to [iface: default, target: iqn.2017-01.com.pc1, portal: 192.168.0.107,3260] 

(multiple)

Login to [iface: default, target: iqn.2017-01.com.pc1, portal: 192.168.0.107,3260] 

successful.

出现以上结果，表明glusterfs下的iscsi配置成功。

注：

-m discovery　　//侦测target

-t sendtargets　//通过iscsi协议

-p IP:port　　//指定target的IP和port，不写port的话，默认为3260。