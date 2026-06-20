## 🏗 Infrastructure Topology
This lab environment is segmented into three distinct Linux (Debian) nodes to demonstrate production-grade service isolation:

| Service | IP Address | Primary Role |
| :--- | :--- | :--- |
| **gitlab-server** | `192.168.56.10` | Version Control / CI/CD Pipeline Host |
| **dns-server** | `192.168.56.11` | Network Resolution (BIND9) |
| **mail-server** | `192.168.56.13` | Communication/SMTP Relay Service |

*Environment Design Note:* This architecture serves as a sandbox for implementing automated infrastructure-as-code principles, ensuring high availability and reliable service discovery within a controlled environment.
