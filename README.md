# Kafka Local Setup (Using Docker)
## 1. Start Kafka Using Docker

Run the Kafka container:

```bash
docker run -p 9092:9092 apache/kafka:3.7.1
```

---

## 2. Access the Kafka Container

List running containers:

```bash
docker ps
```

Open a shell inside the Kafka container:

```bash
docker exec -it <container_id> /bin/bash
```

Navigate to Kafka binaries:

```bash
cd /opt/kafka/bin
```

---

## 3. Create a Topic

```bash
./kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092
```

---

## 4. Produce Messages to the Topic

```bash
./kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092
```

---

## 5. Consume Messages From the Topic

```bash
./kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092
```

---

# Kafka Partitions

Kafka topics can be divided into partitions for scalability and parallel processing.

---

## 6. Create a Topic With 3 Partitions

```bash
./kafka-topics.sh --create --topic payment-done --partitions 3 --bootstrap-server localhost:9092
```

---

## 7. Verify Topic Partition Details

```bash
./kafka-topics.sh --describe --topic payment-done --bootstrap-server localhost:9092
```

---

# Kafka Consumer Groups

Consumer groups allow multiple consumers to share partitions of a topic.

---

## 8. Check Consumer Group Assignment

```bash
./kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-app3
```

---

# Consumer Groups and Partitions

## What is a Consumer Group?

A **consumer group** is a group of consumers that work together to consume messages from a Kafka topic. Each partition of a topic is consumed by **only one** consumer in the group.

**Purpose of Consumer Groups:**

- **Load Balancing**  
  The workload is distributed across consumers. Each consumer gets one or more partitions.

- **Fault Tolerance**  
  If one consumer fails, Kafka automatically reassigns its partitions to other consumers.

- **Parallel Processing**  
  Multiple consumers can process different partitions at the same time, increasing throughput.

![alt text](image-1.png)

---

## What Are Partitions?

Partitions are subdivisions of a Kafka topic.  
Each partition is:

- an ordered, immutable sequence of messages  
- appended to by producers  
- processed independently by consumers  

Partitions allow Kafka to:

- scale horizontally  
- process messages in parallel  
- guarantee ordering **within** a partition  

---

## How Is a Partition Chosen?

When a message is produced to a topic, Kafka decides which partition it should go to using one of these strategies:

- **Round-robin (default)** – if no key is provided  
- **Hash of the key** – ensures same key → same partition  
- **Custom partitioner** – if implemented by the application  

Example:  
Use **user ID** as the message key so that all messages from the same user land in the same partition.

This ensures:

- ordering per user  
- the same consumer processes all events for that user  
- prevents one user's messages from blocking others  

![alt text](image-2.png)

---

## Multiple Consumer Groups

Multiple consumer groups can consume the **same topic independently**.

Each group gets its own copy of the messages.

For example:

- Group A may consume for real-time processing  
- Group B may consume the same messages for analytics  
- Group C may consume for storage/indexing  

![alt text](image.png)