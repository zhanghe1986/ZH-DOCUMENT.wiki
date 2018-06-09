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
  export JAVA_HOME JRE_HOME CLASS_PATH PATH
  配置生效命令：source /etc/profile


### 配置zookeeper集群并运行
1. 下载zookeeper（建议选择3.4.5版本压缩文件）https://www.apache.org/dyn/closer.cgi/zookeeper/

2. 配置zookeeper集群
* 三台服务器分别下载并解压zookeeper
* vi /etc/profile 添加配置如下
  ZOOKEEPER_HOME=/opt/module/zookeeper/zookeeper-3.4.5
  PATH=$PATH:$ZOOKEEPER_HOME/bin
  export JAVA_HOME JRE_HOME ZOOKEEPER_HOME CLASS_PATH PATH
  > source /etc/profile
* zookeeper-3.4.5/conf目录下zoo_sample.cfg名称改成zoo.cfg
* 配置zoo.cfg文件
  clientPort=2181
  dataDir=/opt/module/zookeeper/zookeeper-3.4.5/tmp/zookeeper/data
  dataLogDir=/opt/module/zookeeper/zookeeper-3.4.5/tmp/zookeeper/logs
  syncLimit=5
  initLimit=10
  tickTime=2000
  autopurge.snapRetainCount=3 
  autopurge.purgeInterval=1
  server.1=192.168.245.128:28881:38881
  server.2=192.168.245.129:28881:38881
  server.3=192.168.245.130:28881:38881
* zookeeper-3.4.5\tmp\zookeeper\data(没有这个路径就自己新建)下创建myid文件(dataDir路径下)
  > echo 1 > myid   （第一服务器标识：1；第二服务器标识：2；依次标识）

3. zookeeper-3.4.5\bin目录下启动zookeeper
  > ./zkServer.sh start

4. 分别查看三个节点的状态，可以看到一个leader和两个follower，说明zookeeper安装成功（zookeeper-3.4.5\bin目录下）
  > ./zkServer.sh status

5. 分别停止三个节点上的zookeeper（zookeeper-3.4.5\bin目录下）
  > ./zkServer.sh stop

6. 注意点：
* Zookeeper的安装目录(解压目录)是绝对不能包含汉字
* cmd执行jps查看服务，QuorumPeerMain就是zookeeper服务主类

### 配置hadoop集群
1. 网址（http://mirrors.hust.edu.cn/apache/hadoop/common/）下载hadoop(建议2.8.4)

2. 配置hadoop集群
* 三台服务器分别下载并解压hadoop
* vi /etc/profile 添加配置如下
  HADOOP_HOME=/opt/module/hadoop/hadoop-2.8.4
  PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
  export JAVA_HOME JRE_HOME ZOOKEEPER_HOME HADOOP_HOME CLASS_PATH PATH
  > source /etc/profile
* 创建几个文件夹，如下：
  mkdir /opt/modules/hadoop/data/hdfs/nn
  mkdir /opt/modules/hadoop/data/hdfs/dn
  mkdir /opt/modules/hadoop/data/hdfs/snn
  mkdir /opt/modules/hadoop/data/yarn/nm

  cp mapred-site.xml.template mapred-site.xml
* 配置hadoop-env.sh、mapred-env.sh、yarn-env.sh文件，分别添加JAVA_HOME参数，如下：
  export JAVA_HOME=/usr/local/java/jdk1.7.0_80
* 配置core-site.xml，如下：
<configuration>
   <!-- 指定hdfs的nameservice为ns -->
   <property>
      <name>fs.defaultFS</name>
      <value>hdfs://ns</value>   
   </property>
   <!--指定hadoop数据临时存放目录--> 
   <property> 
      <name>hadoop.tmp.dir</name> 
      <value>/opt/module/hadoop/data/tmp</value> 
   </property> 
   <property> 
      <name>io.file.buffer.size</name> 
      <value>4096</value> 
   </property> 
   <!--指定zookeeper地址--> 
   <property> 
      <name>ha.zookeeper.quorum</name> 
      <value>master:2181,node1:2181,node2:2181</value> 
   </property> 
