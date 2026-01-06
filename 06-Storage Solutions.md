

To understand this for the ACE exam, you must understand the **Three Types of Storage**:
1.  **Block Storage:** Like a hard drive. You format it (NTFS/ext4) and install an OS. (Persistent Disks, Local SSD).
2.  **File Storage:** Like a shared network folder. Multiple computers access it at once. (Filestore).
3.  **Object Storage:** Like a giant bucket for blobs of data (Images, Videos, Backups). No folders, just keys. (Cloud Storage).

---

# 💽 Topic 1: Persistent Disks (Block Storage)

**Simple Definition:** This is the standard "Hard Drive" for your Virtual Machine. It connects to your VM over the network (Network Attached Storage).

### 1. Key Characteristics
*   **Independence:** The disk is separate from the VM. If you delete the VM, you can choose to keep the disk. You can detach a disk from VM A and attach it to VM B.
*   **Performance:** Performance scales with size. A 1000GB disk is faster than a 10GB disk.
*   **Encryption:** Everything is encrypted by default.

### 2. Types of Disks
*   **Standard (HDD):** Magnetic spinning platter. Cheap. Backup/Archive.
*   **Balanced (SSD):** The default. Good price/performance.
*   **SSD (Performance):** Fast. For Databases.
*   **Extreme:** For massive SAP/Oracle workloads.

### 3. Zonal vs. Regional Disks (Exam Critical)
*   **Zonal Persistent Disk:** Lives in *one* zone (e.g., `us-central1-a`). If zone A fails, you can't access the data until it comes back.
*   **Regional Persistent Disk:** Replicates data to *two* zones in the same region (e.g., `a` and `b`).
    *   *Use Case:* High Availability (HA) databases. If Zone A dies, the VM in Zone B can instantly mount the disk and keep working.

### ⚠️ ACE Exam Rules:
*   **Resizing:** You can **increase** the size of a disk while the VM is running (no downtime). You can **never decrease** the size.
*   **Multi-Writer:** Generally, a Persistent Disk can only be attached to **one** VM at a time in Read/Write mode. (Exception: Specialized "Multi-writer" mode for Oracle RAC, but usually the answer is "No, use Filestore").

---

# ⚡ Topic 2: Local SSDs

**Simple Definition:** A solid-state drive that is **physically attached** to the server hardware where your VM is running. It is NOT over the network.

### 1. Speed vs. Reliability
*   **Speed:** It is incredibly fast (Higher IOPS and lower latency than Persistent Disks).
*   **Reliability:** It is **Ephemeral** (Temporary).

### 2. The "Data Loss" Rule
*   **Reboot:** Data is safe.
*   **Live Migration (Maintenance):** Data is safe (Google moves the VM and data to a new host alive).
*   **Stop/Shutdown:** **Data is LOST.** The moment you stop the instance, the Local SSD is wiped.

### 3. Use Cases
*   **Cache:** Temporary data.
*   **Scratch Processing:** Data you can regenerate easily.
*   **NoSQL Databases (Cassandra/MongoDB):** These apps manage their own replication, so they use Local SSD for raw speed and replicate data to other nodes for safety.

---

# 📂 Topic 3: Filestore

**Simple Definition:** A fully managed **NFS (Network File System)** server. Think of it as a "Shared Network Drive" or "NAS".

### 1. The Main Problem it Solves
You have 50 Linux VMs (Web Servers). They all need to read and write to the *exact same* `/images` folder at the *exact same* time.
*   *Persistent Disks* cannot do this (Single writer).
*   *Filestore* CAN do this.

### 2. Key Features
*   **Protocol:** Uses NFSv3 (Standard Linux protocol).
*   **Performance Tiers:** Basic (HDD), Basic (SSD), High Scale (Fast), Enterprise (Critical).
*   **Fully Managed:** You don't set up an OS or manage drives. You just get an IP address (e.g., `10.0.0.5`) and mount it on your VMs.

---

# ☁️ Topic 4: Cloud Storage (GCS)

**Simple Definition:** **Object Storage**. It is not a file system. It is a place to store "Immutable Blobs" (Files that don't change often, like photos, videos, backups, static websites).

### 1. Structure
*   **Bucket:** The container. Must have a globally unique name (e.g., `gs://my-company-backups`).
*   **Object:** The file inside the bucket.

### 2. Storage Classes (The #1 Storage Topic on Exam)
You must choose a class based on how often you access the data.

| Class | Access Frequency | Availability | Cost | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Standard** | Frequently (Hot data) | Highest | High Storage / Low Access Fee | Serving website images, streaming videos, hot data. |
| **Nearline** | Once a month | High | Lower Storage / Moderate Access Fee | Backups you might need soon. |
| **Coldline** | Once a quarter (90 days) | Medium | Low Storage / High Access Fee | Disaster Recovery (DR) backups. |
| **Archive** | Once a year (365 days) | Lowest | Lowest Storage / Highest Access Fee | Regulatory logs (Tax records) you keep for 7 years. |

> **ACE Exam Tip:** If a question asks for the "Most cost-effective" storage for data accessed "Once a year," choose **Archive**. If they access it "Daily," choose **Standard**.

### 3. Object Versioning
*   If you enable Versioning, GCS keeps a history of file changes.
*   *Example:* You upload `report.pdf`. Then you upload a *new* `report.pdf`. GCS keeps both.
*   *Warning:* This increases cost (you pay for both versions).

### 4. Lifecycle Management
*   You can write automatic rules to save money.
*   *Example Rule:* "If an object is older than 30 days, move it to Coldline. If it is older than 365 days, Delete it."
*   *Exam Scenario:* "How do you automate cost savings for logs?" -> **Set a Lifecycle Policy.**

---

# 📝 Decision Tree: Which Storage to Pick?

The exam will give you a scenario. Use this logic:

**Q1: Is the data structured (SQL/Tables)?**
*   **Yes** -> (Go to Database module - Cloud SQL/Spanner).
*   **No (Files/Blobs)** -> Go to Q2.

**Q2: Does it need to be accessed by a Virtual Machine as a drive?**
*   **Yes** -> Go to Q3.
*   **No (Accessible via API/Internet)** -> **Cloud Storage (GCS)**.

**Q3: Do multiple VMs need to write to it at the same time?**
*   **Yes** -> **Filestore** (NFS).
*   **No (Single VM)** -> Go to Q4.

**Q4: Does the data need to survive a shutdown?**
*   **Yes** -> **Persistent Disk**.
*   **No (Temporary/Cache/Max Speed)** -> **Local SSD**.

---

# 🧠 Quick Summary Table

| Service | Type | Shared by VMs? | Persists after Stop? | Best For... |
| :--- | :--- | :--- | :--- | :--- |
| **Persistent Disk** | Block | No (Usually) | Yes | Boot disks, Databases. |
| **Local SSD** | Block | No | **NO** | High-speed cache, scratch data. |
| **Filestore** | File (NFS) | **Yes** | Yes | Shared folders, CMS, Legacy apps. |
| **Cloud Storage** | Object | N/A (HTTP) | Yes | Backups, Images, Global access. |
