

# 🚀 Kubernetes Horizontal Pod Autoscaler (HPA) Project

## 📌 Project Overview

This project demonstrates how to implement **Horizontal Pod Autoscaler (HPA)** in Kubernetes using **Minikube**. The application automatically scales pods based on CPU utilization to handle varying workloads efficiently.

---

## 🏗️ Architecture

```
User → Service → Deployment (Pods) → HPA → Metrics Server
```

---

## 🧰 Technologies Used

* Kubernetes (Minikube)
* kubectl
* Metrics Server
* Docker (for container image)

---

## 📂 Project Structure

```
.
├── deployment.yaml   # Application Deployment
├── service.yaml      # Exposes the application
├── hpa.yaml          # Horizontal Pod Autoscaler configuration
└── README.md
```

---

## ⚙️ Prerequisites

* Minikube installed
* kubectl installed
* Docker installed

Start Minikube:

```bash
minikube start
```

![](./images/Screenshot%202026-02-25%20192206.png)
 ---

 ![](./images/Screenshot%202026-02-25%20192236.png)




Enable Metrics Server:

```bash
minikube addons enable metrics-server
```

Verify:

```bash
kubectl get pods 
```
![](./images/Screenshot%202026-02-25%20192608.png)
---

## 📦 Deployment

Apply all Kubernetes manifests:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

Verify resources:

```bash
kubectl get all
kubectl get hpa
```

---

![](./images/Screenshot%202026-02-25%20193233.png)
---

## 📊 Horizontal Pod Autoscaler (HPA)

The HPA automatically adjusts the number of pods based on CPU usage.

Check HPA status:

```bash
kubectl get hpa
```

Watch scaling in real-time:

```bash
kubectl get hpa -w
```

---

## 🔥 Load Testing (Trigger Autoscaling)

Run a load generator:

```bash
kubectl run -i --tty load-generator --rm --image=busybox -- /bin/sh
```

Inside the container:

```sh
while true; do wget -q -O- http://<service-name>; done
```

---

## 📈 Monitor Scaling

Watch pods scale:

```bash
kubectl get pods -w
```

Expected behavior:

* Initially: 1 Pod
* Under load: Pods increase
* After stopping load: Pods decrease


![](./images/Screenshot%202026-02-25%20193659.png)

---

## 🧠 Key Concepts

* HPA scales pods automatically based on CPU utilization
* Requires Metrics Server
* Improves application availability and performance
* Supports CPU, memory, and custom metrics

---

## ⭐ Features

* Automatic scaling based on CPU usage
* Simple Minikube setup
* Real-time monitoring
* Load testing simulation

---

## 🚀 Future Enhancements

* Use custom application image
* Integrate Prometheus & Grafana
* Add CI/CD pipeline
* Deploy on cloud (AWS/GCP/Azure)

---


