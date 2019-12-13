
### 1.下载kafka
wget http://mirror.bit.edu.cn/apache/kafka/2.3.1/kafka_2.11-2.3.1.tgz
### 2.解压到/usr/local
tar -xzvf kafka_2.11-2.3.1.tgz -C /usr/local
### 3.修改配置文件
cd /usr/local/kafka_2.11-2.3.1/config
vim server.properties
修改broker.id = 1
log.dir = /opt/kafka_log
### 4.启动zookeeper、kafka
启动zookeeper
/usr/local/kafka_2.11-2.3.1/bin/zookeeper-server-start.sh /usr/local/kafka_2.11-2.3.1/config/zookeeper.properties &
启动kafka
/usr/local/kafka_2.11-2.3.1/bin/kafka-server-start.sh /usr/local/kafka_2.11-2.3.1/config/server.properties &

### 5.创建topic
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
### 6.查看topic
bin/kafka-topics.sh --list --zookeeper localhost:2181
### 7.生产消息
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
### 8.消费消息
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
### 9.删除topic
bin/kafka-topics.sh --delete --topic test --zookeeper localhost:2181



### 可视化管理页面安装
kafka官网地址：https://github.com/linkedin/kafka-monitor，运行比较简单，只是一个可执行jar（KafkaOffsetMonitor-assembly-0.2.1.jar）。