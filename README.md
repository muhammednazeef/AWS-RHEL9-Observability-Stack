

# 🚀 Multi-Tier Observability Stack on RHEL 9
**Project Overview:** A complete monitoring and logging pipeline deployed on AWS using Docker, Prometheus, Grafana, and Loki to monitor a containerized microservice (OWASP Juice Shop).

---

## 🏗️ 1. Infrastructure & Architecture
* **Cloud Provider:** AWS (EC2 `t3.small` instance)
* **Operating System:** Red Hat Enterprise Linux (RHEL) 9
* **Containerization:** Docker & Docker Compose
* **Networking:** Custom Docker Bridge Network (`172.20.0.0/16`)
* **Components:**
    * **Prometheus:** Metrics database (Scraping hardware/app data).
    * **Grafana:** Visualization & Alerting dashboard.
    * **Node Exporter:** Collects CPU, RAM, and Disk metrics from the host.
    * **Loki:** Log aggregation system (The "Prometheus for logs").
    * **Promtail:** Log collector (Ships RHEL system logs to Loki).
    * **Juice Shop:** The target microservice being monitored.

---

## 🛠️ 2. Step-by-Step Implementation

### Phase A: Linux & Docker Preparation
On RHEL 9, we resolved the conflict between `firewalld` and Docker networking by allowing the internal bridge traffic.
```bash
# Allow Docker bridge networking
sudo firewall-cmd --permanent --zone=public --add-masquerade
sudo firewall-cmd --permanent --zone=public --add-interface=docker0
sudo firewall-cmd --reload
```

### Phase B: Deployment Configuration
We used a centralized `docker-compose.yml` with **Static IP Addressing** to ensure high availability and bypass DNS resolution issues on the t3.small instance.

**Static IP Mapping:**
* **App:** `172.20.0.10`
* **Prometheus:** `172.20.0.20`
* **Loki:** `172.20.0.40`
* **Grafana:** `172.20.0.50`
* **Promtail:** `172.20.0.60`

### Phase C: Metrics Scraping (Prometheus)
Configuration in `prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['172.20.0.30:9100']
```

### Phase D: Log Aggregation (Loki & Promtail)
Promtail was configured to mount the host's `/var/log` directory and ship logs to Loki:
```yaml
scrape_configs:
- job_name: system
  static_configs:
  - targets: [localhost]
    labels:
      job: varlogs
      __path__: /var/log/*log
```

---

## 📊 3. Dashboards & Visualization
* **Hardware Monitoring:** Imported **Dashboard ID 1860** (Node Exporter Full) to visualize real-time CPU (74%+), RAM, and Network traffic.
* **Centralized Logging:** Used the **Grafana Explore** tab with Loki to query system logs (e.g., `{job="varlogs"}`).
* **Unified View:** Created a custom dashboard combining live `dnf.log` entries with CPU Gauges.

---

## 🚨 4. Incident Response & Chaos Testing
To verify the alerting pipeline, a **Stress Test** was performed on the RHEL 9 host:
1.  **Command:** `stress --cpu 2 --timeout 90s`
2.  **Observation:** CPU usage spiked to **100%** on the Grafana Dashboard.
3.  **Alerting:** A "High CPU" alert rule was triggered.
4.  **Result:** Alert state changed from **Normal 🟢** → **Pending 🟡** → **Firing 🔴**.

---

## 💡 5. Challenges Overcome (The "DevOps" Edge)
* **Firewall Conflicts:** Fixed the RHEL 9 `nftables` race condition that was crashing the Docker daemon.
* **DNS Resolution:** Solved the "Could not resolve host" error between Grafana and Prometheus by implementing a dedicated IPAM (IP Address Management) layer in Docker Compose.
* **Mounting Errors:** Corrected Docker OCI runtime errors by properly managing file vs. directory mounts for the Promtail config.

---

## 🏆 6. Final Status
* **Metrics:** Active & Scraping
* **Logs:** Flowing to Loki
* **Alerts:** Verified and Firing
* **Uptime:** Stable on AWS EC2

