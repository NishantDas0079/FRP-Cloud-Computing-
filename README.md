#  FRP (Fast Reverse Proxy) with AWS EC2



## 🔹 1. What is FRP?


- **FRP (Fast Reverse Proxy)** is an open-source tool used to expose local servers behind NAT/firewalls to the public internet.

- 
- Works as a **client–server model**:
- 
  - **frps** → Runs on a public server (e.g., AWS EC2)
  - 
  - **frpc** → Runs locally (on your machine) and forwards traffic to frps
 
  - 
- Common use cases: hosting local websites, APIs, SSH, RDP, or game servers publicly.

---



## 🔹 2. Architecture



