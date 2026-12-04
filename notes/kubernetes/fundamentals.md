# Kubernetes Fundamentals

Concepts and CLI. Objects in YAML: `objects.md`. Project: `projects/k8s-guestbook.md`. Source: weeks 19-21.

## Kubernetes vs Docker
- **Docker** builds images and runs containers on **one machine**.
- **Kubernetes** orchestrates containers **across machines**: keeps N copies running, replaces dead ones, rolling updates, load balancing, scaling, config and secrets.
- It doesn't build images and delegates running them to a container runtime (containerd). Docker-built images work because they follow the OCI standard.
- Compose is the closest comparison, but it is single-host and has no continuous reconciliation.

## Cluster components
| Where | Component | Job |
|---|---|---|
| Control plane | API server | The only front door; `kubectl` and all components talk to it |
| Control plane | etcd | Stores the desired state |
| Control plane | Scheduler | Picks a node for each new Pod |
| Control plane | Controller manager | Runs control loops that make reality match desired state |
| Worker | kubelet | Makes sure assigned containers are running |
| Worker | Container runtime | Runs them (containerd) |
| Worker | kube-proxy | Forwarding rules for Services |

## Declarative model
I submit a description of what should exist; controllers keep working until the cluster matches it. Ansible converges once per run and stops looking; Kubernetes never stops.
Every object has `apiVersion`, `kind`, `metadata`; most have `spec` (what I want), and the cluster fills `status`. ConfigMap and Secret use `data`/`stringData` instead of `spec`.

## What `kubectl apply` actually does
1. API server saves the Deployment in etcd. No containers yet.
2. Deployment controller creates a ReplicaSet.
3. ReplicaSet controller creates Pod records (no node yet).
4. Scheduler assigns a node to each.
5. kubelet tells containerd to pull and start (`ContainerCreating` -> `Running`).

Components don't talk to each other; they read and write records through the API server.

- **Deleted Pod comes back** as a *new* Pod (new name and IP).
- **Rolling update:** a template change (e.g. image) creates a second ReplicaSet that scales up while the old scales down. Changing only `replicas` does not.
- **Pod name** = Deployment name + ReplicaSet hash + random suffix.
- **Ownership:** Deployment -> ReplicaSet -> Pods (ownerReferences). Deleting the Deployment removes everything below.

## Labels and selectors
Objects find each other by labels, not names.
- Relabel a Pod (`app=stranger`): the ReplicaSet releases it and starts a replacement; the old Pod runs on as an orphan and leaves the Service endpoints.
- Relabel it back: it is adopted again and the newest Pod is deleted to return to the replica count.
- A wrong **Service** selector gives **no error**, just empty endpoints.
- A **Deployment** selector that doesn't match its template labels is rejected at `apply`. The selector can't be changed later.

## Setup (Docker Desktop)
Settings -> Kubernetes -> Enable. Check `kubectl config current-context` before running anything (expected: `docker-desktop`). In PowerShell use `curl.exe`.

## Commands
Pattern: `kubectl <verb> <type> <name>`

| Command | What it does |
|---|---|
| `kubectl apply -f file.yaml` | Create or update from a file |
| `kubectl get pods` | List (also `nodes`, `services`, `deployments`, `rs`, `endpoints`, `endpointslices`) |
| `kubectl describe pod <name>` | Details plus **Events** |
| `kubectl logs <pod>` | Container logs |
| `kubectl get events` | Cluster events |
| `kubectl delete -f file.yaml` / `delete pod <name>` | Delete |
| `kubectl create deployment web --image=nginx --replicas=3` | Imperative; for tests |
| `... --dry-run=client -o yaml` | Print starter YAML without creating anything |
| `kubectl explain deployment.spec.selector` | Field documentation |
| `kubectl get deployment web -o yaml` | Full object including `status` |
| `kubectl rollout status deployment/web` | Watch an update |
| `kubectl rollout undo deployment/web` | Roll back |
| `kubectl port-forward service/web 8080:80` | local:remote, until Ctrl+C |
| `kubectl config current-context` | Which cluster I'm on |

## Debugging habit
`get pods` -> `describe pod` -> `logs` -> `get events`.

## Gotchas
- `rollout undo` changes the live object, **not my YAML**. The next `apply` rolls forward again. Fix the file.
- `port-forward` to a Service tunnels to **one Pod** chosen at start, so it doesn't test load balancing or a selector change. Use `kubectl get endpoints <svc>`.
