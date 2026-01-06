
# ☁️ Module 1: What is Cloud Computing?

**Simple Definition:** Instead of buying a computer and keeping it in your basement (On-premise), you rent a computer from someone else (Google) over the internet. You only pay for what you use.

### 1. The Financial Shift: CapEx vs. OpEx
*   **CapEx (Capital Expenditure):** *The Old Way.* Spending a lot of money upfront to buy servers, cooling, and buildings before you even start.
    *   *Downside:* If you don't use it, you wasted money.
*   **OpEx (Operational Expenditure):** *The Cloud Way.* Paying for services as you use them (Pay-as-you-go).
    *   *Benefit:* No upfront cost. You can stop paying the moment you stop using it.

### 2. Service Models (The "Pizza" Analogy)
How much do you manage vs. how much does Google manage?

| Model | Full Name | Simple Concept | Analogy (Pizza) | Example |
| :--- | :--- | :--- | :--- | :--- |
| **IaaS** | Infrastructure as a Service | You rent the raw hardware (Virtual Machine). You install the OS and App. | You buy frozen pizza and bake it in your oven. | **Compute Engine** (VMs) |
| **PaaS** | Platform as a Service | You write the code. Google manages the hardware and OS updates. | You order pizza delivery. (You just eat). | **App Engine, Cloud Functions** |
| **SaaS** | Software as a Service | You just use the software. No code, no hardware management. | You go to a restaurant. | **Gmail, Google Drive** |

> **ACE Exam Tip:** If a question asks for "Maximum control over the OS," choose **IaaS**. If it asks to "Focus only on code and let Google handle scaling," choose **PaaS** or **Serverless**.

---

# 🌍 Module 2: GCP Global Infrastructure

You need to know where your data lives physically.

### 1. Regions
*   **Definition:** A specific geographical location (e.g., `us-central1` in Iowa, `asia-south1` in Mumbai).
*   **Latency:** You pick a region close to your users to make the app faster for them.
*   **Availability:** Regions are independent. If `us-central1` goes down (rare), `us-east1` stays up.

### 2. Zones
*   **Definition:** A deployment area *within* a region. Think of it as a specific building or data center.
*   **Naming:** `us-central1-a`, `us-central1-b`, `us-central1-c`.
*   **The Golden Rule:** A Zone is a single point of failure.
*   **High Availability (HA):** To make an app "High Availability," you must deploy it across **multiple zones** (e.g., one VM in Zone A, one in Zone B).

### 3. Edge Locations (Points of Presence)
*   **Definition:** These are not full data centers. They are small locations all over the world used for caching content.
*   **Use Case:** Google Cloud CDN (Content Delivery Network) uses these to serve images/video quickly to users.

> **ACE Exam Tip:**
> *   **Zonal Resource:** Lives in one zone (e.g., A VM instance). If zone fails, it dies.
> *   **Regional Resource:** Lives across zones (e.g., A Static IP address, App Engine).
> *   **Global Resource:** Available everywhere (e.g., Images, Network configuration).

---

# 🏢 Module 3: The Resource Hierarchy

How Google organizes your stuff. Think of it like a company file system.

**Order (Top to Bottom):**
1.  **Organization** (The Company)
2.  **Folders** (The Departments, e.g., HR, IT)
3.  **Projects** (The actual work buckets)
4.  **Resources** (The VMs, Databases, Storage Buckets)

