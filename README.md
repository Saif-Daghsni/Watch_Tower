# 🏭 WatchTower: Industrial Asset Monitoring & Incident Management Platform

A real-time monitoring and maintenance platform for a simulated bottled water and juice factory. Sensor data flows from a simulator through MQTT and Kafka into a Spring Boot backend, and is displayed on a live Angular dashboard where alerts become incidents that technicians resolve.

> 🚧 **Status: under active development.** See the [progress checklist](#-progress) for what is done and what is planned.

## 🎯 Features

- **Live Plant Dashboard**: Plant → Room → Machine → Sensor hierarchy with dial gauges, room tiles and live trend charts
- **Alert Rules Engine**: Configurable thresholds, rate of change and "no data" detection, with warning and critical levels
- **Incident Management**: Alerts become incidents with status workflow, assignment, comments and SLA countdowns
- **Maintenance Module**: Work orders with task checklists, and a real calendar for preventive maintenance
- **Role-Based Access**: Technician, Supervisor and Admin roles with different permissions
- **Audit Log**: Read-only journal of every action (who, what, when, old and new value)
- **Reports**: Plant summary, sensor history, energy, availability, maintenance and technician activity, exported to PDF and Excel
- **Shift Handover Notes**: Notes grouped by room and machine for the next shift
- **Runs on a Local Network**: Designed to be deployed on-site, with no dependency on the Internet

## 🏭 The Simulated Plant

**4 rooms, 11 machines, 51 sensors**

- **Power room**: TR-01 Transformer (oil temperature, voltage, current, power), G-01 Generator (temperature, RPM, fuel level, voltage)
- **Pump room**: P-01 and P-02 Pumps (temperature, pressure, vibration, flow, current), T-01 Tank (level, temperature)
- **Production hall**: M-01 and M-02 Conveyors (temperature, vibration, current, RPM), CP-01 Compressor (temperature, pressure, vibration, current, power), PK-01 Packer (temperature, vibration, current)
- **Cooling room**: CH-01 Chiller (inlet temperature, outlet temperature, pressure, power), FN-01 Cooling fan (vibration, RPM, current)
- Each room also has an ambient temperature sensor and a humidity sensor

## 📊 Technical Highlights

- **Event-Driven Architecture**: MQTT for device messages, Kafka for reliable processing, WebSocket for live updates
- **Sensor Simulator**: Python simulator driven by a YAML config (normal value, noise, min, max, warning and critical thresholds for every sensor), with fault scenarios such as bearing wear, pressure leak, overheating, stuck sensor and offline sensor
- **Topic Design**: `watchtower/{room}/{asset}/{sensor}` with JSON payloads, plus a separate control topic to trigger faults on demand
- **Reliable Ingestion**: Validation, de-duplication and a dead-letter topic for invalid messages
- **Plant Health Score**: Share of sensors in their normal range, with warnings counting as half
- **Data Retention**: Raw readings kept for a limited time and aggregated into hourly averages
- **Design System**: "Vehicle Cluster" interface inspired by a car dashboard, with light and dark themes

## 🚀 Tech Stack

✅ in use  🔜 planned

- **Simulator**: ✅ Python, paho-mqtt, PyYAML
- **Messaging**: ✅ MQTT (Eclipse Mosquitto), 🔜 Apache Kafka
- **Backend**: 🔜 Java, Spring Boot, Spring Security (JWT), Spring Data JPA, WebSocket, Flyway
- **Frontend**: 🔜 Angular, Tailwind CSS (UI prototyped with AI design tools, to be rebuilt in Angular)
- **Database**: 🔜 PostgreSQL
- **DevOps**: ✅ Docker, Docker Compose, 🔜 GitHub Actions, JUnit, Testcontainers

## 🏗️ Architecture

```
Python Simulator ──MQTT──▶ Mosquitto ──▶ Spring Boot (MQTT subscriber) ──▶ Kafka
                                                                            │
Angular Dashboard ◀──WebSocket── Spring Boot ◀── Rules Engine ◀── Ingestion ◀┘
                                      │                              │
                                      ▼                              ▼
                              Incidents & Work Orders           PostgreSQL
```

## 📁 Project Structure

```
├── docker-compose.yml     # Starts the whole system
├── mosquitto/             # MQTT broker configuration
├── simulator/             # Python sensor simulator and YAML config
├── backend/               # Spring Boot API (planned)
├── frontend/              # Angular application (planned)
├── docs/                  # Design, architecture and learning log
│
└── README.md
```

## ✅ Progress

- [x] Project plan, architecture and database design
- [x] UI design direction and prototype
- [x] MQTT broker (Mosquitto) running in Docker
- [x] Python sensor simulator with realistic random values for the plant
- [ ] Fault scenarios and control topic in the simulator
- [ ] Simulator added to Docker Compose
- [ ] PostgreSQL schema with Flyway migrations
- [ ] Spring Boot MQTT subscriber and data ingestion
- [ ] Kafka pipeline with dead-letter topic
- [ ] Authentication and role-based access (JWT)
- [ ] Live dashboard in Angular
- [ ] Alert rules engine and incident workflow
- [ ] Maintenance module, reports and audit log
- [ ] Tests, CI/CD pipeline and demo video

## 🚀 Getting Started

Start the MQTT broker:

```bash
docker compose up -d
```

Then start the simulator from the `simulator/` folder (setup instructions will be completed as the project progresses). You can watch the messages with an MQTT client such as MQTT Explorer, connected to `localhost:1883`.

## 🎓 What I'm Learning

- Event-driven architecture with MQTT and Kafka
- Building a realistic IoT sensor simulator with correlated values and fault injection
- Spring Boot backend design with JWT security and role-based permissions
- Real-time dashboards with Angular and WebSocket
- Industrial maintenance workflows: alerts, incidents, work orders and SLAs
- Docker Compose, CI/CD and testing with Testcontainers
- Working in a team with Scrum, pull requests and code reviews

---

## 👨‍💻 Authors

**Saif Eddine Daghsni**
LinkedIn: [https://www.linkedin.com/in/saif-eddine-daghsni/](https://www.linkedin.com/in/saif-eddine-daghsni/)

---

## 📱 Demo

Coming soon.
