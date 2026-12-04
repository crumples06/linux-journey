# Kubernetes Objects

Concepts: `fundamentals.md`. Real manifests: the `k8s-guestbook` repo. Source: weeks 19, 21.

| Object | `apiVersion` | Purpose |
|---|---|---|
| Pod | `v1` | Smallest unit; disposable |
| Deployment | `apps/v1` | N replicas, rolling updates, rollbacks (via ReplicaSet) |
| ReplicaSet | `apps/v1` | Keeps a set number of Pods |
| StatefulSet | `apps/v1` | Pods with stable identity and storage |
| Service | `v1` | Stable address in front of Pods |
| ConfigMap | `v1` | Non-sensitive key/value config |
| Secret | `v1` | Passwords, tokens, keys |
| Ingress | `networking.k8s.io/v1` | HTTP routing from outside to Services |
| Namespace | `v1` | Grouping inside a cluster |

## Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web          # which Pods are mine
  template:             # Pod blueprint
    metadata:
      labels:
        app: web        # must match the selector
    spec:
      containers:       # list; extra entries are sidecars
        - name: nginx
          image: nginx:1.27
```
Per-container fields:
- `resources`: requests (what the scheduler reserves) and limits. Exceeding a memory limit -> `OOMKilled`.
- `readinessProbe`: decides whether the Pod receives traffic.
- `livenessProbe`: decides whether the container is restarted; `initialDelaySeconds` gives startup time.
- `envFrom.configMapRef`: all keys as env vars. `env[].valueFrom.secretKeyRef`: one key.
- `imagePullPolicy: IfNotPresent`: use an image already on the node.

## Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web          # also the DNS name
spec:
  selector:
    app: web         # plain map, no matchLabels
  ports:
    - port: 80       # Service port
      targetPort: 80 # container port
```
- Works via: selector -> EndpointSlice (ready Pod IPs) -> virtual ClusterIP programmed by kube-proxy -> DNS name.
- DNS: `web`, `web.default`, `web.default.svc.cluster.local`.
- Knows nothing about Deployments; it only sees labels.

| Type | Reachable |
|---|---|
| `ClusterIP` (default) | Inside the cluster only |
| `NodePort` | A static port on every node |
| `LoadBalancer` | Externally via a cloud load balancer |
| `ExternalName` | CNAME alias to an external DNS name |

## ConfigMap and Secret
- ConfigMap values go under `data` and must be strings (quote ports: `"3306"`).
- Secret: `stringData` accepts plain text; it is stored base64-encoded. **Base64 is not encryption.**

## Ingress
- Rules only; **does nothing without an ingress controller**.
- `ingressClassName` picks the controller; `rules[].host` is matched against the `Host` header.
- Each path needs `pathType` (`Exact` or `Prefix`) and `backend.service.name` + `backend.service.port` (`number` or `name`).
- **Ingress NGINX (the community `ingress-nginx` controller) was announced for retirement in March 2026**: no further releases or security fixes. The Ingress object itself is a separate thing. See https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/

## StatefulSet
- Stable Pod names (`mysql-0`) and storage that follows them.
- `serviceName`: the governing Service. Per-Pod DNS names need that Service to be headless.
- `volumeClaimTemplates` creates one PVC per Pod; mount it with `containers[].volumeMounts` using the same name.
- Deleting or scaling down does **not** delete the PVCs.

## Look up any field
`kubectl explain deployment.spec.template.spec.containers.readinessProbe`
