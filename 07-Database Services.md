

# 📊 Category 1: Relational Databases (SQL)
*Structure:* Think of Excel sheets (Rows and Columns). Strict rules. Data is linked (Relations).
*Language:* You talk to them using **SQL**.

## 1. Cloud SQL
**Simple Definition:** Fully managed versions of the traditional databases you know and love.
*   **Engines Supported:** MySQL, PostgreSQL, SQL Server.
*   **Scale:** Vertical Scaling (Make the machine bigger). It has a limit (e.g., ~64TB storage).
*   **Scope:** **Regional Service**. (Great for apps in one country).
*   **Use Case:** WordPress, E-commerce, ERP, standard business applications.
*   **Exam Keyword:** "Lift and shift existing MySQL/Postgres," "Web Frameworks."

## 2. Cloud Spanner
**Simple Definition:** Imagine if Cloud SQL drank a magic potion and became infinite.
*   **The "Impossible" Feat:** It provides **SQL** (Relations) + **Global Scale** (Horizontal Scaling).
*   **Scope:** **Global Service**. You can have nodes in US, Europe, and Asia, and they all stay perfectly synced (Strong Consistency).
*   **Cost:** Very Expensive.
*   **Use Case:** Global banking systems, massive inventory management where data must be accurate globally instantly.
*   **Exam Keyword:** "Global Scale," "Horizontal Scaling with SQL," "Strong Consistency."

---

# 📄 Category 2: NoSQL Databases
*Structure:* Flexible. JSON documents, Key-Value pairs. No strict "Schema."
*Scale:* Built to handle massive amounts of data and speed.

## 3. Firestore (formerly Datastore)
**Simple Definition:** A serverless database for application development.
*   **Structure:** Document Store (looks like JSON).
*   **Key Feature:** **Real-time Sync**. If one user updates data, it instantly updates on the screens of all other users without refreshing.
*   **Modes:**
    *   *Native Mode:* For mobile/web apps.
    *   *Datastore Mode:* For legacy server projects.
*   **Use Case:** Mobile Apps, User Profiles, Game Leaderboards, Product Catalogs.
*   **Exam Keyword:** "Mobile/Web Backend," "Offline support," "XML/JSON."

## 4. Cloud Bigtable
**Simple Definition:** A wide-column NoSQL database designed for **heavy writes**.
*   **Structure:** It’s like a spreadsheet with infinite rows.
*   **Performance:** Designed for **IoT (Internet of Things)** and AdTech. Can handle millions of writes per second.
*   **Compatibility:** Compatible with **Apache HBase**.
*   **The Catch:** It is hard to search. You can only search by one thing: The "Row Key." You cannot do complex queries like "Show me all users named John."
*   **Use Case:** Storing sensor data from millions of thermostats, Financial tick data.
*   **Exam Keyword:** "High Throughput," "IoT," "Time-series data," "HBase API," "10TB+ of data."

---

# ⚡ Category 3: In-Memory (Caching)

## 5. Memorystore
**Simple Definition:** Extremely fast temporary storage (RAM).
*   **Engines:** Redis and Memcached.
*   **Use Case:** Your database is too slow. You put Memorystore *in front* of Cloud SQL. When a user asks for data, you check Memorystore first (Sub-millisecond speed).
*   **Exam Keyword:** "Sub-millisecond latency," "Cache," "Redis."

---

# 📈 Category 4: Analytics (Data Warehouse)

**Crucial Distinction:**
*   **OLTP (Transactional):** The databases above (SQL, Firestore) are for *running* the app (Writing orders, reading profiles).
*   **OLAP (Analytical):** This category is for *analyzing* the data later (Business Intelligence).

## 6. BigQuery
**Simple Definition:** A serverless Data Warehouse.
*   **How it works:** You dump petabytes of data into it. You run a SQL query. It scans 1,000,000 rows in 2 seconds.
*   **Architecture:** It separates Compute (Analysis) from Storage (Disk). You pay for storage (cheap) and queries (per TB scanned).
*   **Use Case:** "How many shoes did we sell last year?" "Marketing Analytics."
*   **Exam Keyword:** "Data Warehouse," "Analytics," "SQL interface for petabytes," "Business Intelligence (BI)."

---

# 🧠 The "Database Decision Tree" (Memorize This!)

The ACE exam asks you to pick the right DB. Follow this logic:

**Q1: Do you need to use SQL (Relational)?**
*   **Yes:**
    *   Is it local/regional (under a few TBs)? -> **Cloud SQL**.
    *   Does it need to be Global (Unlimited scale)? -> **Cloud Spanner**.
    *   Is it for Analytics/Warehousing (Not live app traffic)? -> **BigQuery**.
*   **No (NoSQL):**
    *   Is it for a Mobile/Web App (Documents/JSON)? -> **Firestore**.
    *   Is it for heavy ingestion/IoT (Millions of writes/sec)? -> **Bigtable**.
    *   Is it just a Cache (Key-Value in RAM)? -> **Memorystore**.

---

# 📝 Comparison Summary

| Service | Type | Capacity | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Cloud SQL** | Relational (SQL) | ~60 TB | Standard Web Apps, ERP, CMS (Regional). |
| **Spanner** | Relational (SQL) | Petabytes | **Global** Apps, Banking, Horizontal SQL. |
| **Firestore** | NoSQL (Doc) | Auto-scale | **Mobile Apps**, Real-time sync, User Profiles. |
| **Bigtable** | NoSQL (Wide) | Petabytes | **IoT**, AdTech, High Write Throughput. |
| **BigQuery** | Warehouse (SQL) | Exabytes | **Analytics**, History, Reporting. |
| **Memorystore** | In-Memory | GBs/TBs | **Caching** to speed up DBs. |

