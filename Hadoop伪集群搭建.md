前提：
一、从oracle下载jdk-7u80-linux-x64.tar.gz
   从网址（http://mirrors.hust.edu.cn/apache/hadoop/common/）下载hadoop

二、安装jdk及环境变量配置，如下
1. 解压jdk于/usr/local/java目录下（tar -zxvf jdk-7u80-linux-x64.tar.gz -C /usr/local/java）
2. 配置环境变量：vi /etc/profile
补充内容如下：
JAVA_HOME=/usr/local/java/jdk1.7.0_80
JRE_HOME=/usr/local/java/jdk1.7.0_80/jre
CLASS_PATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib
PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin
HADOOP_HOME=/opt/modules/hadoop/hadoop-2.8.4
PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
export JAVA_HOME JRE_HOME HADOOP_HOME CLASS_PATH PATH
配置生效命令：source /etc/profile


Hadoop配置
一、创建几个文件夹，如下：
mkdir /opt/modules/hadoop/data/hdfs/nn
mkdir /opt/modules/hadoop/data/hdfs/dn
mkdir /opt/modules/hadoop/data/hdfs/snn
mkdir /opt/modules/hadoop/data/yarn/nm

cp mapred-site.xml.template mapred-site.xml

二、配置hadoop-env.sh、mapred-env.sh、yarn-env.sh文件，分别添加JAVA_HOME参数，如下：
export JAVA_HOME=/usr/local/java/jdk1.7.0_80

三、配置core-site.xml，如下：
<configuration>
   <property>
      <name>fs.defaultFS</name>
      <value>hdfs://10.0.2.15:9000</value>   
   </property>
</configuration>

四、配置hdfs-site.xml，如下：
<configuration>
   <property>
      <name>dfs.replication</name>
      <value>1</value>
   </property>
   <property>
      <name>dfs.nameservices</name>
      <value>hadoop-cluster</value>
   </property>
   <property>
      <name>dfs.http.address</name>
      <value>10.0.2.15:50070</value>
   </property>
   <property>
      <name>dfs.namenode.secondary.http-address</name>
      <value>10.0.2.15:50090</value>
   </property>
   <property>
      <name>dfs.namenode.name.dir</name>
      <value>file:/opt/modules/hadoop/data/hdfs/nn</value>
   </property>
   <property>
      <name>dfs.namenode.checkpoint.dir</name>
      <value>file:/opt/modules/hadoop/data/hdfs/snn</value>
   </property>
   <property>
      <name>dfs.namenode.checkpoint.edits.dir</name>
      <value>file:/opt/modules/hadoop/data/hdfs/snn</value>
   </property>
   <property>
      <name>dfs.datanode.data.dir</name>
      <value>file:/opt/modules/hadoop/data/hdfs/dn</value>
   </property>
</configuration>

五、配置mapred-site.xml，如下：
<configuration>
   <property>
      <name>mapreduce.framework.name</name>
      <value>yarn</value>
   </property>
</configuration>

六、配置yarn-site.xml，如下：
<configuration>
   <!-- 指定ResourceManager的地址-->
   <property>
      <name>yarn.resourcemanager.hostname</name>
      <value>10.0.2.15</value>
   </property>
   <!-- 指定reducer获取数据的方式-->
   <property>
      <name>yarn.nodemanager.aux-services</name>
      <value>mapreduce_shuffle</value>
   </property>
   <property>
      <name>yarn.nodemanager.local-dirs</name>
      <value>file:/opt/modules/hadoop/data/yarn/nm</value>
   </property>
</configuration>

七、格式化HDFS命令，如下：
在bin目录下输入：hdfs namenode -format

八、启动DataNode、NameNode、SecondaryNameNode、ResourceManager和NodeManager命令，如下：
进入sbin目录下输入：
hadoop-daemon.sh --hostnames 10.0.2.15 start datanode
hadoop-daemon.sh --hostnames 10.0.2.15 start namenode
hadoop-daemon.sh --hostnames 10.0.2.15 start secondarynamenode
yarn-daemon.sh --hostnames 10.0.2.15 start resourcemanager
yarn-daemon.sh --hostnames 10.0.2.15 start nodemanager

九、hadoop搭建成功验证，如下：
输入：jps
显示：jps   NodeManager   SecondaryNameNode   ResourceManager   DataNode   NameNode
web验证
http://10.0.2.15:50070
http://10.0.2.15:8088

十、HDFS存放待处理文件，文件上传HDFS命令，如下：
在bin目录下输入：
1. HDFS上创建tmp文件夹：hadoop fs -mkdir hdfs://10.0.2.15:9000/tmp
2. HDFS上创建tmp文件夹：hadoop fs -mkdir hdfs://10.0.2.15:9000/tmp/output
3. 上传本地文件至HDFS(word.txt)：hadoop fs -put /opt/modules/hadoop/input/word hdfs://10.0.2.15:9000/tmp
4. HDFS展示目录：hadoop fs -ls /tmp
5. HDFS展示目录：hadoop fs -get /tmp
6. HDFS展示文件内容：hadoop fs -cat /tmp/output/part-r-00000

十一、运行jar包命令，如下：
在bin父亲目录下输入：yarn jar share/hadoop/mapreduce/FirstMavenProject-0.0.1-SNAPSHOT.jar com.dahe.FirstMavenProject.Q1SumDeptSalary /tmp/department /tmp/employee /tmp/output