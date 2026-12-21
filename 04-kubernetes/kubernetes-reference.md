
# Kubernetes Reference

## 1. What is Kubernetes?

Kubernetes (K8s) is a container orchestration platform.

It automates:
- Deploying containers
- Scaling applications
- Restarting failed containers
- Networking between applications
- Managing configuration and storage
- Rolling updates and rollbacks

Docker packages and runs containers. Kubernetes manages containerized applications across a cluster.

## 2. Kubernetes Architecture

A Kubernetes cluster consists of a Control Plane and Worker Nodes.

```mermaid
flowchart TD
    U[User / kubectl] --> API[API Server]
    API --> ETCD[(etcd)]
    API --> S[Scheduler]
    API --> C[Controller Manager]
    S --> N[Worker Node]
    C --> N
    N --> K[kubelet]
    N --> P[Pods]
    P --> CR[Container Runtime]
```

**Control Plane components:**
- API Server: Entry point for Kubernetes API requests.
- etcd: Stores cluster state.
- Scheduler: Selects nodes for Pods.
- Controller Manager: Maintains the desired cluster state.

**Worker Node components:**
- kubelet: Communicates with the Control Plane and manages Pods.
- Container Runtime: Runs containers.
- kube-proxy: Implements Service networking rules in common configurations.

## 3. Core Kubernetes Objects

| Object | Purpose |
|---|---|
| Cluster | Complete Kubernetes environment |
| Node | Machine that runs workloads |
| Pod | Smallest deployable Kubernetes unit |
| Deployment | Manages application replicas and updates |
| ReplicaSet | Maintains the desired number of Pods |
| Service | Provides stable network access to Pods |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration data |
| Namespace | Logically separates resources |
| PersistentVolume (PV) | Represents storage in the cluster |
| PersistentVolumeClaim (PVC) | Requests storage |
| Ingress | Defines HTTP/HTTPS routing rules |
| Ingress Controller | Implements Ingress routing |

## 4. Pod and Deployment

A Pod contains one or more containers.

A Deployment manages ReplicaSets and ensures the desired number of Pods are running.

```mermaid
flowchart TD
    D[Deployment] --> R[ReplicaSet]
    R --> P1[Pod 1]
    R --> P2[Pod 2]
    R --> P3[Pod 3]
```

Useful commands:

```bash
kubectl get pods
kubectl get deployments
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- sh
kubectl scale deployment frontend --replicas=3 -n mikumart
```

## 5. Kubernetes Services

A Service provides a stable network endpoint for accessing Pods.

Types:

- ClusterIP: Internal cluster access.
- NodePort: Exposes a port on each node.
- LoadBalancer: Requests an external load balancer through a supported environment.

```mermaid
flowchart TD
    U[Client] --> S[Service]
    S --> P1[Pod 1]
    S --> P2[Pod 2]
    S --> P3[Pod 3]
```

Commands:

```bash
kubectl get services
kubectl describe service frontend-service -n mikumart
kubectl get endpoints
```

## 6. ConfigMaps and Secrets

**ConfigMap:** Stores non-sensitive application configuration.

**Secret:** Stores sensitive configuration such as credentials. Kubernetes Secret values are base64-encoded by default, not automatically encrypted just because they are stored as Secrets.

Example:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=dev

kubectl create secret generic app-secret \
  --from-literal=DB_PASSWORD=example
```

Inspect:

```bash
kubectl get configmaps
kubectl get secrets
kubectl describe configmap app-config
```

## 7. Namespaces

Namespaces logically separate resources within a cluster.

Examples:

- default
- kube-system
- mikumart
- traefik

Commands:

```bash
kubectl get namespaces
kubectl get pods -n mikumart
kubectl create namespace testing
kubectl config set-context --current --namespace=mikumart
```

## 8. Persistent Storage

- PV: Storage resource in the cluster.
- PVC: Request for storage by an application.
- StorageClass: Defines how storage can be provisioned.

```mermaid
flowchart TD
    P[Pod] --> C[PVC]
    C --> V[PV]
    V --> S[Storage]
