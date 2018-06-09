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

3. 运行zookeeper
* zookeeper-3.4.5\bin目录下启动zookeeper
  > ./zkServer.sh start
* 分别查看三个节点的状态，可以看到一个leader和两个follower，说明zookeeper安装成功（zookeeper-3.4.5\bin目录下）
  > ./zkServer.sh status
* 分别停止三个节点上的zookeeper（zookeeper-3.4.5\bin目录下）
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
  mkdir /opt/modules/hadoop/data/hdfs/data
  mkdir /opt/modules/hadoop/data/hdfs/name
  mkdir /opt/modules/hadoop/data/journal
  mkdir /opt/modules/hadoop/data/tmp
  cp mapred-site.xml.template mapred-site.xml
* 配置hadoop-env.sh、mapred-env.sh、yarn-env.sh文件，分别添加JAVA_HOME参数，如下：
  export JAVA_HOME=/usr/local/java/jdk1.7.0_80
* 配置core-site.xml，如下：
  <configuration>
        <!-- 指定hdfs的nameservice为hadoop-cluster -->
	<property>
		<name>fs.defaultFS</name>
		<value>hdfs://hadoop-cluster</value>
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
		<name>dfs.replication</name>
		<value>3</value>
	</property>
	<property>
		<name>dfs.nameservices</name>
		<value>hadoop-cluster</value>
	</property>
        <property>
		<name>dfs.ha.nameservice.hadoop-cluster</name>
		<value>master,node1,node2</value>
	</property>
	<!-- hadoop-cluster下面有两个NameNode，分别是master,node1 -->  
	<property>
  		<name>dfs.ha.namenodes.hadoop-cluster</name>
  		<value>master,node1</value>
	</property>

        <!-- 开启NameNode故障时自动切换 -->  
	<property>
		<name>dfs.ha.automatic-failover.enabled.hadoop-cluster</name>
		<value>true</value>
	</property>

        <!-- master的RPC通信地址 -->  
	<property>
		<name>dfs.namenode.rpc-address.hadoop-cluster.master</name>
		<value>master:9000</value>
	</property>
        <!-- master的http通信地址 -->  
	<property>
		<name>dfs.namenode.http-address.hadoop-cluster.master</name>
		<value>master:50070</value>
	</property>
        <!-- node1的RPC通信地址 -->  
	<property>
		<name>dfs.namenode.rpc-address.hadoop-cluster.node1</name>
		<value>node1:9000</value>
	</property>
        <!-- node1的http通信地址 -->  
	<property>
		<name>dfs.namenode.http-address.hadoop-cluster.node1</name>
		<value>node1:50070</value>
	</property>
        
        <!-- 指定NameNode的元数据在JournalNode上的存放位置 -->  
	<property>
		<name>dfs.namenode.shared.edits.dir</name>
		<value>qjournal://master:8485;node1:8485;node2:8485/hadoop-cluster</value>
	</property>
        <!-- 指定JournalNode在本地磁盘存放数据的位置 -->  
	<property>
		<name>dfs.journalnode.edits.dir</name>
		<value>/opt/module/hadoop/data/journal</value>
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
        <!-- 配置失败自动切换实现方式 -->  
	<property>
		<name>dfs.client.failover.proxy.provider.hadoop-cluster</name>
		<value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value>
	</property>
	<property>
		<name>dfs.datanode.name.dir</name>
		<value>file:/opt/module/hadoop/data/hdfs/name</value>
	</property>
	<property>
		<name>dfs.datanode.data.dir</name>
		<value>file:/opt/module/hadoop/data/hdfs/data</value>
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
* 只在master（这个配置应该是考虑到namenode在master上）上格式化zkfc：
在bin目录下输入> hdfs zkfc -formatZK
* 只在master（这个配置应该是考虑到namenode在master上）上格式化HDFS：
在bin目录下输入：> hdfs namenode -format
* 启动DataNode、NameNode、SecondaryNameNode、ResourceManager和NodeManager命令，如下：
进入sbin目录下输入：
hadoop-daemon.sh --hostnames master start datanode
hadoop-daemon.sh --hostnames master start namenode
hadoop-daemon.sh --hostnames master start secondarynamenode
yarn-daemon.sh --hostnames master start resourcemanager
yarn-daemon.sh --hostnames master start nodemanager
hadoop-daemon.sh start journalnode
* 数据同步（应该是考虑到master以外的namenode节点执行）
在bin目录下输入：> hdfs namenode -bootstrapStandby
* 只在master上启动zkfc
> hadoop-daemons.sh start zkfc
* hadoop搭建成功验证，如下：
> jps
master节点显示如下：
QuorumPeerMain、DFSZKFailoverController、DataNode、NodeManager、NameNode、JournalNode、Jps
node1节点显示如下：
QuorumPeerMain、Jps、DataNode、NodeManager、JournalNode、NameNode、DFSZKFailoverController
node2节点显示如下：
QuorumPeerMain、Jps、NodeManager、DataNode、ResourceManager、JournalNode
web验证
http://master:50070
http://node2:8088   (哪个节点运行yarn，就用哪个节点打开网页)

3. 在hadoop上运行并处理数据
* HDFS存放待处理文件，文件上传HDFS命令，如下：
在bin目录下输入：
HDFS上创建tmp文件夹：> hadoop fs -mkdir hdfs://master:9000/tmp
HDFS上创建tmp文件夹：> hadoop fs -mkdir hdfs://master:9000/tmp/output
上传本地文件至HDFS(word.txt)：> hadoop fs -put /opt/modules/hadoop/input/word hdfs://master:9000/tmp
HDFS展示目录：> hadoop fs -ls /tmp
HDFS展示目录：> hadoop fs -get /tmp
HDFS展示文件内容：> hadoop fs -cat /tmp/output/part-r-00000
* 运行jar包命令，如下：
在bin父亲目录下输入：> yarn jar share/hadoop/mapreduce/FirstMavenProject-0.0.1-SNAPSHOT.jar com.dahe.FirstMavenProject.Q1SumDeptSalary /tmp/department /tmp/employee /tmp/output