# Kubernetes Auto Scaling and Cost Optimization

Reference manifests showing the roles of HPA, KEDA and Karpenter.

## Who does what?
- HPA changes the number of application pods based on CPU/memory/custom metrics.
- KEDA scales workloads from event sources such as queue depth; it can scale to zero.
- Karpenter provisions and consolidates Kubernetes worker nodes based on pending pod requirements.
- Cluster Autoscaler is an alternative node autoscaling approach commonly used with managed node groups.

## Contents
- `namespace.yaml`, `deployment.yaml`, `service.yaml`
- `hpa.yaml`: CPU-based pod scaling.
- `keda-scaledobject.example.yaml`: illustrative queue-trigger scaling; configure a real scaler and secret.
- `karpenter-nodepool.example.yaml`: illustrative Karpenter NodePool; requires Karpenter installed and an AWS NodeClass.
- `cost-review-checklist.md`: practical review checklist.

Do not apply the Karpenter example until the controller, CRDs, IAM permissions and EC2NodeClass are correctly configured for your cluster.
