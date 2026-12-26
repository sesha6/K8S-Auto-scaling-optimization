# Kubernetes Cost Review Checklist

- Set realistic CPU and memory requests/limits for every workload.
- Check unused namespaces, services, load balancers and persistent volumes.
- Review HPA minimum/maximum replicas and actual traffic patterns.
- Use KEDA only when event-driven scaling is appropriate.
- Review Karpenter instance families, Spot interruption handling and consolidation.
- Set budgets and alerts in the cloud account.
- Compare estimated cost before and after changes.
- Never optimize by removing availability or security controls without an approved design review.
