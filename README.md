# Hello TypeScript — Kubernetes Deployment

A hands-on Kubernetes reference deployment for a containerized TypeScript HTTP server running on Node.js. This repository demonstrates application deployment, service discovery, scaling, rolling updates, health checks, persistent storage and externalized application configuration using a prebuilt Docker image.

The project includes two ConfigMap approaches in the same application: environment variables for startup configuration and read-only mounted files for dynamically updated configuration. It also uses a PersistentVolumeClaim (PVC) to retain application startup logs across Pod replacements.

- **Docker Hub:** [huachenlihx/hello-ts](https://hub.docker.com/r/huachenlihx/hello-ts)
- **Image tags:** [Docker Hub tags](https://hub.docker.com/r/huachenlihx/hello-ts/tags)
- **Current deployment image:** `docker.io/huachenlihx/hello-ts:1.0.3`
- **Reference environment:** ARM64 macOS, Docker Desktop and Minikube (`local-k8s`)

The TypeScript source code and Dockerfile are not included in this Kubernetes repository. The supplied manifests use prebuilt container images. No Node.js installation or application build is needed to deploy them. Confirm that the selected image tag is available for your cluster's CPU architecture before deploying; the local exercise was tested on ARM64.

## Features

- Dedicated namespace and a three-replica Deployment managed by Kubernetes.
- NodePort Service with a stable service endpoint and optional local port forwarding.
- HTTP readiness and liveness probes, scaling, rolling updates and rollback.
- Persistent application startup logs stored in a 1 Gi PVC mounted at `/data`.
- A non-root application container and an init container that prepares storage permissions.
- Non-sensitive configuration imported from a ConfigMap through `envFrom` and projected as read-only files at `/config`.
- Configuration changes without rebuilding or publishing a Docker image.
- Dynamic file-based configuration updates without replacing Pods or restarting application containers.
- Declarative YAML manifests with client-side generation, server-side validation and verification commands.

## Overview

The HTTP server returns TypeScript example results, configuration from both sources, the serving hostname, Toronto request time and request-processing duration. The hostname helps identify which Kubernetes Pod handled a request. The `/logs` endpoint displays application startup logs stored on the mounted PVC.

| Component | Configuration |
| --- | --- |
| Namespace | `hello-typescript` |
| Deployment | `hello-ts-deployment` |
| Application container | `hello-ts` |
| Pod label / selector | `app: hello-ts-http` |
| Replicas | `3` |
| Service | `hello-ts-service` |
| Service type | `NodePort` |
| Service port / container port | `80` / `8080` |
| Local browser URL | `http://localhost:8080/` |
| Docker image | `docker.io/huachenlihx/hello-ts:1.0.3` |
| Image pull policy | `Always` |
| Update strategy | RollingUpdate (`maxUnavailable: 0`, `maxSurge: 1`) |
| Health checks | HTTP readiness and liveness probes on `/` |
| ConfigMap | `hello-ts-config` |
| Environment configuration | `envFrom.configMapRef` |
| Mounted configuration | `/config` (read-only) |
| PVC | `hello-ts-pvc` |
| Storage | `1Gi`, `ReadWriteOnce`, `Filesystem`, StorageClass `standard` |
| Persistent data directory | `/data` (`DATA_DIR=/data`) |
| Init container | `init-volume-permissions` (`busybox:1.37`) |

```mermaid
flowchart TD
    H["Docker Hub: hello-ts:1.0.3"]
    B["Local client"]
    subgraph K["Kubernetes cluster"]
        subgraph N["Namespace: hello-typescript"]
            S["NodePort Service: hello-ts-service / port 80"]
            D["Deployment: hello-ts-deployment"]
            C["ConfigMap: hello-ts-config"]
            V["PVC: hello-ts-pvc / 1 Gi"]
            P1["Pod 1 / port 8080"]
            P2["Pod 2 / port 8080"]
            P3["Pod 3 / port 8080"]
            D -. manages .-> P1
            D -. manages .-> P2
            D -. manages .-> P3
            S --> P1
            S --> P2
            S --> P3
            C -->|envFrom and /config| P1
            C -->|envFrom and /config| P2
            C -->|envFrom and /config| P3
            V --- P1
            V --- P2
            V --- P3
        end
    end
    H -. image pull .-> D
    B --> S
```

The diagram represents Service traffic. `kubectl port-forward service/...` selects a single Pod and forwards to its target port; it does not load balance across replicas. The PVC is shared by the three Pods in the single-node Minikube reference environment.

## Repository structure

```text
hello_typescript_kubernetes/
├── .dockerignore
├── .gitignore
├── namespace.yaml
├── configmap.yaml
├── pvc.yaml
├── deployment.yaml
├── service.yaml
└── README.md
```

| File | Purpose |
| --- | --- |
| `namespace.yaml` | Creates the dedicated namespace. |
| `configmap.yaml` | Defines the three non-sensitive application configuration values. |
| `pvc.yaml` | Requests persistent storage for application startup logs. |
| `deployment.yaml` | Defines the image, three replicas, health probes, init container, configuration injection, volume mounts and rolling update strategy. |
| `service.yaml` | Exposes matching ready Pods through a NodePort Service. |
| `.gitignore` | Excludes local scripts, environment files, credentials, logs and learning notes. |
| `.dockerignore` | Defines Docker build-context exclusions; no Docker build is required by this repository. |

The author's local working directory also contains `mk.sh`, `alias.sh`, `port-forward.sh` and Markdown learning guides. These are local-only files under the current `.gitignore` rules and are not required for the portable quick start below.

## Prerequisites

- A running Kubernetes cluster and a working `kubectl` client.
- Network access to the container registries for the application and BusyBox images, or equivalent preloaded images with suitable pull policies.
- A StorageClass named `standard` that can provision a 1 Gi `ReadWriteOnce` filesystem volume. If your cluster uses a different class, adjust `pvc.yaml` before the initial deployment.
- For local development: [Minikube](https://minikube.sigs.k8s.io/docs/start/) and Docker Desktop (or another supported driver).
- A free local TCP port `8080` for the browser example.

The manifest uses `Always` for the application image and assumes that it can be pulled from Docker Hub. If the repository is private, see [Private image access](#private-image-access). For a local-only image, see [Local image testing](#local-image-testing-minikube).

**Storage scope:** The supplied PVC is intended for the single-node learning environment. `ReadWriteOnce` allows mounting read-write on one node, not necessarily only one Pod. A multi-node cluster may need different storage or workload design; this example is not a production distributed logging architecture. The init container requires permission to run as UID 0 and change the mounted directory's ownership; restricted cluster policies or certain storage backends may require an alternative permissions strategy.

## Quick start

### 1. Start a local cluster (Minikube users only)

If you already have a suitable cluster, skip the start command. For a local Docker-based Minikube profile:

```bash
minikube -p local-k8s start --driver=docker --cpus=4 --memory=4096
```

Confirm the context and storage configuration before applying resources:

```bash
kubectl config current-context
kubectl get nodes
kubectl get storageclass
```

Ensure that `kubectl` points to the intended cluster. If you use a custom Minikube kubeconfig, use the matching wrapper or `minikube -p local-k8s kubectl --` instead of the standalone `kubectl` commands.

### 2. Deploy the application

Run from the directory containing the five YAML manifests. Create the namespace first, then the ConfigMap and PVC, before deploying the application.

```bash
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f pvc.yaml
kubectl apply --dry-run=server -f deployment.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

The included ConfigMap is sufficient to run the application; a local `.env` file is not required.

Wait for the Deployment and verify the resources:

```bash
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
kubectl get deployments,replicasets,pods,services,pvc,configmaps -n hello-typescript
```

Expected stable state: Deployment `3/3` ready, three Running Pods, a NodePort Service, PVC `Bound` and ConfigMap `hello-ts-config` with three data entries. Pod names, IP addresses and the allocated NodePort vary by cluster. If the PVC is not bound or the rollout fails, inspect the relevant resources before proceeding.

### 3. Access the application at a fixed local URL

```bash
kubectl port-forward -n hello-typescript service/hello-ts-service 8080:80
```

Keep this terminal open. Visit [http://localhost:8080/](http://localhost:8080/) or test from another terminal:

```bash
curl -fsS http://localhost:8080/
curl -fsS http://localhost:8080/logs
```

On a fresh deployment using the supplied ConfigMap, both configuration sections should initially show the same values:

```text
Hello, TypeScript [V1.0.1]

--- Configuration from environment variables ---
App name: Hello Kubernetes TypeScript
Demo mode: kubernetes
Message: Kubernetes ConfigMap updated without restarting Pods

--- Configuration from mounted files ---
App name: Hello Kubernetes TypeScript
Demo mode: kubernetes
Message: Kubernetes ConfigMap updated without restarting Pods

--- Application information ---
Addition: 5
Circle: 12.57
Rectangle: 12
User: {"id":"123","name":"Bob","age":31}
Served by: hello-ts-deployment-<pod-suffix>
```

The response also includes request timing. The application banner (`V1.0.1`) is a source-code marker and is independent of the container image tag (`1.0.3`). Existing containers from an earlier ConfigMap update may still display older environment values; this is expected and is explained below.

If local port `8080` is occupied, identify the listener (macOS/Linux):

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
docker ps --filter publish=8080
```

Stop the conflicting process only if safe, or forward `18080:80` instead and use `http://localhost:18080/`.

### 4. Alternative: access the NodePort Service through Minikube

On macOS with the Docker driver:

```bash
minikube -p local-k8s service hello-ts-service -n hello-typescript --url
```

Use the returned URL and keep the tunnel terminal open. This Service access path can be used to observe traffic distribution across ready replicas. Repeated hostnames are normal; round-robin ordering is not guaranteed.

## ConfigMap — startup and dynamic application configuration

The supplied `configmap.yaml` contains the current configuration:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hello-ts-config
  namespace: hello-typescript
data:
  APP_NAME: Hello Kubernetes TypeScript
  DEMO_MODE: kubernetes
  APP_MESSAGE: Kubernetes ConfigMap updated without restarting Pods
```

The Deployment consumes this single ConfigMap in two different ways:

```mermaid
flowchart LR
    C["hello-ts-config"] --> E["envFrom: startup environment"]
    C --> M["ConfigMap volume: /config"]
    E --> A["TypeScript: process.env"]
    M --> F["TypeScript: readFileSync on each request"]
    A --> R["HTTP response"]
    F --> R
```

### 1. Environment variables (`envFrom`)

The application container imports all ConfigMap keys at startup:

```yaml
envFrom:
  - configMapRef:
      name: hello-ts-config
env:
  - name: DATA_DIR
    value: /data
```

The TypeScript application reads `process.env.APP_NAME`, `process.env.DEMO_MODE` and `process.env.APP_MESSAGE`, using fallback values if they are undefined. The explicit `DATA_DIR` setting remains independent of the ConfigMap. Explicit `env` values take precedence over conflicting keys imported through `envFrom`.

Verify the startup configuration in a Pod:

```bash
kubectl exec deployment/hello-ts-deployment -n hello-typescript -c hello-ts -- \
  printenv APP_NAME DEMO_MODE APP_MESSAGE DATA_DIR
```

### 2. ConfigMap mounted as read-only files

The application container mounts the ConfigMap alongside the existing PVC. The relevant parts of `deployment.yaml` are:

```yaml
# Under spec.template.spec.containers[...]:
volumeMounts:
  - name: hello-ts-storage
    mountPath: /data
  - name: hello-ts-config-volume
    mountPath: /config
    readOnly: true
```

```yaml
# Under spec.template.spec:
volumes:
  - name: hello-ts-storage
    persistentVolumeClaim:
      claimName: hello-ts-pvc
  - name: hello-ts-config-volume
    configMap:
      name: hello-ts-config
```

Kubernetes exposes each ConfigMap key as a file:

```text
/config/
├── APP_NAME
├── DEMO_MODE
└── APP_MESSAGE
```

The application opens each configuration file on every HTTP request (for example, `readFileSync('/config/APP_MESSAGE', 'utf8')`). Consequently, it can display new configuration once Kubernetes has propagated the updated files. No PVC or init container is required for the ConfigMap volume itself.

Inspect the projected files and symbolic links:

```bash
kubectl exec deployment/hello-ts-deployment -n hello-typescript -c hello-ts -- ls -la /config
kubectl exec deployment/hello-ts-deployment -n hello-typescript -c hello-ts -- cat /config/APP_MESSAGE
```

Kubernetes uses timestamped directories and an atomic symbolic-link switch (`..data`) to update projected content. The application can continue opening the same path. An application that only reads its files at startup would not automatically reload its in-memory configuration.

| Behaviour | Environment variables | Mounted files |
| --- | --- | --- |
| Application access | `process.env` | File reads |
| Source | `envFrom` | ConfigMap volume |
| Configuration availability | Container startup | Current projected file content |
| Running containers receive updates | No | Eventually, when the file is re-read |
| Pod replacement needed for updated values | Yes, via a rolling restart in this workflow | No |
| Docker image rebuild needed for value changes | No | No |

Mounted updates are asynchronous across Pods. Do not use a `subPath` mount if you require automatic ConfigMap file updates. Never place passwords, tokens or other sensitive values in a ConfigMap, the public response or these tracked manifests.

### 3. Generate a ConfigMap from a local `.env` file (optional)

This is useful when maintaining a separate application source project, such as `ts_hello_typescript`. For a clone of this Kubernetes-only repository, simply edit the included `configmap.yaml` instead.

Create a non-sensitive `.env` in the application project root (the parent of `hello_typescript_kubernetes/`), with simple unquoted `KEY=VALUE` pairs:

```dotenv
APP_NAME=Hello Kubernetes TypeScript
DEMO_MODE=kubernetes
APP_MESSAGE=Kubernetes ConfigMap updated without restarting Pods
```

From `hello_typescript_kubernetes/`, generate a candidate manifest:

```bash
kubectl create configmap hello-ts-config \
  --from-env-file=../.env \
  -n hello-typescript \
  --dry-run=client -o yaml > configmap.generated.yaml
```

Author's local Minikube equivalent (run instead of the standard command):

```bash
mk kubectl -- create configmap hello-ts-config \
  --from-env-file=../.env \
  -n hello-typescript \
  --dry-run=client -o yaml > configmap.generated.yaml
```

Review the candidate before replacing the tracked manifest. `--dry-run=client` generates YAML without creating a Kubernetes resource; `--dry-run=server` validates against the running API server without persisting the resource. Shell redirection overwrites its destination, so a separate candidate file helps protect the existing manifest if generation fails.

```bash
cat configmap.generated.yaml
kubectl apply --dry-run=server -f configmap.generated.yaml
# Only after successful generation, review and validation:
mv configmap.generated.yaml configmap.yaml
kubectl apply -f configmap.yaml
kubectl describe configmap hello-ts-config -n hello-typescript
```

The `../.env` path is relative to the working directory; adjust it if your file is elsewhere. Use only non-sensitive configuration. `.env` is not needed at container runtime, and the generated ConfigMap may be committed only after reviewing its values.

### 4. Update mounted configuration without restarting Pods

To reproduce the dynamic-update experiment on a fresh deployment, first verify both configuration sources contain the same message. Record the current Pod identities and container restart counts:

```bash
kubectl get pods -n hello-typescript -l app=hello-ts-http --sort-by=.metadata.name \
  -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid,CONTAINER_ID:.status.containerStatuses[0].containerID,RESTARTS:.status.containerStatuses[0].restartCount' \
  > /tmp/hello-ts-pods-before.txt
```

Edit only `APP_MESSAGE` in `configmap.yaml` (or update `.env` and regenerate the manifest as shown above). For a fresh clone, choose a new value distinct from the supplied one, for example:

```yaml
APP_MESSAGE: Dynamic configuration updated in a running Kubernetes Pod
```

Validate and apply the ConfigMap:

```bash
kubectl apply --dry-run=server -f configmap.yaml
kubectl apply -f configmap.yaml
kubectl describe configmap hello-ts-config -n hello-typescript
```

**Do not restart the Deployment for this experiment.** No change to the image, Deployment, PVC or Service is required.

Refresh the browser or observe both message lines from a terminal while port forwarding is active:

```bash
while true; do
  date
  curl -fsS http://localhost:8080/ | grep '^Message:'
  echo
  sleep 5
done
```

Stop with `Ctrl+C` once the mounted-file value changes. The environment-variable section should still show the previous value. ConfigMap propagation is not instant, so wait for each Pod to receive the update before evaluating the result.

Verify every replica, including the projected file and the `..data` target:

```bash
for pod in $(kubectl get pods -n hello-typescript -l app=hello-ts-http -o name); do
  echo "===== $pod ====="
  kubectl exec "$pod" -n hello-typescript -c hello-ts -- sh -c '
    echo "Environment variable:"
    printenv APP_MESSAGE
    echo "Mounted file:"
    cat /config/APP_MESSAGE
    echo
    echo "ConfigMap directory:"
    readlink /config/..data
  '
  echo
done
```

Record the identities again and compare:

```bash
kubectl get pods -n hello-typescript -l app=hello-ts-http --sort-by=.metadata.name \
  -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid,CONTAINER_ID:.status.containerStatuses[0].containerID,RESTARTS:.status.containerStatuses[0].restartCount' \
  > /tmp/hello-ts-pods-after.txt

diff /tmp/hello-ts-pods-before.txt /tmp/hello-ts-pods-after.txt
```

No output and exit status `0` from `diff` confirm that the recorded identities and restart counts remained the same. The custom-columns command uses the application container at index zero, as defined by the current single-application-container manifest. If a Pod was independently replaced during the test, repeat the baseline and update experiment.

### 5. Refresh environment variables with a rolling restart

When you want `process.env` to receive the new configuration, restart the Deployment:

```bash
kubectl rollout restart deployment/hello-ts-deployment -n hello-typescript
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
```

The replacement Pods receive the current ConfigMap values at container startup. Both sections should agree again after the rollout and mounted-file propagation. Reconnect port forwarding if the selected Pod was replaced. Do not rebuild the image solely to change these values.

## Persistent storage and init container

The application uses `DATA_DIR=/data` to write its startup log to `/data/startup.log`. The PVC provides storage independent of the Pod lifecycle. The init container runs before each application container starts and prepares the mounted directory using:

```sh
chown 1000:1000 /data && chmod 775 /data
```

The application can run as its non-root Node.js user while writing to the mounted directory. Unlike `/data`, `/config` is a read-only projected configuration volume, not persistent writable application storage.

Inspect the claim and logs:

```bash
kubectl get pvc -n hello-typescript
kubectl describe pvc hello-ts-pvc -n hello-typescript
kubectl exec deployment/hello-ts-deployment -n hello-typescript -c hello-ts -- ls -l /data
kubectl exec deployment/hello-ts-deployment -n hello-typescript -c hello-ts -- cat /data/startup.log
```

To demonstrate persistence, inspect the startup log, perform a rolling restart and inspect it again after the rollout. Existing log entries should remain and additional startup entries should appear. The same PVC is reused; deleting the PVC or namespace is not part of routine restarts. This shared log is a learning example, not a substitute for a production logging system or backups.

## Validation results

The following results were observed during the local ARM64 macOS / Minikube exercises with this project:

| Exercise | Observed result |
| --- | --- |
| Deployment and health checks | Three ready Running Pods; successful rolling updates. |
| Docker environment configuration | `.env` values successfully injected using `--env-file`. |
| Docker bind mount | File changes appeared in the running application; read-only mount rejected writes. |
| ConfigMap generation and application | Three non-sensitive keys, successful server-side validation and apply. |
| Environment-variable update | New values displayed after a rolling restart without rebuilding image `1.0.2`. |
| ConfigMap volume integration | Image `1.0.3` read both startup environment variables and mounted files; write attempts to `/config` failed as expected. |
| Live ConfigMap update | All three replicas displayed the new mounted-file value and retained the original environment value. |
| Pod and container continuity | Before/after Pod names, UIDs, container IDs and restart counts matched; all restart counts remained `0`. |

During the final live-update experiment, `APP_MESSAGE` changed from `ConfigMap updated without rebuilding Docker image` to `Kubernetes ConfigMap updated without restarting Pods`. No rolling restart was performed during that experiment.

The projected configuration directory timestamps showed updates on the three replicas at 16:21:08, 16:21:27 and 16:21:43 UTC respectively: approximately 35 seconds from the earliest to the latest recorded projection. This was an observed spread between replicas, not the total time from applying the ConfigMap and not a guaranteed propagation interval.

## Daily operations

The namespace and deployed resources normally persist across `minikube stop` and `minikube start`, provided the cluster/profile and its backing storage are retained. There is no need to recreate the manifests every day.

| Operation | Standard command |
| --- | --- |
| List namespaces | `kubectl get namespaces` |
| View cluster workloads | `kubectl get all -A` |
| Check application resources | `kubectl get all -n hello-typescript` |
| Check PVC and ConfigMap | `kubectl get pvc,configmaps -n hello-typescript` |
| View Pods | `kubectl get pods -n hello-typescript -o wide` |
| Wait for rollout | `kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s` |
| Inspect Service endpoints | `kubectl get endpointslices -n hello-typescript -l kubernetes.io/service-name=hello-ts-service` |
| View application logs across replicas | `kubectl logs -n hello-typescript -l app=hello-ts-http -c hello-ts --prefix --tail=100` |
| Inspect namespace events | `kubectl get events -n hello-typescript --sort-by=.lastTimestamp` |
| View rollout history | `kubectl rollout history deployment/hello-ts-deployment -n hello-typescript` |
| Restart Pods | `kubectl rollout restart deployment/hello-ts-deployment -n hello-typescript` |
| View resource usage (metrics-server required) | `kubectl top pods -n hello-typescript` |

`kubectl get all` does not list every resource type; query PVCs and ConfigMaps explicitly. The application's `/logs` endpoint displays persistent startup logs, whereas `kubectl logs` shows the container's standard output/error streams.

### Local Minikube wrapper (optional)

The author's local working directory uses `mk.sh` and `alias.sh` to target profile `local-k8s`, with the `mk` alias pointing to `./mk.sh`. These scripts are excluded from Git and are not necessary for users of this repository.

For the author's existing local setup, run from the Kubernetes directory in Bash:

```bash
. alias.sh
mk status
mk kubectl -- get nodes
```

| Standard command | Author's local equivalent |
| --- | --- |
| `minikube -p local-k8s start` | `mk start` |
| `kubectl apply -f namespace.yaml` | `mk kubectl -- apply -f namespace.yaml` |
| `kubectl apply -f configmap.yaml` | `mk kubectl -- apply -f configmap.yaml` |
| `kubectl apply -f pvc.yaml` | `mk kubectl -- apply -f pvc.yaml` |
| `kubectl apply -f deployment.yaml` | `mk kubectl -- apply -f deployment.yaml` |
| `kubectl apply -f service.yaml` | `mk kubectl -- apply -f service.yaml` |
| `kubectl get all -n hello-typescript` | `mk kubectl -- get all -n hello-typescript` |
| `kubectl get pvc,configmaps -n hello-typescript` | `mk kubectl -- get pvc,configmaps -n hello-typescript` |
| `kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s` | `mk kubectl -- rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s` |
| `kubectl rollout restart deployment/hello-ts-deployment -n hello-typescript` | `mk kubectl -- rollout restart deployment/hello-ts-deployment -n hello-typescript` |
| `kubectl port-forward -n hello-typescript service/hello-ts-service 8080:80` | `mk kubectl -- port-forward -n hello-typescript service/hello-ts-service 8080:80` |
| `minikube -p local-k8s service hello-ts-service -n hello-typescript --url` | `mk service hello-ts-service -n hello-typescript --url` |
| `minikube -p local-k8s stop` | `mk stop` |

Run one equivalent command, not both. For any other standard `kubectl` example in this README, the author's equivalent is `mk kubectl --` followed by the same arguments. Users without the wrapper can use `minikube -p local-k8s kubectl --` followed by the arguments.

### Optional local port-forward supervisor

The author's local `port-forward.sh` waits for Deployment readiness, runs Service port forwarding in a background supervisor and retries if forwarding terminates during Pod replacement. It uses the author's custom Minikube installation (`MINIKUBE_DIR`, default `$HOME/Development/minikube-docker`) and is not part of the tracked repository.

For the existing local setup only, after sourcing `alias.sh`:

```bash
port-forward start
port-forward status
port-forward-logs
# Ctrl+C stops the log viewer, not the supervisor.
port-forward restart
port-forward stop
```

These commands manage the local forwarding process, not the Kubernetes application. The supervisor may briefly lose connectivity during a rolling update before reconnecting. For a portable alternative, use the foreground `kubectl port-forward` command in the quick start.

### Scale replicas

```bash
kubectl scale deployment/hello-ts-deployment -n hello-typescript --replicas=3
# Author's local equivalent:
# mk kubectl -- scale deployment/hello-ts-deployment -n hello-typescript --replicas=3
```

The manifest already declares three replicas. Edit `spec.replicas` and apply the manifest to change the desired count permanently. Consider the PVC's access mode when scaling beyond a single node.

### Update the application

For a new release, publish a distinct image tag to Docker Hub, change the application container's `image` field in `deployment.yaml`, and apply the updated manifest:

```bash
kubectl apply --dry-run=server -f deployment.yaml
kubectl apply -f deployment.yaml
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
```

Changing the Pod template automatically triggers a rollout. If the same image tag was deliberately republished, a rolling restart is needed to replace running containers. The supplied `Always` policy resolves the registry image when containers start; it does not continuously update running containers. Prefer distinct immutable release tags for reproducible deployments and rollback.

### Local image testing (Minikube)

If an image was built locally rather than published, load it into Minikube:

```bash
minikube -p local-k8s image load huachenlihx/hello-ts:1.0.3
minikube -p local-k8s image ls | grep hello-ts
```

Author's local equivalents: `mk image load huachenlihx/hello-ts:1.0.3` and `mk image ls | grep hello-ts`.

For local-only testing, set the application container's `imagePullPolicy` to `IfNotPresent` (or `Never` when explicitly requiring a preloaded image). The tracked manifest uses `Always` for the Docker Hub distribution workflow; preloading an image alone does not remove its registry dependency under `Always`.

### Roll back a Deployment

```bash
kubectl rollout history deployment/hello-ts-deployment -n hello-typescript
kubectl rollout undo deployment/hello-ts-deployment -n hello-typescript
kubectl rollout status deployment/hello-ts-deployment -n hello-typescript --timeout=180s
```

Use only when a suitable previous revision exists. Restore the intended manifest as well, so a subsequent `apply` does not undo the rollback. Deployment rollback does not roll back a separately updated ConfigMap or PVC data; restore configuration separately if needed. An older image may not support both configuration methods.

## Optional Docker smoke test

Run the image directly without Kubernetes:

```bash
docker pull huachenlihx/hello-ts:1.0.3
docker run --rm --name hello-ts-test \
  -e DATA_DIR=/tmp/hello-ts-data \
  -e APP_NAME='Hello TypeScript' \
  -e DEMO_MODE=docker \
  -e APP_MESSAGE='Running directly in Docker' \
  -p 127.0.0.1:8081:8080 \
  huachenlihx/hello-ts:1.0.3
```

Visit [http://localhost:8081/](http://localhost:8081/). The mounted-file section reports missing configuration files because `/config` has not been mounted. The explicit writable `DATA_DIR` avoids a possible permission error with a non-root application. Container-local data is temporary in this smoke test. Stop with `Ctrl+C`.

To test read-only mounted configuration without Kubernetes, create a local directory with three individual files (not a single `.env`):

```bash
mkdir -p config-demo
printf '%s' 'Hello from mounted files' > config-demo/APP_NAME
printf '%s' 'docker-file' > config-demo/DEMO_MODE
printf '%s' 'Learning file-based configuration' > config-demo/APP_MESSAGE

docker run --rm --name hello-ts-test \
  -e DATA_DIR=/tmp/hello-ts-data \
  -e APP_NAME='Hello TypeScript' \
  -e DEMO_MODE=docker \
  -e APP_MESSAGE='Running directly in Docker' \
  --mount "type=bind,source=$(pwd)/config-demo,target=/config,readonly" \
  -p 127.0.0.1:8081:8080 \
  huachenlihx/hello-ts:1.0.3
```

In another terminal, update `config-demo/APP_MESSAGE` and refresh the browser. Only the mounted-file message changes; the environment variable remains unchanged. A local non-sensitive `.env` can also be supplied using Docker's `--env-file=.env` instead of the three application `-e` options. Remove the temporary `config-demo/` directory when finished, or exclude it from Git.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `ImagePullBackOff` / `ErrImagePull` | Verify the tag, architecture, registry access, pull policy and image-pull credentials. |
| PVC `Pending` | Check `kubectl get storageclass`, `kubectl describe pvc hello-ts-pvc -n hello-typescript` and Pod scheduling events. |
| Init container fails | Inspect `kubectl logs POD_NAME -n hello-typescript -c init-volume-permissions`; verify the storage backend and permissions policy. |
| `EACCES: permission denied, mkdir './data'` in standalone Docker | Supply a writable `DATA_DIR`, such as `/tmp/hello-ts-data`. Kubernetes uses the PVC and init container. |
| Missing ConfigMap files or startup configuration | Verify `hello-ts-config` exists in the same namespace and inspect Deployment references and Pod events. |
| ConfigMap updated but environment variables unchanged | Expected; restart the Deployment to refresh environment variables. |
| Mounted file still has old values | Check propagation, mount path, absence of `subPath`, and whether the application reopens the file. |
| `Read-only file system` writing to `/config` | Expected; edit the ConfigMap rather than the projected files. |
| Temporarily more than three Pods | Old Pods may still be terminating during or just after a rolling update. |
| Browser unavailable after a rollout | Reconnect port forwarding or check the local supervisor and its log. |

## Private image access

If Docker Hub requires authentication, create the namespace first, configure an image-pull Secret in `hello-typescript`, and reference it under `spec.template.spec.imagePullSecrets` in `deployment.yaml`. Follow the [Kubernetes private registry guide](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/). Use a read-only registry credential where possible and never commit credentials to GitHub. A host-side `docker login` alone is not a portable way to authenticate Kubernetes image pulls.

## Cleanup

Stop foreground port forwarding or the Service tunnel with `Ctrl+C`. If using the author's local supervisor, stop it with `port-forward stop`.

To remove only the application Deployment and Service, preserving its configuration and storage claim:

```bash
kubectl delete -f service.yaml -f deployment.yaml
```

The ConfigMap and PVC remain. To redeploy, apply the Deployment and Service again.

**Destructive cleanup:** To remove the entire dedicated namespace and all namespaced resources inside it:

```bash
kubectl delete -f namespace.yaml
```

This includes the PVC, ConfigMap, Deployment history and any Secrets in the namespace. Persistent data may be deleted depending on the backing volume's reclaim policy. Back up important data before deleting storage or the namespace. Namespace deletion does not delete Docker Hub images.

For routine shutdown, stop the Minikube profile instead:

```bash
minikube -p local-k8s stop
# Author's local equivalent: mk stop
```

Stopping the cluster also pauses other workloads in that profile. Do not delete the profile for ordinary shutdown.

## References

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Persistent Volumes and PersistentVolumeClaims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Updating configuration via a ConfigMap](https://kubernetes.io/docs/tutorials/configuration/updating-configuration-via-a-configmap/)
- [kubectl create configmap](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_configmap/)
- [Minikube application access](https://minikube.sigs.k8s.io/docs/handbook/accessing/)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)

The author's detailed `KUBERNETES_CONFIGMAP_TUTORIAL.md` is maintained as a companion learning reference covering local Node.js configuration, Docker, ConfigMap generation, volume projection and actual validation results. The current repository ignore rules exclude Markdown learning notes other than this README; the tutorial is optional and not required to run the manifests.

## Author

Developed and maintained by Hua Chen ([GitHub](https://github.com/huachenlihx)).
