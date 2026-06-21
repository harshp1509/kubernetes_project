# Kubernetes Architecture - Complete Guide

## Overview

Kubernetes (K8s) is an open-source container orchestration platform designed to automate the deployment, scaling, management, and operation of containerized applications.

Kubernetes follows a **Master-Worker (Control Plane-Node)** architecture where the Control Plane manages the cluster and Worker Nodes run application workloads.

---

# High-Level Kubernetes Architecture

```text
                           +----------------------+
                           |      kubectl         |
                           +----------+-----------+
                                      |
                                      v
+------------------------------------------------------------------+
|                     Kubernetes Control Plane                     |
|                                                                  |
|  +----------------+    +----------------+    +---------------+  |
|  | kube-apiserver |<-->|      etcd      |    | kube-scheduler|  |
|  +----------------+    +----------------+    +---------------+  |
|           ^                                          |           |
|           |                                          v           |
|           |                               +------------------+   |
|           |                               | kube-controller  |   |
|           |                               |     manager      |   |
|           |                               +------------------+   |
+-----------+------------------------------------------------------+
            |
            |
            v
+------------------------------------------------------------+
|                       Worker Node 1                        |
|                                                            |
|  +-------------+     +-------------+     +-------------+  |
|  |   Pod A     |     |   Pod B     |     |   Pod C     |  |
|  +-------------+     +-------------+     +-------------+  |
|                                                            |
|  +-------------+     +-------------+                      |
|  | kubelet     |     | kube-proxy  |                      |
|  +-------------+     +-------------+                      |
|                                                            |
|  +---------------------------------------+                |
|  | Container Runtime (containerd)        |                |
|  +---------------------------------------+                |
+------------------------------------------------------------+

+------------------------------------------------------------+
|                       Worker Node 2                        |
|                                                            |
|  +-------------+     +-------------+                      |
|  |   Pod D     |     |   Pod E     |                      |
|  +-------------+     +-------------+                      |
|                                                            |
|  +-------------+     +-------------+                      |
|  | kubelet     |     | kube-proxy  |                      |
|  +-------------+     +-------------+                      |
|                                                            |
|  +---------------------------------------+                |
|  | Container Runtime (containerd)        |                |
|  +---------------------------------------+                |
+------------------------------------------------------------+
```

---

# Kubernetes Cluster Components

## 1. Control Plane

The Control Plane is responsible for managing the entire Kubernetes cluster.

### Responsibilities

- Scheduling workloads
- Maintaining cluster state
- Scaling applications
- Managing networking
- Monitoring node health
- Handling API requests

---

# 2. kube-apiserver

The API Server acts as the front door of Kubernetes.

### Responsibilities

- Accepts all REST API requests
- Validates requests
- Authenticates users
- Updates cluster state in etcd
- Communicates with all cluster components

### Example

```bash
kubectl get pods
```

Flow:

```text
kubectl
   |
   v
kube-apiserver
   |
   v
etcd
```

---

# 3. etcd

etcd is a distributed key-value database.

### Responsibilities

- Stores cluster configuration
- Stores pod information
- Stores node information
- Stores secrets and configs

### Example Data

```json
{
  "pod": "nginx",
  "namespace": "default",
  "status": "Running"
}
```

### Characteristics

- Strong consistency
- Distributed
- Fault tolerant
- High availability

---

# 4. kube-scheduler

The scheduler decides where a pod should run.

### Scheduling Factors

- CPU availability
- Memory availability
- GPU availability
- Node labels
- Taints and tolerations
- Affinity rules

### Flow

```text
Pod Created
      |
      v
Pending State
      |
      v
Scheduler Selects Node
      |
      v
Pod Assigned
```

---

# 5. kube-controller-manager

Runs multiple controllers.

Controllers continuously compare:

```text
Desired State
       vs
Current State
```

and make corrections.

### Common Controllers

#### Node Controller

Monitors node health.

#### Deployment Controller

Maintains desired replica count.

#### ReplicaSet Controller

Creates and removes pods.

#### Job Controller

Handles batch jobs.

#### Service Controller

Manages services.

---

# Worker Node Components

A Worker Node is where applications actually run.

---

# 6. kubelet

The kubelet is an agent running on every worker node.

### Responsibilities

- Receives instructions from API Server
- Creates pods
- Monitors pod health
- Reports status back

### Flow

```text
API Server
     |
     v
kubelet
     |
     v
Container Runtime
```

---

# 7. Container Runtime

Responsible for running containers.

### Supported Runtimes

- containerd
- CRI-O
- Docker (deprecated support)
- Mirantis Container Runtime

### Example

```text
Pod
 |
 +-- Container 1
 |
 +-- Container 2
```

