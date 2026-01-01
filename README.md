## 1. Pods
Pods are the smallest deployable unit in Kubernetes. It encapsulates one or more containers, storage, network, and configuration.
## 2 RelicaSets 
It ensures that a specified number of Pods are running at all times.
## 3. Deploymen
It provides declarative updates for Pods and ReplicaSets. It is the most common way to run applications. On the other hand, it controls Pods (create/update/rollback)
## 4. Services
A service exposes Pods to nextwork. Types include:
 - Cluster ID (default, internal only)
 - NodePort (accessible via node's ID and port)
 - LoadBalancer (uses cloud provider loadbalancer)
## 5. ConfigMaps and Secrets
- ConfigMaps store non-sensitive configuration data.
  - Environment variables
  - app settings
  - URL endpoints
- Secret store sensitive data.
  - DB passwords
  - API keys
  - JWT tokens
 
