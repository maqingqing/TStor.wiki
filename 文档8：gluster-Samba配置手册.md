# 文档8：gluster Samba配置手册

## gluster中的Samba环境配置：

### 1、samba配置：

进入/etc/samba/目录下，编辑smb.conf文件，添加如下代码段：

在[global]的security = user下添加map to guest = bad user。
[test]

	comment = test for glusterfs samba

	path = /usr/samba

	writeable=yes

 	browseable=yes

 	read only=no

	guest ok=yes

	printable = no

	public = yes

### 2、目录权限设置：

	chmod –R 777 /usr/samba/

### 3、测试配置文件：

配置完成后输入testparm测试配置文件/etc/samba/smb.conf是否正确，显示提示信息Loaded services file OK”信息，则表明Samba服务器的配置文件完全正确。

### 4、防火墙规则：

打开防火墙配置：

    firewall-cmd --zone=public --add-service=samba  --permanent

    firewall-cmd --permanent --add-port=24007/tcp

    firewall-cmd --permanent --add-port=137/udp

    firewall-cmd --permanent --add-port=138/udp

    firewall-cmd --permanent --add-port=139/tcp

    firewall-cmd –permanent –reload

selinux设置：

永久方法(需要重启服务器)：

修改/etc/selinux/config文件中设置SELINUX=1或者SELINUX=disabled ，然后重启服务器。

临时方法(设置系统参数):

使用命令setenforce 0

注：

setenforce 1 设置SELinux 成为enforcing模式

setenforce 0 设置SELinux 成为permissive模式

### 5、启动与samba服务器相关服务：

    systemctl start smb

    systemctl start nmb

两个核心进程：

smbd:负责建立对话，验证用户，提供文件支持和打印机共享服务。

nmbd：负责实现网络浏览。

### 6、使用共享：

在windows环境下的浏览器中输入samba服务器的IP地址：例：\\192.168.0.107 ，然后通过输入密码即可进入看到glusterfs下配置的samba服务器的共享目录文件。

## Samba添加用户访问：

### 1、配置Samba文件：

登录根账户，在提示符下输入vim /etc/samba/smb.conf(这是smb服务器配置目录)，添加如下代码段：

在[global]的security = user下添加map to guest = bad user。
[private]

        comment = private for samba

        path = /usr/samba/private

        valid users = user1

        browseable = yes

        public = no

        writable = yes

        printable = no

### 2、添加用户：

保存退出回到根提示符下用useradd +用户名命令新建用户。

(useradd user1)

### 3、设置用户名密码：

接下来是关键的一步，把用户添加到samba服务器里，命令是

    smbpasswd -a +用户名(smbpasswd -a user1)。

输入两次密码，记得两次输入的密码包括大小写都得一样，每次输完按回车，密码创建成功。

### 4、重启samba服务器相关服务：

    systemctl restart smb

    systemctl restart nmb

### 5、打开共享目录：

在windows系统下打开网络，在输入框输入\\后面加IP地址	(\\192.168.0.107)就能看到user1下文件了。	