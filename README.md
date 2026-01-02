# CaseStudy_PPT-DBMS
https://docs.google.com/presentation/d/1PTkL6x-rowZZopuF1kd02DYfXY-QdrSd/edit?usp=sharing&ouid=108569657327564881551&rtpof=true&sd=true


📊 Case Study: YugabyteDB

Distributed SQL Database for Cloud-Native Applications

📌 Introduction

This case study explores YugabyteDB, an open-source, distributed SQL database designed for modern, cloud-native applications. YugabyteDB combines the strong consistency and ACID guarantees of traditional SQL databases with the horizontal scalability and fault tolerance of NoSQL systems.

The study highlights YugabyteDB’s architecture, features, working principles, APIs, use cases, advantages, and limitations.

❓ What is YugabyteDB?

YugabyteDB is a distributed SQL database inspired by Google Spanner’s architecture.
It behaves like PostgreSQL for developers while scaling like Cassandra in distributed environments.

Key Characteristics:

Open-source

Distributed and fault-tolerant

Strongly consistent

Cloud-native and Kubernetes-ready

🎯 Motivation – Why YugabyteDB?

Traditional SQL databases:

Provide ACID transactions

Do not scale horizontally well

NoSQL databases:

Scale efficiently

Often lack strong consistency and transactions

➡️ YugabyteDB bridges this gap by offering:

SQL consistency

NoSQL scalability

High availability and zero downtime

🧠 Core Idea

Designed for massive data, global applications, and high availability

Supports multi-region deployments

Ensures no single point of failure

🏗️ Architecture Overview

YugabyteDB follows a distributed architecture:

Cluster
 ├── Nodes
 │    ├── Tablets
 │    │    └── Replicas

Two Main Processes:

YB-Master → Control plane

YB-TServer → Data plane

🔧 Cluster Components
Cluster

A group of nodes working together as one database system.

Node

A physical or virtual server.

Tablet

A partition of a table.

Replica

A copy of a tablet stored on different nodes for reliability.

🧩 YB-Master

Responsible for:

Metadata management

Cluster configuration

Tablet placement

Monitoring tablet servers

Managing failover

🧩 YB-TServer

Responsible for:

Storing tablets

Handling client queries

Performing read/write operations

Serving YSQL and YCQL APIs

🔁 Raft Consensus Protocol

YugabyteDB uses the Raft protocol to ensure strong consistency.

Leader–Follower model

Leader handles writes

Followers replicate data

Automatic leader election on failure

🛡️ Fault Tolerance & Replication

Each tablet has multiple replicas

Replicas are placed on different nodes

If one node fails, others take over automatically

Ensures high availability and no data loss

🔌 APIs Supported

YugabyteDB provides two APIs:

1️⃣ YSQL (SQL API)

PostgreSQL-compatible

Fully ACID compliant

Best for transactional applications

Example:

CREATE TABLE students(
  id SERIAL PRIMARY KEY,
  name TEXT,
  age INT
);

2️⃣ YCQL (NoSQL API)

Cassandra-like

Schema-flexible

Designed for high-speed workloads

Example:

CREATE TABLE users(
  user_id uuid PRIMARY KEY,
  name text,
  email text
);

⚖️ YSQL vs YCQL Comparison
Feature	YSQL	YCQL
Language	SQL	CQL
Data Model	Relational	Wide-column
Transactions	Fully ACID	Limited
Schema	Fixed	Flexible
Use Case	Fintech, ERP	IoT, E-commerce
🚀 Scalability & Sharding

Automatic data sharding into tablets

Tablets distributed evenly across nodes

Horizontal scaling by simply adding nodes

Linear performance improvement

🔐 Security Features

SSL/TLS encryption

Role-Based Access Control (RBAC)

Auditing

Encryption at rest

📈 Performance Highlights

Low latency for reads and writes

Linear scalability

Strong transactional performance

PostgreSQL compatibility for tuning

🌍 Real-World Use Cases

Fintech – Secure payment systems

E-commerce – Shopping carts and catalogs

SaaS – Multi-tenant applications

IoT – Real-time data ingestion

✅ Key Advantages

Open-source and free

Strong consistency

High availability

SQL + NoSQL flexibility

Multi-cloud readiness

⚠️ Limitations

Relatively new compared to traditional databases

Initial setup complexity

Requires multiple nodes to fully utilize features

🏁 Conclusion

YugabyteDB successfully merges:

SQL reliability

NoSQL scalability

Fault tolerance

Cloud-native performance

It is an ideal database solution for globally distributed, modern applications requiring strong consistency and high availability.
