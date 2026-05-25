# Monitoring & Observability Stack

Production-style monitoring and observability environment deployed on Amazon EKS using Prometheus and Grafana.

---

## Overview

This project demonstrates a cloud-native observability stack designed to monitor Kubernetes workloads, infrastructure metrics and deployment behavior in real time.

---

## Stack

| Technology | Purpose |
|---|---|
| Prometheus | Metrics collection |
| Grafana | Visualization dashboards |
| Kubernetes | Container orchestration |
| Amazon EKS | Managed Kubernetes |
| Helm | Monitoring deployment |

---

## Features

- Kubernetes cluster monitoring
- Infrastructure observability
- Real-time metrics visualization
- Pod health monitoring
- Production-style dashboards
- Cloud-native monitoring workflows

---

## Components

- Prometheus Server
- Grafana Dashboards
- Node Exporter
- kube-state-metrics
- Alertmanager

---

## Screenshots

### Monitoring Stack

![Monitoring Stack](./screenshots/monitoring-pods.png)

---

### Prometheus Metrics

![Prometheus](./screenshots/prometheus.png)

---

## Deployment

helm install monitoring prometheus-community/kube-prometheus-stack

## Observability Goals

The monitoring stack was configured to provide visibility into:

Infrastructure metrics
Kubernetes workloads
Pod availability
Traffic behavior
Canary deployment monitoring
Cluster health

## Author

Sebastian Martinez

Cloud & DevOps Engineer
