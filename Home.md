linux安装 kafka
1.下载kafka
wget http://mirror.bit.edu.cn/apache/kafka/2.3.1/kafka_2.11-2.3.1.tgz
2.解压到/usr/local
tar -xzvf kafka_2.11-2.3.1.tgz -C /usr/local
3.修改配置文件
cd /usr/local/kafka_2.11-2.3.1/config
vim server.properties
修改broker.id = 1
log.dir = /opt/kafka_log
4.启动zookeeper
