# 可以从kafka中抽取数据

## 使用示例

```java
        String topic = "ALL_TOPIC"; //队列名
        String zkRoot = "/kafkastorm"; //kafka在zookeeper中记录offset的根目录，无需改变
        String id = "ttopology"; // consumer id
        String kafkaZk = ""; //kafka的zookeeper地址
        BrokerHosts brokerHosts = new ZkHosts(kafkaZk);
        SpoutConfig kafkaConfig = new SpoutConfig(brokerHosts, topic, zkRoot, id);
        kafkaConfig.scheme = new SchemeAsMultiScheme(new StringScheme());
        kafkaConfig.ignoreZkOffsets = true;
        kafkaConfig.startOffsetTime = kafka.api.OffsetRequest.LatestTime(); //是否强制从最新数据开始读起,只有ignoreZkOffsets设为true时startOffsetTime才能生效
        kafkaConfig.zkServers = new ArrayList<String>(){{
            add(""); //存储kafkaoffset的zookeeper节点
        }};
        kafkaConfig.zkPort = 2181;
        TopologyBuilder builder = new TopologyBuilder();
        builder.setSpout(topic, new KafkaSpout(kafkaConfig), 10); 
        builder.setBolt....
```