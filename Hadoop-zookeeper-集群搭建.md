### 环境搭建（三台服务器为例）
### 192.168.245.128（master）
### 192.168.245.129（node1）
### 192.168.245.130（node2）

1. 分别修改三台服务器的主机名称（master主机为例）
> vi etc/sysconfig/network   （修改配置如下）
HOSTNAME=master

2. 分别修改三台服务器的主机名称与ip映射（master主机为例）三台服务器相同配置
> vi /etc/hosts   (添加配置如下)
192.168.245.128   master
192.168.245.129   node1
192.168.245.130   node2

3. 关闭防火墙
> service iptables stop

4. SSH安装配置
* 首先测试ssh是否安装
> rpm -qa | grep ssh
* 若返回的结果中包括SSH client和SSH server ,则不需要再安装
* 如果未安装，则安装
> sudo yum install openssh-clients
> sudo yum install openssh-server
* 如果已经安装，则直接进行如下操作
* 测试ssh是否可用，则输入
> ssh localhost
> exit
* 设置免密码登陆：
> cd ~/.ssh
> ssh-keygen -t rsa   # 通过ssh-keygen命令来生成密钥对在.ssh目录下（会有提示，回车即可）。
                      # 此命令执行后，会在~/.ssh目录下生成私钥id_rsa 和公钥id_rsa.pub
> cat id_rsa.pub >> authorized_keys   # 将id_rsa.pub中的公钥信息保存到authorized_keys中.
> chmod 600 ./authorized_keys     # 修改文件授权.
* cd .. 退回上一级后，再输入：
> ssh localhost   #便可以免密码登陆

5. JDK下载与配置
* 从oracle(http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html)下载jdk-7u80-linux-x64.tar.gz
* 解压jdk于/opt/module/jdk目录下（tar -zxvf jdk-7u80-linux-x64.tar.gz -C /opt/module/jdk）
* 配置环境变量：vi /etc/profile
  补充内容如下：
  JAVA_HOME=/opt/module/jdk/jdk1.7.0_80
  JRE_HOME=/opt/module/jdk/jdk1.7.0_80/jre
  CLASS_PATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib
  PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin
  HADOOP_HOME=/opt/modules/hadoop/hadoop-2.8.4
  PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
  export JAVA_HOME JRE_HOME HADOOP_HOME CLASS_PATH PATH
  配置生效命令：source /etc/profile