```

Commands:

```bash
kubectl get pv
kubectl get pvc -n mikumart
kubectl get storageclass
kubectl describe pvc mikumart-data -n mikumart
```

## 9. Ingress and Ingress Controller

Ingress defines HTTP/HTTPS routing rules.

Ingress Controller implements those rules and routes incoming traffic.

Examples of controllers:
- Traefik
- NGINX Ingress Controller

```mermaid
flowchart TD
    U[External Client] --> IC[Ingress Controller]
    IC --> I[Ingress Rules]
    I --> S1[Frontend Service]
    I --> S2[Backend Service]
    S1 --> P1[Frontend Pods]
    S2 --> P2[Backend Pods]
```

In our lab:
- Traefik is the Ingress Controller.
- mikumart-ingress contains routing rules.
- `/` routes to frontend-service.
- `/api` routes to backend-service.

Commands:

```bash
kubectl get ingress -n mikumart
kubectl describe ingress mikumart-ingress -n mikumart
kubectl get ingressclass
kubectl get pods -n traefik
```

## 10. Health Checks and Resources

**Liveness Probe:** Checks whether a container should be restarted.

**Readiness Probe:** Checks whether a container is ready to receive traffic.

**Resource Requests:** Resources Kubernetes uses when scheduling a container.

**Resource Limits:** Maximum CPU or memory a container can use.

Inspect:

```bash
kubectl describe pod <pod-name> -n mikumart
kubectl top pods -n mikumart
kubectl top nodes
```

## 11. Scaling and Rollouts

Scale an application:

```bash
kubectl scale deployment frontend --replicas=3 -n mikumart
```

Check rollout:

```bash
kubectl rollout status deployment/frontend -n mikumart
kubectl rollout history deployment/frontend -n mikumart
```

Undo a deployment:

```bash
kubectl rollout undo deployment/frontend -n mikumart
```

Rollback to a specific revision:

```bash
kubectl rollout undo deployment/frontend \
  --to-revision=6 \
  -n mikumart
```

A rollback creates a new revision using the previous Pod template. Revision numbers do not go backwards.

## 12. Troubleshooting

| Status / Issue | Meaning | First check |
|---|---|---|
| Pending | Pod cannot be scheduled or is waiting | `kubectl describe pod` |
| ImagePullBackOff | Image cannot be pulled | Check image and registry |
| CrashLoopBackOff | Container repeatedly exits | `kubectl logs` |
| Running but inaccessible | Application or networking issue | Check Service and endpoints |
| PVC Pending | Storage request not fulfilled | Check PVC and StorageClass |

Useful commands:

```bash
kubectl get pods -A
kubectl describe pod <pod-name> -n mikumart
kubectl logs <pod-name> -n mikumart
kubectl logs <pod-name> --previous -n mikumart
kubectl get events -n mikumart --sort-by=.metadata.creationTimestamp
kubectl get services -n mikumart
kubectl get endpoints -n mikumart
```

## 13. Our MikuMart Hands-on Lab

We practiced:

- Created a KIND cluster.
- Installed Traefik using Helm.
- Created frontend and backend Deployments.
- Exposed applications using Services.
- Configured Ingress routing.
- Created ConfigMaps and Secrets.
- Scaled frontend replicas.
- Configured readiness and liveness probes.
- Set CPU and memory requests/limits.
- Created PVC and verified data persistence.
- Simulated ImagePullBackOff and CrashLoopBackOff.
- Practiced rollout history and rollback.

## 14. Kubernetes in DevOps

Kubernetes helps DevOps engineers:
- Deploy applications reliably.
- Scale workloads.
- Manage service communication.
- Handle application configuration and storage.
- Perform rolling updates and rollbacks.
- Troubleshoot production workloads.
