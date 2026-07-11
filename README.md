# Wisecow DevOps Assignment

## Candidate Information

**Name:** Jateen Mourya

**Role:** DevOps Engineer Assessment

---

# Project Overview

This project demonstrates the deployment of the Wisecow application using Docker, Kubernetes, Ingress with TLS, and GitHub Actions CI/CD. Additionally, two Linux automation scripts have been implemented as part of Problem Statement 2.

---

# Problem Statement 1

## Objectives Completed

- Dockerized the Wisecow application
- Kubernetes Deployment
- Kubernetes Service
- Kubernetes Ingress
- TLS Configuration
- GitHub Actions CI/CD Pipeline

---

# Project Structure

```
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── Dockerfile
├── wisecow.sh
├── health_monitor.sh
├── app_health_check.sh
├── README.md
├── LICENSE
└── response
```

---

# Docker Build

Build Docker Image

```bash
docker build -t wisecow .
```

Run Container

```bash
docker run -d -p 4499:4499 wisecow
```

Verify

```bash
docker ps
```

---

# Kubernetes Deployment

Apply Kubernetes manifests

```bash
kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/service.yaml

kubectl apply -f k8s/ingress.yaml
```

Verify Pods

```bash
kubectl get pods
```

Example Output

```
NAME                                  READY   STATUS    RESTARTS   AGE
wisecow-deployment-78864d487d-7frrg   1/1     Running   0          5m
```

Verify Service

```bash
kubectl get svc
```

Verify Ingress

```bash
kubectl get ingress
```

---

# TLS Configuration

TLS secret created using

```bash
kubectl create secret tls wisecow-tls \
--cert=wisecow.crt \
--key=wisecow.key
```

Application accessible via

```
https://wisecow.local
```

---

# GitHub Actions

GitHub Actions workflow automatically

- Builds Docker Image
- Pushes Image (optional)
- Validates Deployment

Workflow File

```
.github/workflows/ci.yml
```

---

# Problem Statement 2

## Objective 1

## System Health Monitoring Script

File

```
health_monitor.sh
```

### Features

- CPU Usage Monitoring
- Memory Usage Monitoring
- Disk Usage Monitoring
- Running Process Count
- Threshold-based Alerts
- Log File Generation

### Execute

```bash
chmod +x health_monitor.sh

./health_monitor.sh
```

### Sample Output

```
===== System Health Report =====

CPU Usage      : 19%
Memory Usage   : 41%
Disk Usage     : 35%


System Status : Healthy
```

If any threshold exceeds

```
ALERT: CPU usage exceeded 80%

ALERT: Memory usage exceeded 80%

ALERT: Disk usage exceeded 80%
```

Log file generated

```
system_health.log
```

---

## Objective 2

## Application Health Checker

File

```
app_health_check.sh
```

### Features

- HTTP Status Check
- Detects UP/DOWN State
- Console Output

### Execute

```bash
chmod +x app_health_check.sh

./app_health_check.sh http://localhost:4499
```

### Sample Output

```
Checking Application...

HTTP Status Code : 200

Application Status : UP
```

If application is unavailable

```
Checking Application...

HTTP Status Code : 000

Application Status : DOWN
```

---

# Running Inside Kubernetes

Copy scripts into Pod

```bash
kubectl cp health_monitor.sh <pod-name>:/health_monitor.sh

kubectl cp app_health_check.sh <pod-name>:/app_health_check.sh
```

Execute

```bash
kubectl exec -it <pod-name> -- sh

chmod +x /health_monitor.sh

chmod +x /app_health_check.sh

/health_monitor.sh

/app_health_check.sh http://localhost:4499
```

---

# Screenshots


## Browser Output

![Browser Output](Screenshot/docker.png)

---

## wisecow local

![wisecow local](Screenshot/wisecow_local.png)

---

## Health Monitor Output

![Health Monitor Output](health.png)



# Author

**Jateen Mourya**

DevOps Engineer Assessment Submission
