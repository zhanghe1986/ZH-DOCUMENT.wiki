配置hadoop-env.sh、mapred-env.sh、yarn-env.sh文件，分别添加JAVA_HOME参数，如下
export JAVA_HOME=/usr/local/java/jdk1.7.0_80

启动DataNode、NameNode、SecondaryNameNode、ResourceManager和NodeManager命令：
进入sbin目录下输入：
hadoop-daemon.sh --hostnames 10.0.2.15 start dataNode
hadoop-daemon.sh --hostnames 10.0.2.15 start nameNode
hadoop-daemon.sh --hostnames 10.0.2.15 start secondaryNameNode
yarn-daemon.sh --hostnames 10.0.2.15 start resourcemanager
yarn-daemon.sh --hostnames 10.0.2.15 start nodemanager

web验证hadoop搭建成功，如下：
http://10.0.2.15:50070
http://10.0.2.15:8088

HDFS存放待处理文件，文件上传HDFS命令如下：
1. HDFS上创建tmp文件夹：hadoop fs -mkdir hdfs://10.0.2.15:9000/tmp
2. HDFS上创建tmp文件夹：hadoop fs -mkdir hdfs://10.0.2.15:9000/tmp/output
3. 上传本地文件至HDFS(word.txt)：hadoop fs -put /opt/modules/hadoop/input/word hdfs://10.0.2.15:9000/tmp
4. HDFS展示目录：hadoop fs -ls /tmp
5. HDFS展示目录：hadoop fs -get /tmp
6. HDFS展示文件内容：hadoop fs -cat /tmp/output/part-r-00000

运行jar包命令：
在bin目录下输入：yarn jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.8.4.jar wordcount /tmp/word /tmp/output