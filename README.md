# System Monitoring mit Docker, Prometheus & Grafana

Dieses Projekt ermöglicht ein einfaches System-Monitoring für CPU-Auslastung, Arbeitsspeicher und Festplattenkapazität. Es läuft vollständig containerisiert mit Docker und ist optimiert für die Nutzung unter **Ubuntu (WSL2)**.

## 🚀 Features
* **Echtzeit-Metriken:** Überwachung von CPU, RAM und Disk-Usage.
* **Infrastruktur als Code:** Einfaches Deployment über eine einzige `docker-compose.yml`.
* **Visualisierung:** Ein fertiges, professionelles Dashboard in Grafana.

## 🛠 Technologie-Stack
* **Docker & Docker Compose:** Containerisierung der Dienste.
* **Prometheus:** Datenbank für Zeitreihen-Metriken.
* **Node Exporter:** Sammelt Hardware-Metriken vom Host-System.
* **Grafana:** Visualisierung der Daten.

## 📋 Voraussetzungen
* Installiertes [Docker Desktop](https://www.docker.com/products/docker-desktop/) mit aktivierter WSL2-Integration.
* Git für die Versionsverwaltung.

## ⚙️ Installation & Start

1. **Repository klonen:**
   ```bash
   git clone [https://github.com/Mildpower1/monitoring-projekt.git](https://github.com/Mildpower1/monitoring-projekt.git)
   cd monitoring-projekt
