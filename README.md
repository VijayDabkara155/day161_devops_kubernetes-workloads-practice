# Day 161 – Kubernetes Workloads: Pods, ReplicaSets, and Deployments

## Overview

Today, I continued my hands-on Kubernetes learning using a local **k3d cluster**.

I learned how Kubernetes workload resources manage application containers and maintain the desired state of applications.

## Environment

- Kubernetes: k3s
- Cluster: `mycluster1`
- Cluster tool: k3d
- Nodes: 1 Server + 2 Agents
- Application image: `nginx:latest`
- Namespace: `default`

## Topics Covered

1. Kubernetes API Resources
2. Standalone Pod
3. ReplicaSet
4. ReplicaSet Self-Healing
5. Deployment
6. Deployment and ReplicaSet Relationship

## Practical Implementation

### 1. Created a k3d Cluster

```bash
k3d cluster create mycluster1 --servers 1 --agents 2
```

Checked cluster nodes:

```bash
kubectl get nodes
```

Verified the Kubernetes context:

```bash
kubectl config get-contexts
kubectl config current-context
```

### 2. Explored Kubernetes API Resources

```bash
kubectl api-resources
```

Explored workload resources such as:

- Pods
- Deployments
- ReplicaSets
- StatefulSets
- DaemonSets
- Jobs
- CronJobs

### 3. Created a Standalone Pod

```bash
kubectl run mypod1 --image=nginx:latest
```

Checked Pod status:

```bash
kubectl get pods -w
```

Deleted the Pod:

```bash
kubectl delete pod mypod1
```

**Learning:** A standalone Pod is not automatically recreated after deletion because no controller manages it.

### 4. Created a ReplicaSet

Created `rs.yaml` with five Nginx replicas.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myrs1
  namespace: default
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Applied the configuration:

```bash
kubectl apply -f rs.yaml
```

Verified the ReplicaSet and Pods:

```bash
kubectl get rs
kubectl get pods
```

### 5. Tested ReplicaSet Self-Healing

Deleted one Pod managed by the ReplicaSet:

```bash
kubectl delete pod <pod-name>
```

Checked the Pods again:

```bash
kubectl get pods
kubectl get rs
```

**Observation:** Kubernetes automatically created a replacement Pod to maintain the desired replica count of five.

Deleted the ReplicaSet:

```bash
kubectl delete rs myrs1
```

### 6. Created a Deployment

Created `deploy.yaml` with five Nginx replicas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
  namespace: default
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Applied the Deployment:

```bash
kubectl apply -f deploy.yaml
```

Verified the resources:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

**Observation:** The Deployment created and managed a ReplicaSet, which maintained five Nginx Pods.

## Important Kubernetes Concepts

| Resource | Purpose |
|---|---|
| Pod | Runs application containers |
| ReplicaSet | Maintains the required number of Pods |
| Deployment | Manages ReplicaSets and application updates |
| StatefulSet | Manages stateful applications |
| DaemonSet | Runs Pods on selected cluster nodes |
| Job | Runs a task until completion |
| CronJob | Runs scheduled tasks |

## Deployment Architecture

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
    |
    v
Containers
```

## Key Learnings

- Understood Kubernetes workload resources.
- Created and managed a standalone Pod.
- Created a ReplicaSet with five replicas.
- Tested ReplicaSet self-healing by deleting a Pod.
- Created a Deployment using YAML.
- Understood how a Deployment manages ReplicaSets and Pods.
- Practiced Kubernetes resource inspection using kubectl.

## Commands Practiced

```bash
kubectl api-resources
kubectl get nodes
kubectl get pods
kubectl get pods -w
kubectl get rs
kubectl get deployments
kubectl get replicasets
kubectl apply -f rs.yaml
kubectl apply -f deploy.yaml
kubectl delete pod <pod-name>
kubectl delete rs myrs1
kubectl config get-contexts
kubectl config current-context
```

## Day 161 Status

**Completed:**
- Standalone Pod creation and deletion
- ReplicaSet creation and verification
- ReplicaSet self-healing test
- Deployment creation and verification
- Kubernetes workload architecture

**Next Steps:**
- Deployment scaling
- Rolling updates
- Rollback
- Deployment rollout history

---

**Day 161 completed – Learning Kubernetes Workloads through hands-on practice.**
