<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [1. Kafka Intro](#1-kafka-intro)
  - [1.1 Basics: Architecture & Data Flow](#11-basics-architecture--data-flow)
    - [1.1.1 Brokers](#111-brokers)
    - [1.1.2 Zookeepers & KRaft(TB phased out)](#112-zookeepers--krafttb-phased-out)
    - [1.1.3 Topics](#113-topics)
    - [1.1.4 Topic-Partition](#114-topic-partition)
    - [1.1.5 Replication](#115-replication)
    - [1.1.6 Consumer Groups](#116-consumer-groups)
    - [1.1.7 Partition Offset](#117-partition-offset)
    - [1.1.8 Message](#118-message)
    - [1.1.9 Replay](#119-replay)
    - [1.1.10 Derived Topics](#1110-derived-topics)
  - [1.2 APIs (Clients)](#12-apis-clients)
    - [1.2.1 Admin API](#121-admin-api)
    - [1.2.2 Producer API](#122-producer-api)
    - [1.2.4 Consumer API](#124-consumer-api)
  - [1.5 Schema Registry: Kafka Maturity](#15-schema-registry-kafka-maturity)
  - [1.6 Kafka Connect: Near Real-Time Data Pipeline](#16-kafka-connect-near-real-time-data-pipeline)
  - [1.7 Stream Processing and Kafka Related Technologies](#17-stream-processing-and-kafka-related-technologies)
- [2. Managing Kafka](#2-managing-kafka)
- [3. AWS MKS (Managed Kafka Services)](#3-aws-mks-managed-kafka-services)
- [4. Patterns](#4-patterns)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 1. Kafka Intro

- event-driven architecture, or receiver-driven routing architecture - based for decoupled/plugabble architecture
  - sender doesn't know anything about receiver
  - transfer state enabling integration

goal: parts can evolve independently for each other

Book: Designing Event Driven Systems: Concepts and Patterns.. Ben Stopford

## 1.1 Basics: Architecture & Data Flow

- default message retention: 2 weeks, but can also be infinite
- immutable messages
- append only log data structure messages

```
                 +-----------------------------------------------------------------------------+
                 |             +-------------+       +-------------+        +-------------+    |
                 |          +--| ZooKeeper 1 |-------| ZooKeeper 2 |--------| ZooKeeper 3 |--+ |
+----------+     |          |  +-------------+       +-------------+        +-------------+  | |
| Producer |-+   |          +----------------------------------------------------------------+ |
| Clients  | |-+ |        _____               +---------------------+                          |
+----------+ | | |       /     \___________   | Broker 1  (leader)  |                          |
  +----------+ |-|------+       Writes Msg \  | +----------------+  |                          |
    +----------+ |       \      to Topic A,  +--| TA, P0  |1|2|  |--|-------+                  |   +------------------------+
                 |        \     Partition 0   | +----------------+  |        \                 |   | Topic A Consumer Group |
                 |         \                  | +----------------+  |         \                |   |                        |
                 |          \                 | | TB, P1  |1|2|3 |  |          \_______________|___|__+----------------+    |
                 |           \                | +----------------+  |                          |   |  | Consumer 1     |    |
                 |            \               +---------------------+                          |   |  +----------------+    |
                 |             +--------------\                                                |   |  +----------------+    |
                 |      +-----------------+     \           +---------------------+            |___|__| Consumer 2     |    |
                 |      | Broker 2        |       \         | Broker 3 (follower) |            /   |  +----------------+    |
                 |      | +------------+  |         \       | +----------------+  |          / |   |                        |
                 |      | | P0  |1|2|  |  | Writes Msg \    | | TB, P0  |1|2|  |  |        /   |   |  size: 2               |
                 |      | +------------+  | to Topic A, \   | +----------------+  |      /     |   +------------------------+
                 |      | +------------+  | Partition 1  \___ +----------------+  |    /       |
                 |      | | P1  |1|2|3 |  |                 | | TA, P1  |1|2|3 |__|__/         |
                 |      | +------------+  |                 | +----------------+  |            |
                 |      +-----------------+                 +---------------------+            |
                 +-----------------------------------------------------------------------------+
```
### 1.1.1 Brokers         

- Designed to store data produced by producers and consumed by consumers
- offer scalability through data distributions
- resiliency via replication (multiple brokers)

### 1.1.2 Zookeepers & KRaft(TB phased out)

- Maintain operational meta deta about brokers

### 1.1.3 Topics

A logical container to group messages that can be produced and consumed from.

### 1.1.4 Topic-Partition

Allows concurrent writing/reading (linearity scaling), it's a subset of topic's message.
By increasing partitions, increase throughput of messages. Partitions spread across
brokers have assigned leaders for each partition. 

### 1.1.5 Replication

Topic replication is the processing of replicating data/topic partitions across multiple
broker nodes. If a broker fails, the data is replicated in another broker.

### 1.1.6 Consumer Groups

A group of Kafka consumers. Used to have the size aligned with the partions so the reading
can occur is parallel.

### 1.1.7 Partition Offset

Slots (offset) in the partition that holds the messages

### 1.1.8 Message

```
+------------------------+
| Message                |
| +--------------------+ |
| | Header             | |
| | +----------------+ | |
| | | Topic          | | |
| | | Partition      | | |
| | +----------------+ | |
| +--------------------+ |
| | Key          test1 | |
| +--------------------+ |
| | Timestamp  1742004 | |
| +--------------------+ |
| | Offset           1 | |
| +--------------------+ |
| | Value  {"name":".. | |
| +--------------------+ |
+------------------------+
```

### 1.1.9 Replay

For staging, DO NOT RUN THIS IN PROD:

Replay from the beginning of the topic:
```bash
/nome/ec2-user/kafka_2.12-2.6.2/bin/kafka-consumer-groups.sh —-bootstrap-server b-1.msk101.h9orjq.c10.kafka.us-west-2.amazonaws.com:9092,
b3.msk101.h9orjq.c10.kafka.us—west-2.amazonaws.com:9092, b-2.msk101.h9orjq.c10.kafka.us-west-2.amazonaws.com:9092 \
  --bootstrap-server localhost:9092 \
  --group risk-engine \
  --topic trades \
  --reset-offsets \
  --to-earliest \
  --dry-run #remove dry run to actually execute
```

Example: move the group back by 5000 messages per partition.

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --group risk-engine \
  --topic trades \
  --reset-offsets \
  --shift-by -5000 \
  --execute
```

From a point in time:

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --group risk-engine \
  --topic trades \   # use trades:2 for partition 2 only
  --reset-offsets \
  --to-datetime 2026-06-10T00:00:00.000 \
  --execute
```

Replay (tap from `trades`) into `trades-debug` topic:

```
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic trades \
  --from-beginning \
  --max-messages 1000 \
| kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic trades-replay
```

```
kafka-run-class.sh kafka.tools.GetOffsetShell \
  --broker-list localhost:9092 \
  --topic trades \
  --time -1
```

### 1.1.10 Derived Topics

```
trades
  |
  +--> trades-for-fraud-detection-prod
  |
  +--> trades-for-fraud-detection-staging
```

Create topics for fanout app:

```
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic trades-for-fraud-detection-prod \
  --partitions 12 \
  --replication-factor 3
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic trades-for-fraud-detection-staging \
  --partitions 12 \
  --replication-factor 3
```

Pseudo code for derived topics fanout app:

```python
for record in consumer.poll():
    producer.send(
        "trades-for-fraud-detection-prod",
        key=record.key,
        value=record.value,
        headers=record.headers
    )

    producer.send(
        "trades-for-fraud-detection-staging",
        key=record.key,
        value=record.value,
        headers=record.headers
    )
```


## 1.2 APIs (Clients)

### 1.2.1 Admin API

### 1.2.2 Producer API

### 1.2.4 Consumer API

Consumer API Examples (new API)

```java
package com.example;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.KafkaShareConsumer;
import org.apache.kafka.clients.consumer.ShareConsumerRecords;
import org.apache.kafka.common.serialization.StringDeserializer;

import java.time.Duration;
import java.util.List;
import java.util.Properties;

public class QueueConsumer {

    public static void main(String[] args) {
        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "my-share-group");
        props.put(
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class.getName()
        );
        props.put(
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class.getName()
        );

        try (KafkaShareConsumer<String, String> consumer =
                 new KafkaShareConsumer<>(props)) { // queueing consumer implementation
            consumer.subscribe(List.of("sandbox"));

            while (true) {
                ShareConsumerRecords<String, String> records =
                    consumer.poll(Duration.ofSeconds(1));  // same poll method from original consumer

                for (ConsumerRecord<String, String> record : records) {
                    System.out.printf(
                        "partition=%d offset=%d key=%s value=%s%n",
                        record.partition(),
                        record.offset(),
                        record.key(),
                        record.value()
                    );

                    consumer.acknowledge(record); // explicit acknowledge method (optional)
                }
                consumer.commitSync(); // force flush acks
            }
        }
    }
}
```

Python version (closest):

```python

#!/usr/bin/env -S uv run

from confluent_kafka import AcknowledgeType, DeserializingShareConsumer
from confluent_kafka.serialization import StringDeserializer


def main() -> None:
    config = {
        "bootstrap.servers": "localhost:9092",
        "group.id": "my-share-group",
        "share.acknowledgement.mode": "explicit",
        "key.deserializer": StringDeserializer(),
        "value.deserializer": StringDeserializer(),
    }

    with DeserializingShareConsumer(config) as consumer:
        consumer.subscribe(["sandbox"])

        while True:
            records = consumer.poll(timeout=1.0)

            for record in records:
                if record.error():
                    print(f"Consumer error: {record.error()}")
                    continue

                print(
                    f"partition={record.partition()} "
                    f"offset={record.offset()} "
                    f"key={record.key()} "
                    f"value={record.value()}"
                )

                consumer.acknowledge(
                    record,
                    AcknowledgeType.ACCEPT,
                )

            # Force acknowledgements to be sent to the broker.
            results = consumer.commit_sync(timeout=10.0)

            for topic_partition, error in results.items():
                if error is not None:
                    print(
                        f"Acknowledgement failed for "
                        f"{topic_partition.topic}"
                        f"[{topic_partition.partition}]: {error}"
                    )


if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        pass

```

| Java                                   | Python                                                 |
| -------------------------------------- | ------------------------------------------------------ |
| `KafkaShareConsumer`                   | `DeserializingShareConsumer`                           |
| `consumer.poll(Duration.ofSeconds(1))` | `consumer.poll(timeout=1.0)`                           |
| `consumer.acknowledge(record)`         | `consumer.acknowledge(record, AcknowledgeType.ACCEPT)` |
| `consumer.commitSync()`                | `consumer.commit_sync()`                               |
| `StringDeserializer.class`             | `StringDeserializer()`                                 |
| try-with-resources                     | `with ... as consumer`                                 |


## 1.5 Schema Registry: Kafka Maturity

## 1.6 Kafka Connect: Near Real-Time Data Pipeline

## 1.7 Stream Processing and Kafka Related Technologies

# 2. Managing Kafka

https://www.freecodecamp.org/news/stop-managing-kafka-manually-a-guide-to-kafka-ui-and-cruise-control/

# 3. AWS MKS (Managed Kafka Services)

https://docs.aws.amazon.com/msk/latest/developerguide/msk-provisioned.html

https://www.youtube.com/watch?v=5WaIgJwYpS8&list=PLhr1KZpdzukd2EuSB1F9zoWMTwinTkqVn

Reference Code:
```
https://github.com/ggmartins/dataengbb/tree/master/kafka

wget https: //archive.apache.org/dist/katka/2.6.2/kafka_2.12-2.6.2.tgz
tar -xzf kafka_2.12-2.6.2.tgz
aws kafka list-clusters

/nome/ec2-user/kafka_2.12-2.6.2/bin/katka-topics.sh create --bootstrap-server b-1.msk101.h90rjq.c10.kafka.us-west2.amazonaws.com:9092,
b-3.msk101.h90rjq.c10.kafka.us ... --replication-factor 3 —-partitions 1 --topic MSK101Topic

/nome/ec2-user/kafka_2.12-2.6.2/bin/katka-topics.sh —-bootstrap-server b-1.msk101.h9orjq.c10.kafka.us-west-2.amazonaws.com:9092,
b3.msk101.h9orjq.c10.kafka.us—west-2.amazonaws.com:9092, b-2.msk101.h9orjq.c10.kafka.us-west-2.amazonaws.com:9092 list

/home/ec2-user/kafka_2.12-2.6.2/bin/kafka-console-producer.sh —-bootstrap-server b-1.msk101.h90rjq.c1@.kafka.us-west-2.amazonaws.com: 9092,
b-3.msk101.h90rjq.c1@.kafka.us—west-2.amazonaws.com:9092,b-2.msk101.h9orjq.c10.kafka.us-west-2.amazonaws.com:9092 —topic MSK101Topic

Consume from Topic
/home/ec2-user /kafka_2.12-2.6.2/bin/kafka-console-consumer.sh —-bootstrap-server ... —topic MSK101Topic --from-beginning

```
# 4. Patterns

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/88c89cdf-6fd1-448c-9f58-b286f2fa88ae" />

From:
https://mvineetsharma.medium.com/11-kafka-design-patterns-for-every-backend-engineer-f053bdadd99e
https://mvineetsharma.medium.com/11-kafka-design-patterns-reliability-ordering-deep-dive-6c749a897302
https://mvineetsharma.medium.com/11-kafka-design-patterns-data-state-deep-dive-e0c0bf8a6ef6
https://mvineetsharma.medium.com/11-kafka-design-patterns-performance-integration-deep-dive-b3f5537cf471

## 4.1 



