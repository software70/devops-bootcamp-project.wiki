I built a secure AWS architecture using Terraform and Ansible. 
Web apps runs in a public subnet and is containerized with Docker. 
Configuration is handled centrally by an Ansible controller in a private subnet. 
Monitoring is done using Prometheus and Grafana, with metrics collected via Node Exporter. 
Grafana is securely exposed using Cloudflare Tunnel without any public IPs. 
The whole setup follows least-privilege and infrastructure-as-code principles.


```
Users
  │
  │  web.software70.com
  ▼
Cloudflare DNS
  │
  ▼
Web Server (Public Subnet)
  ├─ Docker Web App (Port 80)
  └─ Node Exporter (Port 9100)
            ▲
            │
Monitoring Server (Private Subnet)
  ├─ Prometheus (Port 9090)
  ├─ Grafana (Port 3000)
  └─ Cloudflare Tunnel
            │
            ▼
 monitoring.software70.com (secure access)

Ansible Controller (Private Subnet)
  └─ Manages all servers via SSH
```
