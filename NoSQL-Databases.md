Here's the updated GitHub wiki page with a table of contents:

---

# NoSQL Databases: CAP Theorem, Indexing, and Overview

## Table of Contents

1. [Introduction](#introduction)
2. [NoSQL Databases Overview](#nosql-databases-overview)
   - [What are NoSQL Databases?](#what-are-nosql-databases)
   - [Types of NoSQL Databases](#types-of-nosql-databases)
     - [Document Stores](#document-stores)
     - [Key-Value Stores](#key-value-stores)
     - [Column-Family Stores](#column-family-stores)
     - [Graph Databases](#graph-databases)
   - [Advantages of NoSQL Databases](#advantages-of-nosql-databases)
   - [Disadvantages of NoSQL Databases](#disadvantages-of-nosql-databases)
3. [CAP Theorem Explained](#cap-theorem-explained)
   - [Consistency](#consistency)
   - [Availability](#availability)
   - [Partition Tolerance](#partition-tolerance)
4. [CAP Theorem in Practice](#cap-theorem-in-practice)
   - [Trade-offs](#trade-offs)
   - [Examples of NoSQL Databases and Their CAP Properties](#examples-of-nosql-databases-and-their-cap-properties)
5. [Indexing in NoSQL Databases](#indexing-in-nosql-databases)
   - [Purpose of Indexing](#purpose-of-indexing)
   - [Types of Indexes](#types-of-indexes)
     - [Primary Indexes](#primary-indexes)
     - [Secondary Indexes](#secondary-indexes)
   - [Indexing Strategies](#indexing-strategies)
     - [Compound Indexes](#compound-indexes)
     - [Sparse Indexes](#sparse-indexes)
     - [TTL Indexes](#ttl-indexes)
6. [Conclusion](#conclusion)
7. [Further Reading](#further-reading)

## Introduction

The CAP theorem, also known as Brewer's theorem, is a fundamental principle that applies to distributed data systems, especially NoSQL databases. Formulated by Eric Brewer, the theorem states that it is impossible for a distributed data store to simultaneously provide more than two out of the following three guarantees: Consistency, Availability, and Partition Tolerance. Understanding this theorem is crucial for designing and selecting the appropriate NoSQL database for specific use cases.

## NoSQL Databases Overview

### What are NoSQL Databases?

NoSQL databases are a category of database management systems designed to handle a variety of data models that go beyond the traditional relational (SQL) model. They are particularly well-suited for applications requiring large-scale data storage, low-latency retrieval, and flexible schema design.

### Types of NoSQL Databases

#### Document Stores

- **Description:** Store data as documents, typically in JSON or BSON format. Each document can contain a variety of data types and structures.
- **Examples:** MongoDB, Couchbase
- **Use Cases:** Content management systems, user profiles, catalog data

#### Key-Value Stores

- **Description:** Store data as key-value pairs. The key is a unique identifier, and the value is the data associated with the key.
- **Examples:** Redis, DynamoDB
- **Use Cases:** Caching, session storage, real-time analytics

#### Column-Family Stores

- **Description:** Store data in columns rather than rows, allowing for efficient storage and retrieval of sparse data.
- **Examples:** Cassandra, HBase
- **Use Cases:** Time-series data, recommendation engines, logging

#### Graph Databases

- **Description:** Store data as nodes and edges, representing entities and their relationships. Optimized for querying complex relationships.
- **Examples:** Neo4j, Amazon Neptune
- **Use Cases:** Social networks, fraud detection, network analysis

### Advantages of NoSQL Databases

- **Scalability:** Designed to scale horizontally by distributing data across multiple servers.
- **Flexibility:** Support for semi-structured and unstructured data, allowing for dynamic schema design.
- **Performance:** Optimized for read and write performance, making them suitable for high-velocity data applications.
- **Availability:** Many NoSQL databases are designed to be highly available, ensuring continuous operation even in the presence of node failures.

### Disadvantages of NoSQL Databases

- **Consistency Trade-offs:** Depending on the CAP theorem trade-offs, some NoSQL databases may provide eventual consistency rather than strong consistency.
- **Complexity:** Managing distributed systems can be more complex than traditional relational databases.
- **Maturity:** Some NoSQL databases are less mature and have fewer tools and ecosystem support compared to established relational databases.

## CAP Theorem Explained

### Consistency

**Definition:** Consistency ensures that all nodes in a distributed system return the same, most recent write for any read request. When a write operation is performed, all subsequent reads should reflect that write.

**Key Points:**
- **Single Version of Truth:** Every read receives the latest write.
- **Synchronization:** Nodes must synchronize to ensure they all have the latest data.
- **Trade-off:** High consistency can lead to higher latency due to synchronization overhead.

**Example:**
In a distributed database with strong consistency, if a user updates their profile information, any subsequent read request to any node in the system will return the updated profile information.

### Availability

**Definition:** Availability ensures that every request (read or write) receives a response, regardless of whether it is successful or not. The system remains operational 100% of the time, even in the presence of node failures.

**Key Points:**
- **High Uptime:** The system is designed to be highly available.
- **Redundancy:** Data is replicated across multiple nodes to ensure availability.
- **Trade-off:** High availability can lead to weaker consistency, as nodes may return stale data.

**Example:**
In a distributed database with high availability, even if some nodes are down, the system can still serve read and write requests, potentially returning slightly outdated data.

### Partition Tolerance

**Definition:** Partition Tolerance ensures that the system continues to operate despite network partitions that may separate nodes into disjoint subsets. The system can tolerate network failures that split communication between nodes.

**Key Points:**
- **Fault Tolerance:** The system can handle network disruptions.
- **Independence:** Nodes in different partitions can operate independently.
- **Trade-off:** Ensuring partition tolerance often means sacrificing some consistency or availability.

**Example:**
In a distributed database with partition tolerance, if a network partition occurs, the system continues to operate, but different partitions might have different views of the data until the partition is resolved.

## CAP Theorem in Practice

### Trade-offs

The CAP theorem implies that in the presence of a network partition, a distributed system can choose either Consistency or Availability, but not both. This leads to different design choices:

- **CP (Consistency and Partition Tolerance):** The system prioritizes consistency and partition tolerance over availability. During a partition, the system may become unavailable to ensure consistent data.
  - **Example:** HBase, MongoDB (with appropriate configurations)
  
- **AP (Availability and Partition Tolerance):** The system prioritizes availability and partition tolerance over consistency. During a partition, the system remains available but may serve inconsistent data.
  - **Example:** Cassandra, Couchbase

- **CA (Consistency and Availability):** This combination is achievable only in the absence of network partitions, which is impractical for distributed systems. Hence, real-world systems must make trade-offs between CP and AP.

### Examples of NoSQL Databases and Their CAP Properties

| Database   | CAP Preference | Description                                                      |
|------------|----------------|------------------------------------------------------------------|
| Cassandra  | AP             | Prioritizes availability and partition tolerance, eventual consistency. |
| MongoDB    | CP             | Prioritizes consistency and partition tolerance, configurable consistency levels. |
| Couchbase  | AP             | Prioritizes availability and partition tolerance, eventual consistency. |
| HBase      | CP             | Prioritizes consistency and partition tolerance, strong consistency. |
| Redis (Cluster Mode) | CP             | Prioritizes consistency and partition tolerance, strong consistency. |

## Indexing in NoSQL Databases

### Purpose of Indexing

Indexing in NoSQL databases is used to improve the speed of data retrieval operations. An index is a data structure that allows the database to quickly locate records without having to scan the entire dataset.

### Types of Indexes

#### Primary Indexes

- **Description:** Created on the primary key of a document. Every document in the collection is indexed by the primary key.
- **Use Cases:** Fast lookups based on the primary key.

#### Secondary Indexes

- **Description:** Created on fields other than the primary key. These indexes allow queries based on non-primary key attributes.
- **Use Cases:** Queries that filter or sort by fields other than the primary key.

### Indexing Strategies

#### Compound Indexes

- **Description:** Indexes that cover multiple fields in a document.
- **Use Cases:** Queries that filter or sort by multiple fields.

#### Sparse Indexes

- **Description:** Indexes that include only documents that contain the indexed field.
- **Use Cases:** Fields that are not present in all documents.

#### TTL Indexes

- **Description:** Time-to-live indexes automatically remove documents after a specified period.
- **Use Cases:** Session data, cache entries, and other temporary data.

## Conclusion

The CAP theorem provides a foundational understanding of the trade-offs involved in designing distributed data systems. By carefully considering the requirements of your application, such as the need for consistency, availability, and fault tolerance, you can choose the appropriate NoSQL database that aligns with your specific use cases.

No

SQL databases offer a variety of models and trade-offs that can be leveraged to build highly scalable and performant applications. Understanding the characteristics and limitations of each type is essential for making informed decisions. Proper indexing strategies can further enhance performance, making data retrieval operations more efficient.

## Further Reading

- [CAP Theorem - Wikipedia](https://en.wikipedia.org/wiki/CAP_theorem)
- [Designing Data-Intensive Applications by Martin Kleppmann](https://example.com)
- [The CAP FAQ](https://example.com)
- [NoSQL Databases Explained](https://example.com)
- [Comparing NoSQL Database Types](https://example.com)
- [MongoDB Indexing Strategies](https://example.com)
- [Cassandra Indexing Explained](https://example.com)

---

Feel free to modify this template to better fit your specific requirements or to add more examples and explanations.