# Hello TypeScript — Kubernetes Deployment

A hands-on Kubernetes reference deployment for a containerized TypeScript HTTP server running on Node.js. This repository demonstrates how to deploy an application image from Docker Hub, expose it through a Kubernetes Service, scale replicas, monitor readiness, and manage rolling updates.

The application image is built for `linux/amd64` and `linux/arm64`. The TypeScript source code and Dockerfile are not included in this repository; Kubernetes pulls the prebuilt image directly from Docker Hub.

- **Docker Hub:** [huachenlihx/hello-ts](https://hub.docker.com/r/huachenlihx/hello-ts)
- **Image tags:** [Docker Hub tags](https://hub.docker.com/r/huachenlihx/hello-ts/tags)
- **Current deployment image:** `docker.io/huachenlihx/hello-ts:1.0.0`

## Overview

The HTTP server returns TypeScript example results, the serving hostname, and request timing information. The hostname helps identify which Kubernetes Pod handles a request.

This reference configuration uses:

| Component | Configuration |
| --- | --- |
| Namespace | `hello-typescript` |
| Deployment | `hello-ts-deployment` |
| Container | `hello-ts` |
| Replicas | 3 |
| Service | `hello-ts-service` |
| Service type | `NodePort` |
| Service port | `80` |
| Container port | `8080` |
| Local browser URL (port-forward) | `http://localhost:8080/` |
| Image pull policy | `Always` |
| Update strategy | RollingUpdate (`maxUnavailable: 0`, `maxSurge: 1`) |
| Health checks | HTTP readiness and liveness probes on `/` |

```mermaid
flowchart TD
    H[Docker Hub: hello-ts:1.0.0]
    subgraph K["Kubernetes cluster"]
        subgraph N["Namespace: hello-typescript"]
            D[Deployment: hello-ts-deployment]
            S[NodePort Service: hello-ts-service / port 80]
            P1[Pod 1 / port 8080]
            P2[Pod 2 / port 8080]
            P3[Pod 3 / port 8080]
            D -. manages .-> P1
            D -. manages .-> P2
            D -. manages .-> P3
            S --> P1
            S --> P2
            S --> P3
        end
    end
    H -. image pull .-> P1
    H -. image pull .-> P2
    H -. image pull .-> P3
    B[Local client] --> S
```

The diagram represents Service traffic. `kubectl port-forward service/...` instead selects a single Pod and forwards to its target port; it does not load balance across the three Pods.

## Repository structure

```text
hello_typescript_kubernetes/
├── .gitignore
├── namespace.yaml
├── deployment.yaml
├── service.yaml
└── README.md
```

| File | Purpose |
| --- | --- |
| `namespace.yaml` | Creates the dedicated application namespace. |
| `deployment.yaml` | Defines three replicas, the Docker Hub image, health probes and rolling update strategy. |
| `service.yaml` | Exposes ready matching Pods using a NodePort Service. |

## Prerequisites

- A running Kubernetes cluster and a working `kubectl` client.
- Network access to Docker Hub from the cluster.
- For local development: [Minikube](https://minikube.sigs.k8s.io/docs/start/) and Docker Desktop (or another supported driver).
- A free local TCP port `8080` for the browser example.

The manifests assume the image can be pulled anonymously. If the Docker Hub repository is private, see [Private image access](#private-image-access) before applying the Deployment.

## Quick start

### 1. Start a local cluster (Minikube users only)

If you already have a suitable cluster, skip this step. For a local Docker-based Minikube profile:

```bash
minikube -p local-k8s start --driver=docker --cpus=4 --memory=4096
```

Confirm the intended context before applying resources:

```bash
kubectl config current-context
kubectl get nodes
```

### 2. Deploy the application

Run from the directory containing the three YAML manifests:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Wait for the Deployment to become available:

```bash
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
kubectl get all -n hello-typescript
```

The expected result is three ready Pods, a Deployment showing `3/3`, and a NodePort Service. The assigned NodePort, Pod names and IP addresses vary by cluster.

### 3. Access the application at a fixed local URL

```bash
kubectl port-forward -n hello-typescript service/hello-ts-service 8080:80
```

Keep this terminal open. Visit [http://localhost:8080/](http://localhost:8080/) or test from another terminal:

```bash
curl -fsS http://localhost:8080/
```

The response includes the serving hostname and request timing. Each refresh sends a new HTTP request.

If local port `8080` is occupied, identify the listener (macOS/Linux):

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
docker ps --filter publish=8080
```

Stop the conflicting process only if it is safe to do so, or use `18080:80` instead and open `http://localhost:18080/`.

### 4. Alternative: access the NodePort Service through Minikube

On macOS with the Docker driver:

```bash
minikube -p local-k8s service hello-ts-service -n hello-typescript --url
```

Use the actual URL returned and keep the tunnel terminal open. Unlike port-forwarding to one selected Pod, this Service access path can be used to observe traffic distribution across ready replicas. Repeated hostnames are normal; round-robin ordering is not guaranteed.

## Daily operations

Once deployed, the namespace, Deployment and Service normally persist across `minikube stop` and `minikube start`. You do not need to recreate them every day.

| Operation | Standard command |
| --- | --- |
| List namespaces | `kubectl get namespaces` |
| Check application resources | `kubectl get all -n hello-typescript` |
| Wait for readiness | `kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s` |
| View Pods | `kubectl get pods -n hello-typescript -o wide` |
| Inspect Service endpoints | `kubectl get endpointslices -n hello-typescript -l kubernetes.io/service-name=hello-ts-service` |
| View container logs | `kubectl logs deployment/hello-ts-deployment -n hello-typescript --all-containers=true` |
| View rollout history | `kubectl rollout history deployment/hello-ts-deployment -n hello-typescript` |
| Restart Pods | `kubectl rollout restart deployment/hello-ts-deployment -n hello-typescript` |

### Local Minikube wrapper (optional)

The author's local setup uses a custom `mk` wrapper with profile `local-k8s`. It is not included in this repository and is not required. Standard `kubectl` and `minikube` commands above are the portable alternative.

| Standard command | Author's local equivalent |
| --- | --- |
| `minikube -p local-k8s start` | (`mk start`) |
| `kubectl apply -f namespace.yaml` | (`mk kubectl -- apply -f namespace.yaml`) |
| `kubectl apply -f deployment.yaml` | (`mk kubectl -- apply -f deployment.yaml`) |
| `kubectl apply -f service.yaml` | (`mk kubectl -- apply -f service.yaml`) |
| `kubectl get all -n hello-typescript` | (`mk kubectl -- get all -n hello-typescript`) |
| `kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s` | (`mk kubectl -- rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s`) |
| `kubectl port-forward -n hello-typescript service/hello-ts-service 8080:80` | (`mk kubectl -- port-forward -n hello-typescript service/hello-ts-service 8080:80`) |
| `minikube -p local-k8s service hello-ts-service -n hello-typescript --url` | (`mk service hello-ts-service -n hello-typescript --url`) |
| `minikube -p local-k8s stop` | (`mk stop`) |

Run one equivalent command, not both. Ensure that standalone `kubectl` targets the same intended cluster if switching between clients.

### Scale replicas

```bash
kubectl scale deployment/hello-ts-deployment -n hello-typescript --replicas=3
# (mk kubectl -- scale deployment/hello-ts-deployment -n hello-typescript --replicas=3)
```

The supplied manifest already declares three replicas. To change the desired count permanently, edit `spec.replicas` in `deployment.yaml` and apply it again.

### Update the application

For a new release, publish a distinct image tag to Docker Hub, change the `image` field in `deployment.yaml`, and apply the updated manifest:

```bash
kubectl apply -f deployment.yaml
# (mk kubectl -- apply -f deployment.yaml)
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
# (mk kubectl -- rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s)
```

If the same image tag was deliberately republished, restart the Deployment to replace the running Pods. The `Always` pull policy resolves the registry tag when containers start; it does not continuously update running containers.

```bash
kubectl rollout restart deployment/hello-ts-deployment -n hello-typescript
# (mk kubectl -- rollout restart deployment/hello-ts-deployment -n hello-typescript)
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
# (mk kubectl -- rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s)
```

Reestablish port forwarding if the selected Pod was replaced. Prefer distinct immutable version tags for reliable reproducibility and rollback.

### Roll back a Deployment

```bash
kubectl rollout history deployment/hello-ts-deployment -n hello-typescript
# (mk kubectl -- rollout history deployment/hello-ts-deployment -n hello-typescript)
kubectl rollout undo deployment/hello-ts-deployment -n hello-typescript
# (mk kubectl -- rollout undo deployment/hello-ts-deployment -n hello-typescript)
```

Use this only when a previous revision exists. Restore the intended image tag in the manifest as well, so a later `apply` does not undo the rollback.

## Optional Docker smoke test

The image can also be run directly without Kubernetes:

```bash
docker pull huachenlihx/hello-ts:1.0.0
docker run --rm -p 127.0.0.1:8080:8080 huachenlihx/hello-ts:1.0.0
```

Visit [http://localhost:8080/](http://localhost:8080/). Stop the container with `Ctrl+C` before using the same port for Kubernetes port forwarding. If the image is private, authenticate using `docker login` first.

## Private image access

If Docker Hub requires authentication, create the namespace first, then configure an image-pull Secret in `hello-typescript` and reference it under `spec.template.spec.imagePullSecrets` in `deployment.yaml`. Follow the [Kubernetes private registry guide](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/). Use a read-only registry credential where possible, and never commit credentials to GitHub. A host-side `docker login` alone is not a portable way to authenticate Kubernetes image pulls.

## Cleanup

Stop the local port-forward or Service tunnel using `Ctrl+C`.

To remove only the application Deployment and Service:

```bash
kubectl delete -f service.yaml -f deployment.yaml
# (mk kubectl -- delete -f service.yaml -f deployment.yaml)
```

To remove the entire dedicated namespace instead:

```bash
kubectl delete -f namespace.yaml
# (mk kubectl -- delete -f namespace.yaml)
```

**Warning:** Namespace deletion also removes all namespaced resources inside it, including Secrets and rollout history. It does not delete the Docker Hub image. Do not use it for routine daily shutdown.

To stop the local cluster while preserving the deployed configuration:

```bash
minikube -p local-k8s stop
# (mk stop)
```

Stopping the cluster also pauses other workloads in that profile.

## References

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Minikube application access](https://minikube.sigs.k8s.io/docs/handbook/accessing/)

## Author

Developed and maintained by Hua Chen ([GitHub](https://github.com/huachenlihx)).
