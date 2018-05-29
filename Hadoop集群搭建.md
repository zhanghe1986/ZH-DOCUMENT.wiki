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