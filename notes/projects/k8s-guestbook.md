# Project: Kubernetes Guestbook

Concepts: `kubernetes/fundamentals.md`, `kubernetes/objects.md`. Full setup: the repo README (`crumples06/k8s-guestbook`).

## Goal
Practise core Kubernetes: a Flask + MySQL API with 3 replicas behind a Service and Ingress. Responses name the serving Pod, so load balancing is visible.

## Traffic path
`Ingress -> Service guestbook-api:80 -> 3 API Pods:3000 -> Service mysql:3306 -> mysql-0 -> PVC data-mysql-0 (1Gi)`

## Files
| File | Contents |
|---|---|
| `k8s/config.yaml` | ConfigMap `guestbook-config`, Secret `mysql-secret` |
| `k8s/mysql.yaml` | Service + StatefulSet with `mysqladmin ping` readiness probe |
| `k8s/api.yaml` | Deployment (init container waits for MySQL, probes, resources) + Service |
| `k8s/ingress.yaml` | Host `localhost`, path `/` to the API |

## Deploy
```bash
docker build -t guestbook-api:1.0 -f app/dockerfile app/
kubectl apply -f k8s/config.yaml
kubectl apply -f k8s/mysql.yaml
kubectl rollout status statefulset/mysql
kubectl apply -f k8s/api.yaml -f k8s/ingress.yaml
```

## Lessons
- Ingress routes by `Host` header. With `host: guestbook.local`, curl needs `-H "Host: guestbook.local"`; I changed the rule to `localhost`.
- A database gets a StatefulSet, not a Deployment.
- `kubectl apply -f k8s/` applies alphabetically, so API Pods can briefly show `CreateContainerConfigError`.

## Known limitations (from the README)
- Plain-text Secrets committed to git; changing the Secret does not change the existing MySQL password.
- `/healthz` doesn't check the database.
- Single MySQL instance; the `mysql` Service is not headless.
- No input length validation, auth, rate limiting or pagination.
- 128Mi memory limit may be tight.
- Ingress NGINX retirement affects this setup (see `kubernetes/objects.md`).
