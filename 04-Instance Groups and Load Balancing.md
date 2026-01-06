
# 🤖 Topic 1: Instance Groups

**Simple Definition:** Instead of managing 10 VMs individually, you treat them as a single unit. It’s like managing a squad of soldiers instead of telling every single soldier what to do.

## 1. Managed Instance Groups (MIGs) - *The "Clone Army"*
This is the most important type for the exam.
*   **Concept:** A group of **identical** VMs based on a single blueprint.
*   **Stateless:** They are designed to be "Stateless." This means you don't save critical data on the VM itself (you save it in a Database or Cloud Storage). If a VM dies, we don't care; we just build a new one.

### Key Features of MIGs:
1.  **Instance Template:** The "Cookie Cutter." You define the machine once (e.g., "Use Linux, install Apache, use E2-Medium CPU"). The MIG uses this template to stamp out copies.
2.  **Auto-Scaling:** The magic.
    *   *Scenario:* It's Black Friday. Traffic spikes.
    *   *Action:* The MIG automatically adds more VMs.
    *   *Result:* Performance stays high.
    *   *Scenario:* Traffic drops at night.
    *   *Action:* The MIG deletes VMs.
    *   *Result:* You save money.
    *   *Triggers:* You scale based on CPU usage (e.g., "If average CPU > 60%, add a VM") or Load Balancer hits.
3.  **Auto-Healing:** The self-repair system.
    *   The MIG performs a **Health Check** (pings the VM constantly).
    *   If a VM stops responding (crashes), the MIG **deletes it and recreates it** automatically. You don't even have to wake up.

### Zonal vs. Regional MIGs
*   **Zonal MIG:** All VMs live in `us-central1-a`. If Zone A fails, the whole application goes down.
*   **Regional MIG:** The MIG spreads VMs across `us-central1-a`, `b`, and `c`. If Zone A fails, the app keeps running in B and C. **(Best for High Availability)**.

---

## 2. Unmanaged Instance Groups - *The "Misfits"*
*   **Concept:** A group of VMs that are **not** identical. You manually pick different existing VMs and group them.
*   **Downside:** No Auto-scaling. No Instance Templates.
*   **Use Case:** Only used for legacy applications that you are lifting-and-shifting to the cloud and cannot easily make "stateless."
*   **Exam Rule:** If the question mentions "Auto-scaling," the answer is **never** Unmanaged Instance Groups.

---

# ⚖️ Topic 2: Cloud Load Balancing

**Simple Definition:** A traffic cop that stands in front of your Instance Group. It receives requests from users and distributes them evenly across your VMs so no single VM gets overwhelmed.

**The "Single IP" Magic:** The Load Balancer gives you **one** static IP address (e.g., 203.0.113.1). You give this IP to your users (DNS). Behind the scenes, Google sends that traffic to 1,000 different VMs.

## 1. The Decision Tree (CRITICAL for Exam)
The exam will describe a scenario and ask "Which Load Balancer should you choose?" Use this logic:

### Question 1: Is the traffic coming from the Internet or Internal?
*   **Internal:** Traffic is between your Database and your App (inside Google Cloud).
    *   *Choose:* **Internal Load Balancer**.
*   **External:** Traffic is coming from users on the public internet.
    *   *Choose:* **External Load Balancer**.

### Question 2: What type of traffic is it? (Layer 7 vs Layer 4)
*   **HTTP / HTTPS (Layer 7):** This is for Websites/APIs. The Load Balancer looks at the actual content (URLs, Cookies, Headers).
    *   *Smart features:* Can route `example.com/video` to one group of servers and `example.com/images` to another.
    *   *Choose:* **HTTP(S) Load Balancer**.
*   **TCP / UDP (Layer 4):** This is for non-web traffic (e.g., Gaming, VoIP, VPNs). It doesn't look at content, just raw packets.
    *   *Choose:* **Network Load Balancer** (Proxy or Passthrough).

### Question 3: Global or Regional?
*   **Global:** You want one IP address for the whole world. Users in India go to Indian servers; users in US go to US servers.
    *   *Choose:* **Global External HTTP(S) Load Balancer**.
*   **Regional:** You need to keep traffic in one specific region (Compliance laws).

---

## 2. Specific Load Balancer Types

### A. Global HTTP(S) Load Balancer (The Star)
*   **Anycast IP:** A single IP address works everywhere in the world.
*   **Edge Termination:** The SSL (HTTPS) connection is decrypted at the **Google Edge** (PoP), closest to the user. This is fast!
*   **Backends:** It sends traffic to Instance Groups in different regions.
*   **Exam Tip:** If you need "Global scale" or "Cross-region load balancing," this is the answer.

### B. Network Load Balancer (Layer 4)
*   **Proxy NLB:** Terminates the connection and opens a new one to the VM.
*   **Passthrough NLB:** Passes the packet directly to the VM without modifying it.
    *   *Exam Tip:* If the question says "The backend VM needs to see the **original Client IP address**," choose **Passthrough Network Load Balancer**.

---

# 🔗 Connecting MIGs and Load Balancers

This is the standard "Reference Architecture" for a web app:

1.  **User** hits the **Load Balancer** IP.
2.  **Load Balancer** checks which **MIG** is closest and has capacity.
3.  **MIG** checks which **VM** is healthy.
4.  Traffic is delivered to the VM.

## ⚠️ Important Exam Concepts

### 1. Health Checks
*   The Load Balancer keeps asking the VMs: "Are you okay?" (e.g., sends a request to `/health`).
*   If a VM returns a 200 OK, it gets traffic.
*   If a VM returns a 404 or 500 Error, the LB stops sending traffic to that specific VM (until it recovers).

### 2. Session Affinity (Sticky Sessions)
*   *Problem:* You log in on VM #1. The next click sends you to VM #2, which doesn't know you logged in. You get logged out.
*   *Solution:* Enable **Session Affinity**. The Load Balancer remembers your "Client IP" or sets a "Cookie" and ensures you always go back to VM #1 for that session.

### 3. Connection Draining
*   *Scenario:* You need to update a VM or shut it down.
*   *Action:* You enable Connection Draining.
*   *Result:* The Load Balancer stops sending *new* users to that VM, but allows *existing* users to finish their work (e.g., finish the download) before killing the VM.

---

# 📝 Summary Checklist for Exam

1.  **MIG (Managed Instance Group):** Use for Auto-scaling and High Availability. Uses Templates.
2.  **Health Check:** Used by MIG (for auto-healing) and LB (for traffic routing).
3.  **HTTP(S) LB:** Layer 7. Good for Websites. Can make routing decisions based on URL (`/images`).
4.  **Network LB:** Layer 4. Good for TLS, TCP, UDP (Gaming/VPN).
5.  **Global LB:** One IP for the world. Automatically routes to closest region.
6.  **Internal LB:** Keeps traffic private (never touches public internet). Safe for internal tools.