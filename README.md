# Helm chart: REST API + async worker + Kafka on Kubernetes

A Helm chart that deploys an event-driven system to Kubernetes: a **FastAPI REST API** publishes events to **Kafka**, and an **async worker** consumes them. Zookeeper runs alongside Kafka.

It is the Kubernetes version of the Docker Compose stack in [Cluster-Compose](https://github.com/kwaark/Cluster-Compose). The application images are built and pushed to Docker Hub by GitHub Actions in the [api_rest](https://github.com/kwaark/api_rest) and [async_worker](https://github.com/kwaark/async_worker) repositories.

## What gets deployed

| Component      | Kind                    | Image                      | Exposure                         |
|----------------|-------------------------|----------------------------|----------------------------------|
| `api-rest`     | Deployment + Service    | `kwaark/api_rest:v1.0`     | NodePort, port 443 → container 8000 |
| `async-worker` | Deployment              | `kwaark/async_worker:v1.0` | Internal only                    |
| `kafka`        | Deployment + Service    | `bitnami/kafka:latest`     | ClusterIP, 9092                  |
| `zookeeper`    | Deployment + Service    | `bitnami/zookeeper:latest` | ClusterIP, 2181                  |

The API and the worker have CPU and memory **requests and limits** (100m / 128Mi requested, 1 CPU / 256Mi max by default), so the scheduler can place them correctly and one pod cannot starve the node. Both reach Kafka through its Service name (`kafka:9092`).

## Configuration

Image repositories and tags, replica counts, the API service type and port, service ports and container resources all come from [`values.yaml`](values.yaml). Override them per environment without touching the templates:

```bash
# deploy a new API version with 2 replicas
helm upgrade my-cluster . --set apiRest.image.tag=v1.1 --set apiRest.replicas=2

# or keep an environment's settings in a file
helm upgrade my-cluster . -f values-prod.yaml
```

| Key                           | Default               |
|-------------------------------|-----------------------|
| `apiRest.image.repository`    | `kwaark/api_rest`     |
| `apiRest.image.tag`           | `v1.0`                |
| `apiRest.replicas`            | `1`                   |
| `apiRest.service.type`        | `NodePort`            |
| `apiRest.service.port`        | `443`                 |
| `apiRest.resources`           | 100m/128Mi → 1/256Mi  |
| `asyncWorker.image.repository`| `kwaark/async_worker` |
| `asyncWorker.image.tag`       | `v1.0`                |
| `asyncWorker.replicas`        | `1`                   |
| `asyncWorker.resources`       | 100m/128Mi → 1/256Mi  |
| `kafka.image.repository`      | `bitnami/kafka`       |
| `kafka.image.tag`             | `latest`              |
| `kafka.service.port`          | `9092`                |
| `zookeeper.image.repository`  | `bitnami/zookeeper`   |
| `zookeeper.image.tag`         | `latest`              |
| `zookeeper.service.port`      | `2181`                |

```
templates/
├── api_rest.yaml               # API Deployment (resources, env)
├── api_rest-lb-service.yaml    # API Service (NodePort)
├── async_worker.yaml           # Worker Deployment
├── kafka.yaml                  # Kafka Deployment
├── kafka-service.yaml          # Kafka Service (ClusterIP)
├── zookeeper.yaml              # Zookeeper Deployment
└── zookeeper-service.yaml      # Zookeeper Service (ClusterIP)
```

## Requirements

- Kubernetes 1.19+ (tested on minikube 1.30+)
- Helm 3

## Install, upgrade, remove

```bash
git clone https://github.com/kwaark/HelmCluster-api-async-kafka.git
cd HelmCluster-api-async-kafka

helm install my-cluster .      # install
helm upgrade my-cluster .      # apply changes
helm uninstall my-cluster      # remove
```

Check that everything is running:

```bash
kubectl get pods,svc
```

## Calling the API

On minikube:

```bash
minikube service api-rest --url
curl <url>/health
curl "<url>/items/42?q=hello"          # publishes an event to Kafka
kubectl logs deploy/async-worker -f    # see the worker receive it
```

## Possible next steps

- Pin Kafka and Zookeeper to fixed versions instead of `latest`.
- Run Kafka as a StatefulSet with a PersistentVolume, and add readiness/liveness probes to every Deployment.

## Tech stack

Kubernetes · Helm · Kafka · Zookeeper · Docker · Python · FastAPI · Faust · GitHub Actions · Docker Hub