### Detailed Breakdown:
1.  **Organization Node:** The root node. Policies set here apply to *everything* below it.
2.  **Folders:** Optional. Used to group projects. You can put folders inside folders.
3.  **Projects:** **(Most Important)**
    *   Everything (VMs, Storage) *must* belong to a project.
    *   **Billing** is enabled at the Project level.
    *   **APIs** are enabled at the Project level.
    *   **Project Identifiers:**
        *   *Project Name:* Human readable, you choose it, not unique (e.g., "My App").
        *   *Project ID:* Globally unique, you choose it (can't change later). Used in code/CLI.
        *   *Project Number:* Globally unique, assigned by Google.
4.  **Resources:** The actual services you pay for.

> **ACE Exam Tip:** Policies are **Inherited**. If you give a user "Owner" access at the Organization level, they are an Owner of *every* project and resource inside that organization. You cannot restrict access lower down if it is granted higher up.

---

# 🔐 Module 4: IAM (Identity and Access Management)

This is the security guard. It answers: **"Who can do what on which resource?"**

### 1. The Three Pillars
1.  **Principal (The Who):** The entity requesting access.
    *   *Google Account:* Individual person (gmail.com).
    *   *Google Group:* A collection of people. **Best Practice:** Always apply permissions to Groups, not individuals.
    *   *Service Account:* A non-human account for applications (e.g., a VM needs to talk to a Database).
2.  **Role (The What):** A collection of permissions (e.g., "Can read files", "Can delete files").
3.  **Policy (The Binding):** The glue. You create a policy that says: "User A (Principal) has Editor Role (Role) on Project X."

### 2. Types of Roles (Crucial for Exam)
*   **Primitive Roles (Basic):** *The old way.* Too broad.
    *   *Viewer:* Read-only.
    *   *Editor:* Read, Write, Change state.
    *   *Owner:* Editor + Manage permissions/billing.
    *   **Exam Rule:** Avoid using these in production. Follow the **Principle of Least Privilege**.
*   **Predefined Roles:** Managed by Google. Specific to a service.
    *   Examples: `Storage Object Viewer` (Can only look at files), `Compute Admin` (Can only manage VMs).
    *   **Exam Rule:** Use these for standard job functions.
*   **Custom Roles:** You pick specific permissions one by one. Use this if Predefined roles don't fit your needs.

### 3. Service Accounts
*   They look like emails: `app-name@project-id.iam.gserviceaccount.com`.
*   They use **Keys** (cryptographic keys) to authenticate, not passwords.
*   **Default Service Account:** Created automatically when you make a VM. It has Editor access (too powerful, be careful).

---

# 💻 Module 5: Interacting with GCP

How do you actually tell Google to do things?

1.  **Google Cloud Console:** The Website (GUI). Good for beginners and visualizing things.
2.  **Cloud Shell:**
    *   A Linux terminal available right in your browser.
    *   It is a temporary VM (5GB storage).
    *   It has the Google tools (`gcloud`, `kubectl`, `terraform`) pre-installed.
    *   **ACE Exam Tip:** If a question asks "How to quickly run a command without installing anything," the answer is **Cloud Shell**.
3.  **Cloud SDK (Software Development Kit):**
    *   Tools you install on your *laptop*.
    *   `gcloud`: The main command line tool for GCP.
    *   `gsutil`: For Cloud Storage.
    *   `bq`: For BigQuery.

---

# 💰 Module 6: Billing & Management

### 1. Billing Account
*   The entity that actually pays (linked to a Credit Card or Bank).
*   One Billing Account can pay for **multiple Projects**.
*   A Project can only have **one** Billing Account.

### 2. Budgets & Alerts
*   **Budget:** You set a target amount (e.g., $500).
*   **Alert:** GCP emails you when you hit 50%, 90%, or 100% of your budget.
*   **Important:** Alerts just send emails. They **do not** stop the services. To stop services automatically, you need to write code (Cloud Functions) triggered by the alert.

---

# 📝 Quick Summary Checklist for Beginners

1.  **IaaS:** I manage OS (VMs). **PaaS:** Google manages OS (App Engine).
2.  **Zone:** A data center. **Region:** A collection of zones.
3.  **Hierarchy:** Org -> Folder -> Project -> Resource.
4.  **Project:** The center of the world (Billing and APIs live here).
5.  **IAM:** Principal + Role = Policy.
6.  **Principle of Least Privilege:** Only give the exact permission needed (don't give "Editor" if "Storage Viewer" is enough).
7.  **Cloud Shell:** Command line in the browser.

This structure covers 100% of the "Cloud Fundamentals" required to start studying the specific services for the ACE exam. Once you grasp this, you are ready to learn about Compute Engine!