Container Runtime launches these containers.

---

# 8. kube-proxy

Handles cluster networking.

### Responsibilities

- Service discovery
- Load balancing
- Network routing

### Flow

```text
Service
   |
   v
kube-proxy
   |
   +------> Pod 1
   |
   +------> Pod 2
   |
   +------> Pod 3
```

---

# Kubernetes Objects

## Pod

Smallest deployable unit.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
```

---

## ReplicaSet

Maintains desired pod count.

Example:

```yaml
replicas: 3
```

Always ensures:

```text
3 Pods Running
```

---

## Deployment

Manages ReplicaSets.

Features:

- Rolling updates
- Rollbacks
- Scaling

---

## Service

Provides stable network access to pods.

### Types

#### ClusterIP

Internal access only.

#### NodePort

Accessible via node IP.

#### LoadBalancer

Cloud load balancer.

#### ExternalName

Maps to external service.

---

# Kubernetes Networking

Every pod gets:

```text
Unique IP Address
```

Rules:

- Pod to Pod communication allowed
- Pod to Service communication allowed
- Service to Service communication allowed

---

# Ingress

Ingress provides HTTP/HTTPS routing.

Example:

```text
internet
    |
    v
Ingress Controller
    |
    +------> Service A
    |
    +------> Service B
```

---

# Storage Architecture

## Volumes

Used for persistent data.

### Types

- EmptyDir
- HostPath
- NFS
- EBS
- Azure Disk
- Ceph

---

## Persistent Volume (PV)

Storage resource in cluster.

```yaml
kind: PersistentVolume
```

---

## Persistent Volume Claim (PVC)

Storage request by pod.

```yaml
kind: PersistentVolumeClaim
```

Flow:

```text
Pod
 |
 v
PVC
 |
 v
PV
 |
 v
Storage
```

---

# Kubernetes Security

## Authentication

Methods:

- Certificates
- Tokens
- OIDC

---

## Authorization

Common modes:

- RBAC
- ABAC

Example:

```yaml
Role
RoleBinding
```

---

## Secrets

Store sensitive information.

```yaml
kind: Secret
```

Examples:

- Passwords
- API Keys
- Certificates

---

# Kubernetes Scaling

## Horizontal Pod Autoscaler (HPA)

Scales pods.

Example:

```text
CPU > 80%
```

Scale:

```text
3 Pods -> 10 Pods
```

---

## Vertical Pod Autoscaler (VPA)

Adjusts CPU and memory.

Example:

```text
CPU: 500m -> 1000m
```

---

## Cluster Autoscaler

Adds worker nodes.

```text
2 Nodes -> 5 Nodes
```

---

# Kubernetes Deployment Workflow

```text
Developer
    |
    v
Docker Image
    |
    v
Container Registry
    |
    v
Deployment YAML
    |
    v
kubectl apply
    |
    v
API Server
    |
    v
Scheduler
    |
    v
Worker Node
    |
    v
Pod Running
```

---

# Kubernetes for AI/ML and LLM Workloads

Modern AI systems use Kubernetes to deploy:

- LLMs
- RAG Systems
- Agentic Workflows
- Vector Databases
- Model Serving Platforms

Common integrations:

| Component | Tool |
|------------|------|
| LLM Serving | KServe |
| High Throughput Inference | vLLM |
| ML Pipelines | Kubeflow |
| Workflow Orchestration | Argo Workflows |
| Distributed Training | Ray |
| Vector Database | Milvus |
| Monitoring | Prometheus |
| Visualization | Grafana |

---

# Kubernetes + LLM Architecture

```text
User
 |
 v
Ingress
 |
 v
API Gateway
 |
 v
RAG Service
 |
 +----> Vector Database
 |
 v
KServe
 |
 v
vLLM
 |
 v
Llama 3 / Mistral / Gemma
 |
 v
GPU Nodes
```

---

# Key Interview Questions

1. What is Kubernetes?
2. Explain Control Plane components.
3. What is etcd?
4. Difference between Pod and Deployment?
5. What is kubelet?
6. What is kube-proxy?
7. How does scheduling work?
8. Explain Service types.
9. What is Ingress?
10. Difference between HPA and Cluster Autoscaler?
11. How would you deploy an LLM using Kubernetes?
12. What is KServe and how does it integrate with Kubernetes?

---

# Conclusion

Kubernetes provides a scalable, resilient, and automated platform for running containerized workloads. Its architecture consists of a Control Plane that manages cluster state and Worker Nodes that execute applications. Modern AI, GenAI, and LLM platforms heavily rely on Kubernetes for distributed training, model serving, autoscaling, monitoring, and production-grade deployment.