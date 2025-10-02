# Monitor System Resources Using Netdata

## Objective
Install **Netdata** and visualize system and application performance metrics on an AWS VM using Docker.

## Tools
- Netdata (Free, Open-Source Monitoring Tool)
- Docker
- AWS EC2 (Ubuntu VM)

---

## Steps

### 1. Launch AWS VM
- Create an **Ubuntu EC2 instance** (t2.micro or higher).
- SSH into the instance.

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

📸 *Screenshot:* ![VM Setup](screenshots/vm-setup.png)

---

### 2. Install Docker
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
```

---

### 3. Run Netdata via Docker
```bash
docker run -d --name=netdata   -p 19999:19999   --cap-add SYS_PTRACE   --security-opt apparmor=unconfined   netdata/netdata
```

📸 *Screenshot:* ![Docker ps](screenshots/docker-ps.png)

---

### 4. Access Netdata Dashboard
- Open in browser: `http://<EC2-PUBLIC-IP>:19999`

📸 *Screenshot:* ![Netdata Dashboard](screenshots/dashboard.png)

---

### 5. Monitor Metrics
- **CPU utilization & load**
- **Memory usage & swap**
- **Disk I/O latency & space**
- **Network traffic & errors**
- **Container resource usage**

📸 *Screenshot:* ![System Metrics](screenshots/metrics.png)

---

### 6. Explore Alerts and Panels
- Default alerting system highlights anomalies.
- Charts auto-refresh in real-time.

📸 *Screenshot:* ![Alerts](screenshots/alerts.png)

---

### 7. Explore Logs
```bash
ls /var/log/netdata
```

📸 *Screenshot:* ![Netdata Logs](screenshots/logs.png)

---

## Outcome
✔️ Understood lightweight monitoring for servers or apps using Netdata.  
✔️ Learned how to deploy monitoring quickly with **Docker** on an **AWS VM**.  
✔️ Explored real-time metrics, alerts, and logs.

---

## Interview Questions

1. **What does Netdata monitor?**  
   CPU, memory, disk, network, containers, and application performance.

2. **How do you view real-time metrics?**  
   By accessing the Netdata web dashboard (`http://<ip>:19999`).

3. **How is Netdata different from Prometheus?**  
   Netdata is lightweight and real-time, Prometheus is more suited for long-term storage & alerting.

4. **What is a collector?**  
   A plugin that gathers metrics (e.g., CPU, Docker, MySQL).

5. **What are some performance KPIs to watch?**  
   - CPU utilization & load  
   - Memory usage & swap  
   - Disk I/O latency & space  
   - Network traffic & errors  
   - Container resource usage  

6. **How to deploy Netdata on a VM?**  
   Using Docker (`docker run …`) or native installation.

7. **How does Netdata alerting work?**  
   Predefined thresholds trigger visual alerts & notifications.

8. **What is a dashboard in this context?**  
   A web UI showing real-time metrics and health of the system.

---

## Screenshots to Include
- `screenshots/vm-setup.png` → AWS VM setup  
- `screenshots/docker-ps.png` → Docker container running  
- `screenshots/dashboard.png` → Netdata dashboard  
- `screenshots/metrics.png` → CPU/Memory/Disk metrics  
- `screenshots/alerts.png` → Alerts and charts  
- `screenshots/logs.png` → Logs from `/var/log/netdata`

---