</configuration>
* 配置hdfs-site.xml，如下：
<configuration>
   <!--指定hdfs的nameservice为ns，需要和core-site.xml中的保持一致 -->      
    <property>      
        <name>dfs.nameservices</name>      
        <value>ns</value>      
    </property>    
    <!-- ns下面有两个NameNode，分别是nn1，nn2 -->  
    <property>  
       <name>dfs.ha.namenodes.ns</name>  
       <value>nn1</value>  
    </property>  
    <!-- nn1的RPC通信地址 -->  
    <property>  
       <name>dfs.namenode.rpc-address.ns.nn1</name>  
       <value>master:9000</value>  
    </property>  
    <!-- nn1的http通信地址 -->  
    <property>  
        <name>dfs.namenode.http-address.ns.nn1</name>  
        <value>master:50070</value>  
    </property>   
    <!-- 指定NameNode的元数据在JournalNode上的存放位置 -->  
    <property>  
         <name>dfs.namenode.shared.edits.dir</name>  
         <value>qjournal://master:8485;node1:8485;node2:8485/ns</value>  
    </property>  
    <!-- 指定JournalNode在本地磁盘存放数据的位置 -->  
    <property>  
          <name>dfs.journalnode.edits.dir</name>  
          <value>/opt/module/hadoop/data/journal</value>  
    </property>  
    <!-- 开启NameNode故障时自动切换 -->  
    <property>  
          <name>dfs.ha.automatic-failover.enabled</name>  
          <value>true</value>  
    </property>  
    <!-- 配置失败自动切换实现方式 -->  
    <property>  
            <name>dfs.client.failover.proxy.provider.ns</name>  
            <value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value>  
    </property>  
    <!-- 配置隔离机制 -->  
    <property>  
             <name>dfs.ha.fencing.methods</name>  
             <value>sshfence</value>  
    </property>  
    <!-- 使用隔离机制时需要ssh免登陆 -->  
    <property>  
            <name>dfs.ha.fencing.ssh.private-key-files</name>  
            <value>/root/.ssh/id_rsa</value>  
    </property>  
                                
    <property>      
        <name>dfs.namenode.name.dir</name>      
        <value>file:/opt/module/hadoop/data/hdfs/name</value>      
    </property>      
      
    <property>      
        <name>dfs.datanode.data.dir</name>      
        <value>file:/opt/module/hadoop/data/hdfs/data</value>      
    </property>      
      
    <property>      
       <name>dfs.replication</name>      
       <value>2</value>      
    </property>   
</configuration>
* 配置mapred-site.xml，如下：
<configuration>
   <property>
      <name>mapreduce.framework.name</name>
      <value>yarn</value>
   </property>
</configuration>
* 配置yarn-site.xml，如下：
<configuration>
   <!-- 指定ResourceManager的地址-->
   <property>
      <name>yarn.resourcemanager.hostname</name>
      <value>node2</value>
   </property>
   <!-- 指定reducer获取数据的方式-->
   <property>
      <name>yarn.nodemanager.aux-services</name>
      <value>mapreduce_shuffle</value>
   </property>
</configuration>
* namenode节点格式化HDFS命令，如下：
在bin目录下输入：> hdfs namenode -format
* 启动DataNode、NameNode、SecondaryNameNode、ResourceManager和NodeManager命令，如下：
进入sbin目录下输入：
hadoop-daemon.sh --hostnames 10.0.2.15 start datanode
hadoop-daemon.sh --hostnames 10.0.2.15 start namenode
hadoop-daemon.sh --hostnames 10.0.2.15 start secondarynamenode
yarn-daemon.sh --hostnames 10.0.2.15 start resourcemanager
yarn-daemon.sh --hostnames 10.0.2.15 start nodemanager
hadoop-daemon.sh start journalnode