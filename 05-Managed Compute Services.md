

**The Philosophy:** With VMs (Compute Engine), you are a **System Administrator**. You have to update Linux, configure firewalls, and install software.
With **Managed Services**, you are just a **Developer**. You give Google your code, and Google handles the servers, scaling, and OS updates. This is often called **Serverless**.

---

# 🚀 Topic 1: App Engine (GAE)

**Simple Definition:** The "Classic" Platform as a Service (PaaS). It is designed for hosting **Websites and Web Applications**.

### 1. Two Environments (The Most Common Exam Question)
App Engine comes in two flavors. You **must** know the difference.

| Feature | **Standard Environment** | **Flexible Environment** |
| :--- | :--- | :--- |
| **Technology** | Runs in a "Sandbox" (Restricted). Specific languages only (Python, Java, Node, Go, PHP). | Runs inside **Docker Containers**. Can run *any* language/library. |
| **Startup Speed** | Milliseconds. Instant. | Minutes. Slower. |
| **Scaling** | **Scales to Zero.** If no one uses it, you pay $0. | **Minimum 1 instance.** Always running. You always pay something. |
| **OS Access** | No access to the underlying OS. | You can SSH into the underlying VM if needed. |
| **Use Case** | Spiky traffic (News sites), Free tier, Standard apps. | Consistent traffic, Custom libraries, Legacy apps requiring OS changes. |

### 2. Key Features
*   **`app.yaml`:** The configuration file where you define settings (URL handlers, instance class).
*   **Traffic Splitting:** You can send 90% of users to Version 1 (Blue) and 10% to Version 2 (Green) to test new features safely. This is built-in!
*   **Versioning:** Every time you upload code, it creates a new "Version." You can instantly roll back to a previous version if you break something.

---

# ⚡ Topic 2: Cloud Functions (GCF)

**Simple Definition:** Functions as a Service (FaaS). Small snippets of code that do **one thing** in response to an **event**.

### 1. The "Glue" of the Cloud
Cloud Functions are rarely used to build full websites. They are used to connect services.
*   *Analogy:* A motion sensor light. It sits in the dark (costs nothing) until someone walks by (Event), then it turns on (Runs code), and turns off immediately.

### 2. Triggers (How they start)
1.  **HTTP Trigger:** A web URL (Webhook).
2.  **Cloud Storage Trigger:** Runs when a file is uploaded (e.g., "User uploads image" -> "Function resizes image").
3.  **Pub/Sub Trigger:** Runs when a message is sent to a topic.
4.  **Firestore Trigger:** Runs when a database record is changed.

### 3. Limitations
*   **Timeouts:** Functions typically time out after 9 minutes (Gen 2 can go longer, but generally used for short jobs).
*   **Stateless:** They don't "remember" things between runs.

---

# 🏃 Topic 3: Cloud Run

**Simple Definition:** Serverless Containers. This is the modern favorite. It combines the flexibility of Docker (like App Engine Flex) with the speed and low cost of Serverless (like App Engine Standard).

### 1. How it works
1.  You package your app in a **Container** (Docker).
2.  You tell Cloud Run to "Run this."
3.  Google gives you an HTTPS URL.
4.  It **scales to zero** (you pay nothing if no one uses it).

### 2. Why choose Cloud Run over App Engine?
*   **Portability:** Since it uses Containers, you can easily move your app to AWS, Azure, or on-premise later. App Engine is proprietary to Google.
*   **No Language Limits:** If you can containerize it, you can run it (C++, Rust, Fortran, Binaries).

---

# ⚓ Topic 4: Google Kubernetes Engine (GKE)

**Simple Definition:** Container Orchestration. If Cloud Run is for running *one* container, GKE is for running *thousands* of containers that need to talk to each other.

*   **Managed Kubernetes:** Kubernetes is open-source software (hard to install). GKE is Google's managed version (easy to install).

### 1. Key Concepts
*   **Cluster:** A group of machines (Nodes) working together.
*   **Pod:** The smallest unit in Kubernetes. A Pod usually contains **one container** (your app).
*   **Node:** The actual VM (Compute Engine) where Pods run.

### 2. Modes of Operation
1.  **Standard Mode:** You manage the underlying Nodes (VMs). You decide "I want 3 nodes with 4GB RAM." You pay for the Nodes even if they are empty.
2.  **Autopilot Mode:** Google manages the Nodes. You just say "Here is my Pod." You pay only for the Pods (CPU/RAM) you use.

---

# 🧠 The "Decision Tree" (Essential for Exam)

The exam will give you a scenario and ask you to pick a compute service. Use this logic flow:

**Q1: Do you want to manage the underlying OS/VMs?**
*   **Yes** -> **Compute Engine** (IaaS).
*   **No** -> Go to Q2.

**Q2: Is your app "Containerized" (Docker)?**
*   **Yes:**
    *   Do you need complex orchestration / microservices talking to each other? -> **GKE**.
    *   Do you want it simple / serverless / HTTP based? -> **Cloud Run**.
*   **No (Just Code):**
    *   Is it a full web application? -> **App Engine**.
    *   Is it a small single-purpose function triggered by an event? -> **Cloud Functions**.

**Q3: (If App Engine) Does it need to scale to zero or run fast?**
*   **Yes** -> **App Engine Standard**.
*   **No (needs custom binaries/VPN/Background threads)** -> **App Engine Flexible**.

---

# 📝 Summary Checklist for Exam

1.  **App Engine Standard:** Specific languages, scales to zero, sandbox.
2.  **App Engine Flex:** Docker-based, always running (min 1 instance), slower start.
3.  **Cloud Functions:** Event-driven (upload a file, trigger a function). Short tasks.
4.  **Cloud Run:** Serverless Containers. Scales to zero. No Ops.
5.  **GKE:** Heavy duty container orchestration. Use for complex microservices.
6.  **Traffic Splitting:** Unique feature of App Engine for Canary testing.
