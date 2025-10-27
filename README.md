# 🧠 System Design Cheatsheet (Explained for Everyone)

**By Mohammad Azam**\


---

System Design might sound intimidating, but once you understand the core building blocks, it’s like planning a city — roads (networks), houses (servers), electricity (data flow), and security (authentication). Let’s break down each concept with easy-to-understand examples and relatable Indian analogies.

---

## 🌐 Fundamentals of System Design

### **1. Scalability**

**Definition:** Ability to handle increased load by scaling up (vertical) or out (horizontal).\
**Example:** Like expanding a restaurant — you can add more chefs (vertical) or open more branches (horizontal).

### **2. Availability**

**Definition:** Ensuring the system is operational most of the time, measured by uptime percentage.\
**Example:** If IRCTC’s ticket booking is available 99.9% of the time, it means it’s down for less than 9 hours a year.

### **3. Reliability**

**Definition:** System performs correctly and consistently without failures.\
**Example:** Like your local electricity supply — if it delivers power without fluctuations, it’s reliable.

### **4. Latency vs Throughput**

- **Latency:** Time taken to process one request.
- **Throughput:** Number of requests processed per second.\
  **Example:** A chaiwala (tea vendor) making one cup slowly (high latency) vs. serving 10 cups per minute (high throughput).

### **5. CAP Theorem**

A distributed system can only guarantee **two** of the following at once:

- **Consistency** (same data everywhere)
- **Availability** (system always responsive)
- **Partition Tolerance** (works even if parts of the system fail)

**Example:** During Flipkart’s Big Billion Day, they may prioritize **availability** and **partition tolerance** over **consistency** to handle heavy traffic.

---

## ⚖️ Load Balancing

Distributes traffic evenly across multiple servers.

- **Round Robin:** Requests go one-by-one to each server in a loop (like a waiter serving tables one after another).
- **Least Connections:** Sends new users to the server with the least load.
- **Consistent Hashing:** Keeps users connected to the same server even if others are added/removed (used by WhatsApp, Netflix).
- **IP Hashing:** Routes requests based on user’s IP.

---

## 💾 Caching Strategies

Caches temporarily store data to reduce load on the database.

- **Write-Through:** Writes data to cache and database at the same time (safe but slower).
- **Write-Back:** Writes to cache first, updates the database later (faster but risky if cache fails).

**Eviction Policies:**

- **LRU (Least Recently Used):** Removes items not used recently (like clearing unused WhatsApp chats).
- **LFU (Least Frequently Used):** Removes rarely used data.
- **FIFO (First In, First Out):** Removes oldest items first.

---

## 🧱 Databases

### **SQL (Relational)**

Structured, table-based, best for consistent data (e.g., MySQL, PostgreSQL).\
**Example:** Banking records.

### **NoSQL (Non-Relational)**

Flexible and scalable, stores JSON-like data (e.g., MongoDB, Cassandra).\
**Example:** Social media posts or user profiles.

**Database Scaling:**

- **Vertical (Scaling Up):** Add more CPU/RAM to one machine.
- **Horizontal (Sharding):** Split data across multiple servers.
- **Replication:** Duplicate data for high availability.

---

## 💬 API & Communication

- **REST API:** Uses HTTP methods (GET, POST, PUT, DELETE).\
  *Example:* Swiggy app fetching restaurant lists.
- **GraphQL:** Allows clients to ask for exactly what they need.\
  *Example:* Fetching only restaurant names and ratings.
- **gRPC:** Fast communication using Protobufs.\
  *Used in internal microservices.*
- **WebSockets:** For real-time updates (e.g., live cricket score apps).

---

## 🚦 Rate Limiting & Traffic Control

Prevents abuse or overload.

- **Token Bucket:** Allows a steady rate of requests.
- **Leaky Bucket:** Ensures smooth, controlled flow.
- **Sliding Window:** Limits requests over a specific period.

**Example:** Google limits the number of API calls per second per user.

---

## 📩 Message Queues & Event-Driven Systems

Handle asynchronous communication between services.

- **Kafka:** For high-throughput data streaming.
- **RabbitMQ:** For message-based communication.
- **Pub/Sub Model:** Publishers send events, subscribers listen.\
  *Example:* When you upload a video to YouTube, one service processes it, another generates thumbnails, and another notifies subscribers.

---

## 💽 Storage & File Systems

- **Block Storage:** High-performance storage (e.g., SSDs, EBS).
- **Object Storage:** For unstructured data like images/videos (e.g., AWS S3, Google Cloud Storage).
- **File Storage:** Shared file access (e.g., NFS, SMB).

---

## 🔐 Security Best Practices

- **Authentication:** Verifies who you are (OAuth, JWT, SSO).\
  *Example:* Google login on Zomato.
- **Authorization:** Defines what you can access (roles/permissions).
- **Data Encryption:** Protects sensitive data (using SSL/TLS).
- **DDOS Protection:** Prevents overload by attackers using rate-limiting and CDNs.

---

## 🧩 Observability & Monitoring

- **Logging:** Records system events (e.g., ELK Stack, Splunk).
- **Metrics:** Monitors performance (e.g., Prometheus, Grafana).
- **Tracing:** Tracks requests across services (e.g., Jaeger, Zipkin).

**Example:** During Diwali sales, Flipkart’s monitoring dashboards alert engineers if traffic spikes or a service fails.

---

## 🏁 Final Thoughts

System Design is not about memorizing terms — it’s about understanding trade-offs. Whether you’re building an app like Paytm or a small college project, these principles help you design scalable, reliable, and secure systems.

---

### 📚 Resources to Learn More

- [System Design Primer (GitHub)](https://github.com/donnemartin/system-design-primer)
- [Grokking the System Design Interview](https://www.educative.io/courses/grokking-the-system-design-interview)
- [Awesome Scalability](https://github.com/binhnguyennus/awesome-scalability)

---

*Made with ❤️ for the Indian tech community.*

