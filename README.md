# ⚡ ODIN WATCH

<img width="1475" height="1080" alt="36809797-odin-wallpaper-marvel" src="https://github.com/user-attachments/assets/4571641e-6cd3-4cc1-b6a2-4b3bf3aa5417" />

> Real-Time Infrastructure Monitoring & Incident Alerting Platform

ODIN WATCH is a lightweight infrastructure observability and alerting system designed for monitoring distributed systems, IoT deployments, streaming pipelines, and compute infrastructure.

The platform integrates Prometheus, Alertmanager, Flask, WAHA, and WhatsApp to provide real-time visibility into critical infrastructure events and rapid incident response.

---

## 🚀 Features

- Real-time infrastructure monitoring
- RTSP camera health monitoring
- Apache Kafka cluster monitoring
- Automated incident detection
- WhatsApp-based alert notifications
- Alert aggregation and routing
- Flask webhook integration
- Docker-based deployment
- Lightweight and extensible architecture

---

## 🏗️ Architecture

```text
Metrics Exporters
        │
        ▼
   Prometheus
        │
        ▼
 Alert Rules
        │
        ▼
 Alertmanager
        │
        ▼
 Flask Webhook
        │
        ▼
     WAHA
        │
        ▼
   WhatsApp
```

---

## 📦 Core Components

| Component | Purpose |
|-----------|----------|
| Prometheus | Metrics collection and storage |
| Alertmanager | Alert routing and management |
| Flask | Webhook processing and message formatting |
| WAHA | WhatsApp API Gateway |
| WhatsApp | Incident notification channel |
| Grafana | Visualization and dashboards |

---

## 🚨 Example Alert

```text
╔══════════════════════╗
⚡ ODIN WATCH
Dixon Lab Infrastructure Monitor
╚══════════════════════╝

🚨 CRITICAL ALERT

📷 Offline Cameras: D1Cam, D2Cam
📊 Affected Count : 2

⚠️ One or more camera streams are unavailable.
🔄 Monitoring for automatic recovery.
```

---

## 🛠️ Technology Stack

- Python
- Flask
- Docker
- Prometheus
- Alertmanager
- Grafana
- WAHA
- WhatsApp API

---

## 🎯 Use Cases

- Smart City Infrastructure
- Traffic Monitoring Systems
- IoT Deployments
- Distributed Streaming Platforms
- Research Lab Infrastructure
- Edge Computing Environments

---

## 🔮 Roadmap

- [ ] Recovery Notifications
- [ ] Alert Deduplication
- [ ] Multi-channel Notifications
- [ ] Incident Dashboard
- [ ] Alert History Analytics
- [ ] AI-powered Incident Summaries

---

## 📜 License

MIT License

---

## 👁️ ODIN WATCH

*"The Allfather watches. Nothing goes unnoticed."*
