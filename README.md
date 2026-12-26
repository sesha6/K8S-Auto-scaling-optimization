# Kubernetes Autoscaling & Cost Optimization

## 1. Project Overview

This project demonstrates Kubernetes autoscaling on AWS EKS using:

- **HPA:** Automatically scales application pods based on CPU and memory utilization.
- **KEDA:** Scales workloads based on external events such as queue length.
- **Karpenter:** Automatically provisions and manages Kubernetes worker nodes based on pending pod requirements.

**Objective:** Improve application availability, optimize resource utilization, and reduce unnecessary infrastructure costs.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| AWS EKS | Managed Kubernetes cluster |
| Kubernetes | Container orchestration |
| HPA | Pod autoscaling |
| Metrics Server | Provides CPU and memory metrics |
| KEDA | Event-driven autoscaling |
| Karpenter | Node provisioning and consolidation |
| Helm | Kubernetes package management |
| kubectl | Kubernetes cluster management |

## 3. Architecture Workflow

```text
             Application Workload
                     |
                     v
             Kubernetes Pods
                     |
          +----------+----------+
          |                     |
          v                     v
         HPA                   KEDA
          |                     |
     CPU / Memory         External Events
          |                     |
          +----------+----------+
                     |
                     v
             Pod Replicas Increase
                     |
                     v
              Pending Pods?
                     |
                     v
                 Karpenter
                     |
                     v
           New Worker Nodes (EC2)
                     |
                     v
             Application Running
```

## 4. Prerequisites

Before starting, ensure you have:

- An AWS account with appropriate permissions.
- An existing AWS EKS cluster.
- AWS CLI installed and configured.
- kubectl installed.
- Helm installed.
- Terraform (if creating the infrastructure through Terraform).

Verify installations:

```bash
aws --version
kubectl version --client
helm version
terraform version
```

Connect to your EKS cluster:

```bash
aws eks update-kubeconfig \
  --region <AWS_REGION> \
  --name <EKS_CLUSTER_NAME>
```

Verify cluster connectivity:

```bash
kubectl get nodes
kubectl get pods -A
```

## 5. Step 1 – Install Metrics Server

Metrics Server provides CPU and memory usage information required by HPA.

Install:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Verify:

```bash
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
kubectl top pods -A
```

## 6. Step 2 – Deploy an Application

Create a file named `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-app
  template:
    metadata:
      labels:
        app: nginx-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

Deploy:

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods
```

## 7. Step 3 – Configure HPA

Create `hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

Apply:

```bash
kubectl apply -f hpa.yaml
```

Check autoscaling:

```bash
kubectl get hpa
kubectl describe hpa nginx-hpa
```

**Practical test:** Generate CPU load using a temporary load-generator pod:

```bash
kubectl run load-generator \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh -c \
  "while true; do wget -q -O- http://nginx-app; done"
```

Monitor:

```bash
kubectl get hpa -w
kubectl get pods -w
```

HPA should increase the number of replicas when CPU utilization remains above the configured target and sufficient cluster capacity is available.

## 8. Step 4 – Install KEDA

KEDA enables event-driven autoscaling.

Install using Helm:

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
```

Install KEDA:

```bash
helm install keda kedacore/keda \
  --namespace keda \
  --create-namespace
```

Verify:

```bash
kubectl get pods -n keda
kubectl get crd | grep keda
```

### Example: KEDA ScaledObject

KEDA can scale applications using external metrics such as message queue length.

For example, with a supported external event source, create a `ScaledObject`:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: nginx-scaledobject
spec:
  scaleTargetRef:
    name: nginx-app
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus-operated.monitoring.svc:9090
        metricName: nginx_requests
        threshold: "100"
        query: sum(rate(http_requests_total[2m]))
```

Apply:

```bash
kubectl apply -f scaledobject.yaml
kubectl get scaledobjects
kubectl get hpa
```

**Note:** This example requires a working Prometheus installation and a matching metric. Configure the actual metric query and authentication for your environment. Do not use this example alongside HPA on the same Deployment without coordinating ownership of the replica count.

## 9. Step 5 – Install Karpenter

Karpenter automatically provisions worker nodes when pods cannot be scheduled due to insufficient cluster capacity.

For AWS EKS, Karpenter requires:

- An appropriate IAM role and permissions.
- EKS access configuration for K
