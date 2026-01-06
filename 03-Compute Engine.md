

# 💻 Topic: Compute Engine (GCE) & Virtual Machines

**Simple Definition:** Google Compute Engine (GCE) is Google's **IaaS** (Infrastructure as a Service) offering. You are renting a raw server (Virtual Machine).

*   **You manage:** The Operating System (Windows/Linux), patches, software installation, and security updates.
*   **Google manages:** The hardware, electricity, and internet connection.

---

## 1. Machine Families (The "Hardware Menu")
When you create a VM, you must choose how powerful it is (CPU & RAM). Google groups these into "Families."

| Family | Name | Best For... | Analogy |
| :--- | :--- | :--- | :--- |
| **General Purpose** | **E2, N1, N2** | Web servers, small databases, dev environments. Most common choice. | **The Toyota Camry.** Reliable, good for everyday driving. |
| **Compute Optimized** | **C2** | High-performance computing, Video Encoding, Gaming servers. (Fast CPU). | **The Sports Car.** Built for speed. |
| **Memory Optimized** | **M1, M2** | Huge in-memory databases (SAP HANA). Large RAM requirements (up to 12TB!). | **The 18-Wheeler Truck.** Heavy lifting. |
| **Accelerator Optimized** | **A2** | Machine Learning, AI. These come with **GPUs** attached. | **The Rocket Ship.** Specialized tech. |

> **ACE Exam Tip:**
> *   If the question asks for "Best balance of price and performance," choose **General Purpose (E2/N2)**.
> *   If the question mentions "Machine Learning" or "Training Models," look for **GPUs (Accelerator Optimized)**.

---

## 2. Disks & Storage (Where data lives)
A VM needs a hard drive. In GCP, these are network-attached drives called **Persistent Disks**.

### A. Boot Disk
*   Contains the Operating System (Linux/Windows).
*   Every VM must have one.

### B. Persistent Disk Types (The Speed/Cost Trade-off)
1.  **Standard Persistent Disk (HDD):** Old school spinning magnetic drives. Cheap, slow. Use for backups or rarely accessed data.
2.  **Balanced Persistent Disk (SSD):** The default. Good mix of speed and cost.
3.  **SSD Persistent Disk:** Very fast. Use for production apps and databases.
4.  **Extreme Persistent Disk:** Insanely fast. Use for high-end database workloads (Oracle/SAP).

### C. Local SSD (⚠️ Important Exam Topic)
*   **What is it?** A disk physically attached to the server (not over the network).
*   **Speed:** Incredibly fast.
*   **The Catch (Ephemeral):** It is **temporary**. If you stop the VM, **data on Local SSD is wiped instantly.**
*   **Use Case:** Cache, Scratch processing (data you can afford to lose). **Never** store database records here.

---

## 3. The Lifecycle of a VM
You pay based on the state of the VM.

1.  **Running:** The VM is on.
    *   *Cost:* You pay for CPU + RAM + Disk.
2.  **Stopped:** You shut it down (like turning off your laptop).
    *   *Cost:* You **stop** paying for CPU/RAM. You **continue** paying for the Disk (because the data is still sitting there).
    *   *Exam Trick:* To stop paying for the disk, you must delete the VM or the disk.
3.  **Deleted:** The VM is gone.
    *   *Cost:* $0.
4.  **Reset:** Like holding the power button on a PC. It reboots. The data in memory (RAM) is lost, but the disk is safe.

---

## 4. Spot VMs (Formerly Preemptible VMs)
This is Google's "Clearance Sale."

*   **Concept:** Google has unused servers sitting idle. They rent them to you at a massive discount (60-91% off).
*   **The Risk:** If Google needs the server back, they will terminate your VM with only **30 seconds warning**.
*   **Use Case:** Batch processing, rendering videos, calculations that can be paused and restarted.
*   **Exam Rule:** **Never** use Spot VMs for:
    *   Databases.
    *   Your main company website.
    *   Anything that must stay online 24/7.

---

## 5. Images vs. Snapshots
How do you save and replicate VMs?

*   **Image:** A blueprint for *creating* new VMs.
    *   *Public Images:* Provided by Google (Ubuntu 20.04, Windows Server 2019).
    *   *Custom Images:* You configure a VM (install Web Server + App), then save it as a Custom Image. You use this image to launch 100 identical copies.
*   **Snapshot:** A backup of a specific disk at a specific point in time.
    *   *Incremental:* If you take a snapshot today (10GB) and another tomorrow (12GB), the second snapshot only stores the *new* 2GB. This saves money.

---

## 6. Accessing the VM (SSH)
How do you log in?

*   **Linux:** Uses **SSH** (Secure Shell). Key-based authentication.
*   **Windows:** Uses **RDP** (Remote Desktop Protocol). Username/Password.
*   **OS Login:** The Google-recommended way to manage SSH access using IAM roles instead of managing raw SSH keys manually.

### ⚠️ Exam Topic: Identity-Aware Proxy (IAP) for TCP Forwarding
*   **Problem:** You have a VM in a private network. It has NO Public IP address. How do you SSH into it from your laptop?
*   **Wrong Answer:** Give it a public IP (Security risk!).
*   **Wrong Answer:** Use a Bastion Host (Old school, hard to manage).
*   **Correct Answer:** Use **IAP (Identity-Aware Proxy)**. It creates a secure tunnel through Google's cloud to your VM using your IAM permissions.

---

## 7. Startup & Shutdown Scripts
*   **Startup Script:** A snippet of code (Bash or PowerShell) that runs automatically every time the VM boots up.
    *   *Use Case:* Installing Apache/Nginx automatically when the VM is created.
*   **Shutdown Script:** Runs right before the VM turns off.
    *   *Use Case:* Copying logs to Cloud Storage before the machine dies.

---

# 📝 Summary Checklist for Exam

1.  **Stopped VM Cost:** You still pay for the **Disk**, even if CPU usage is zero.
2.  **Local SSD:** Fast but **Ephemeral** (Data dies on stop).
3.  **Spot/Preemptible VMs:** Cheap, but can die anytime. Good for batch jobs.
4.  **IAP:** The secure way to SSH into private VMs (No public IP needed).
5.  **Custom Image:** Best way to scale. (Don't install software manually on 100 VMs; make an image and copy it).
6.  **Scopes:** Old way of permission handling. **Service Accounts** are the new/correct way to give VMs permissions.

