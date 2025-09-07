# Kafka with Docker

This guide explains how to set up and test Kafka running inside Docker using **Zookeeper** and **Kafka** containers.

---

## Commands

### 1. Move into Kafka container
```bash
docker exec -it <kafka_container_id> /bin/sh
```

### 2. Go inside kafka installation folder
```bash
cd /opt/kafka_<version>/bin
```

### 3. Create Kafka topic
```[]()bash
kafka-topics.sh --create --zookeeper zookeeper:2181 --replication-factor 1 --partitions 1 --topic quickstart
```

### 4. Start Producer app (CLI)
```bash
kafka-console-producer.sh --topic quickstart --bootstrap-server localhost:9092
```

### 5. Start Consumer app (CLI)
```bash
kafka-console-consumer.sh --topic quickstart --from-beginning --bootstrap-server localhost:9092
```
