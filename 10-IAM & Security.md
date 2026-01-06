
# 🏛️ Topic 1: Resource Hierarchy (The "Map")

Before you understand permissions, you must understand *where* those permissions live. Google Cloud organizes resources like a file system on your computer.

### 1. The Structure (Top to Bottom)
1.  **Organization (Root Node):** Represents your company (e.g., `google.com`).
    *   *Role:* Policies set here apply to **everything** in the company.
2.  **Folders:** Optional grouping mechanism.
    *   *Use Case:* Departments (HR, Engineering) or Environments (Prod, Test).
3.  **Projects:** The most important container.
    *   **Trust Boundary:** Resources belong to a project. Billing belongs to a project. APIs are enabled per project.
4.  **Resources:** The actual items (VMs, Buckets, Databases).

### 2. The Golden Rule: Inheritance
Permissions flow **down**.
*   **Scenario:** You give User Bob the "Owner" role at the **Organization** level.
*   **Result:** Bob is now the Owner of **every** folder, **every** project, and **every** resource in the entire company.
*   **The Trap:** You **cannot** block this lower down. You cannot say "Bob is Owner of the Org, but deny him access to Project X."
*   **ACE Exam Strategy:** Always grant permissions at the **lowest possible level** (e.g., give Bob access to just the specific Project he works on, not the whole Folder).

---

# 🔑 Topic 2: IAM Core Concepts

**The Equation:**
> **"Who"** can do **"What"** on **"Which Resource"**?

### 1. Principal (The "Who")
The entity requesting access.
*   **Google Account:** A specific person (`alice@gmail.com`).
*   **Service Account:** A non-human ID for applications.
*   **Google Group:** A collection of users (`dev-team@google.com`).
    *   **Best Practice:** **Always assign roles to Groups**, not individual users. If Alice leaves the company, you just remove her from the Group. You don't have to hunt down every policy she was attached to.

### 2. Role (The "What")
A collection of permissions.
*   **Primitive Roles (Basic):** *Legacy/Old.*
    *   *Viewer:* Read-only.
    *   *Editor:* Read + Write + Modify.
    *   *Owner:* Editor + Manage Billing/Permissions.
    *   *Exam Rule:* **Avoid these.** They are too broad.
*   **Predefined Roles:** *Google Managed.*
    *   Specific to a service.
    *   *Examples:* `Storage Object Viewer`, `Compute Instance Admin`, `BigQuery User`.
    *   *Exam Rule:* **Use these** for standard job functions.
*   **Custom Roles:** *User Managed.*
    *   You hand-pick permissions (e.g., `compute.instances.start` but NOT `compute.instances.delete`).
    *   *Use Case:* When Predefined roles are still too powerful for your strict security needs.

### 3. Policy (The Binding)
The document that connects the **Principal** to the **Role**.
*   *Action:* You "Bind" the `dev-team` group to the `Storage Admin` role on `Project A`.

### 4. Principle of Least Privilege
This is the #1 Security concept for the exam.
*   **Definition:** Give a user exactly the permissions they need to do their job, and **no more**.
*   *Scenario:* A user needs to upload files to a bucket.
*   *Bad:* Give them `Editor` role on the Project. (Now they can delete VMs too!)
*   *Good:* Give them `Storage Object Creator` on that specific bucket.

---

# 🤖 Topic 3: Service Accounts (Non-Humans)

**Simple Definition:** An identity used by a generic "application" or "virtual machine" instead of a person.

### 1. Usage
*   You have a VM running a script that copies files to Cloud Storage.
*   You do **not** put your personal Gmail password in the script.
*   You assign a **Service Account** to the VM. The VM uses this identity to authenticate.

### 2. Authentication Methods
*   **Internal (Attached):** If running on GCP (Compute Engine, Cloud Run), the keys are managed automatically by Google. You don't see them.
*   **External (Keys):** If you have code running on your *laptop* or *on-premise* server that needs to talk to GCP, you generate a **Service Account Key** (a JSON file).
    *   *Security Risk:* If you lose this JSON file, anyone can use it. **Never** check these into GitHub.

### 3. Scopes vs. IAM (Exam Trap)
*   **Access Scopes:** An old way of limiting VM access (e.g., "Allow full access to all Cloud APIs" checkbox).
*   **IAM Roles:** The modern way.
*   **The Rule:** If you combine them, the **most restrictive** one wins.
    *   *Example:* IAM says "You are Admin." Scopes say "Read Only." -> **Result: Read Only.**
    *   *Exam Tip:* The recommended setup is "Allow Full Access" in Scopes, and then use **IAM Roles** to restrict access.

---

# 🔒 Topic 4: Encryption (Data Protection)

How does Google protect your data from being read by bad guys?

### 1. Default Encryption
*   **Fact:** Google encrypts **all** data at rest and in transit by default. You do not need to do anything. Even if someone steals the physical hard drive from Google's data center, they cannot read it.

### 2. Cloud KMS (Key Management Service)
Sometimes "Default" isn't enough (due to laws or internal policies). You need control over the "Keys" that lock the data.

*   **Google-Managed Keys (Default):** Google creates the key, rotates it, and stores it. You just use the service.
*   **CMEK (Customer-Managed Encryption Keys):**
    *   You create the key in Cloud KMS.
    *   You control the rotation.
    *   **The Kill Switch:** If you disable/delete the key, **the data is effectively deleted** (cryptoshredding). Google can no longer read it.
    *   *Use Case:* Financial/Health compliance where you need to prove you control the access.
*   **CSEK (Customer-Supplied Encryption Keys):**
    *   You generate the key on your own laptop.
    *   You send the raw key to Google *with* the data upload.
    *   Google uses it once to encrypt and then **forgets** the key.
    *   *Use Case:* Extreme paranoia. Google never stores your key. If you lose the key, the data is lost forever.

---

# 📝 Security Summary Checklist for Exam

1.  **Hierarchy:** Org -> Folder -> Project -> Resource.
2.  **Inheritance:** You cannot block permission lower down if granted higher up.
3.  **Least Privilege:** Always choose the most restrictive role possible.
4.  **Service Accounts:** Use these for VMs/Apps. Manage permissions via IAM.
5.  **CMEK:** You manage the key in Google Cloud (KMS).
6.  **CSEK:** You bring the raw key from home.

---

### 🎉 Congratulations!
You have now reviewed **detailed structured notes** for the entire ACE syllabus:
1.  **Fundamentals**
2.  **Geography**
3.  **Compute**
4.  **Storage**
5.  **Databases**
6.  **Networking**
7.  **Operations**
8.  **Security/IAM**


