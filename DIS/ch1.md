# AWS Infrastructure Fundamentals: Amazon Machine Image (AMI)

## 1. Definition
An **Amazon Machine Image (AMI)** is a master image (template) used to create virtual servers—known as **EC2 Instances**—within the Amazon Web Services (AWS) environment. It serves as a pre-configured "virtual appliance" that contains the entire software state required to launch a server.

## 2. Technical Components
An AMI is more than just a backup; it is a package containing:
* **Root Volume Template:** A snapshot of the operating system (e.g., Linux, Windows), application server, and pre-installed software.
* **Launch Permissions:** Controls determining which AWS accounts can use the AMI (Private, Public, or Shared).
* **Block Device Mapping:** A specification of the storage volumes (EBS snapshots or Instance Store) to attach to the instance upon launch.

---

## 3. The Lifecycle: AMI vs. Instance
The relationship is defined as **Template (Passive)** vs. **Execution (Active)**.



| Phase | Action | Outcome |
| :--- | :--- | :--- |
| **Bake** | Install OS, Apps, and Security Patches on a running server. | A perfectly configured "Gold Master." |
| **Snapshot** | Capture the state of the EBS volume and create an AMI. | A read-only, immutable template stored in S3. |
| **Launch** | Use the AMI ID to spin up new EC2 instances. | Multiple identical servers running in seconds. |

---

## 4. Real-World Production Scenario: High Availability
In professional DevOps, AMIs are the foundation of **Auto Scaling** and **Immutable Infrastructure**.

### Scenario: Scaling for Traffic
* **Without AMI:** If your site crashes and you need 10 new servers, manual installation would take 20 minutes per server. By then, the business has lost revenue.
* **With AMI:** The Auto Scaling Group detects high load, pulls the `Production-Ready-v1` AMI, and launches 10 identical instances. They are ready to serve traffic in under 60 seconds because the software is already "pre-baked" inside.

### Scenario: Security Patching
1.  A vulnerability is found in the Linux Kernel.
2.  The engineer patches **one** instance and creates a **new AMI** (`v2`).
3.  The old instances are terminated, and new ones are launched from `v2`.
4.  **Benefit:** This ensures 100% consistency across the fleet. No server is "forgotten" or left unpatched.

---

## 5. Summary Comparison
To remember the hierarchy of these cloud concepts:

| Concept | Analogy | AWS Technical Role |
| :--- | :--- | :--- |
| **AMI** | The Cookie Cutter | The **Blueprint** stored in the library. |
| **Instance** | The Cookie | The **Running Server** you pay for hourly. |
| **Snapshot** | A Photograph | The raw **Data Backup** of the hard drive. |

---

## 6. Self-Verification Questions
1.  **Does an AMI update automatically when I change a file on an Instance?**
    * *No. AMIs are immutable. You must create a new AMI to capture changes.*
2.  **Can I launch a Windows instance from a Linux AMI?**
    * *No. The OS is baked into the AMI; you must choose the correct AMI for the OS you need.*
3.  **Why use an AMI instead of a startup script (User Data)?**
    * *Speed. AMIs are "pre-installed," whereas scripts take time to download and run during boot.*