Auto-news loves [Kubernetes](https://kubernetes.io/) (`k8s`), to deploy [auto-news](https://github.com/finaldie/auto-news) backend on Kubernetes, we can do it via either [Helm](https://helm.sh/) or [ArgoCD](https://argo-cd.readthedocs.io/en/stable/). This page, we are focusing on [Helm](https://helm.sh/) path.

## Before Start
We assume that we already:
* Have the K8s environment and the client machine that can connect to and operate it (also `kubectl` installed)
* Have Created a Notion page and enabled `page connection` for auto-news backend (We need to notion page id and permission for the rest of the setup)

## Install Helm
Follow the [Helm installation guide](https://helm.sh/docs/intro/install/), and pick one of the installation methods for the environment.

After installation, from top directory of the [auto-news](https://github.com/finaldie/auto-news) project, run below command to update helm repos:
```bash
make helm-repo-update
``` 

## Installation Steps
### 1. Env file creation

```bash
make prepare-env
```

Now, we have the default env file at `build/.env`, fill the necessary environment vars same as [Installation via docker-compose](https://github.com/finaldie/auto-news/wiki/Docker-Installation#backend-create-environment-file)

Then, we create the env file only for `k8s`, here we won't save the confidential tokens/passwords into Docker image, instead, we will store them as [Kubernetes Secret](https://kubernetes.io/docs/concepts/configuration/secret/)
```bash
make k8s-env-create
```

### 2. Namespace Creation

Run the below command to create a namespace `auto-news`
```bash
make k8s-namespace-create
```

Verification:
```bash
❯ kubectl get namespace | grep auto-news
auto-news              Active   28h
```

### 3. Secret Creation

```bash
make k8s-secret-create
```

Verification:
```bash
❯ kubectl get secret -n auto-news | grep airflow-secrets
airflow-secrets                    Opaque               13     19h
```

### 4. Build Docker image (Optional)
Skip this if we don't want to build a customized image, the default image can be found on [Dockerhub](https://hub.docker.com/repository/docker/finaldie/auto-news/general).

If we still want to build a customized image and use it for the deployment, follow the below steps:

```bash
# Build docker image, replace <repo_and_imagename> and <x.y.z> accordingly
make k8s-docker-build repo=<repo_and_imagename> tag=<x.y.z>

# Push docker image to the registry (e.g. dockerhub)
docker login

# Replace <repo_and_imagename> and <x.y.z> accordingly
make k8s-docker-push repo=<repo_and_imagename> tag=<x.y.z>
```

After uploading the new image to the Registry, modify `repository` and `tag` in `helm/values.yaml`:
```yaml
airflow:
  images:
    airflow:
      repository: finaldie/auto-news
      tag: 0.9.2
```

### 5. Helm Install Auto-News Chart

```bash
make k8s-helm-install
```

### 6. Enable Airflow DAGs

```bash
make k8s-airflow-dags-enable
```

### 7. Verify Notion Inbox Page

If everything goes right, we will see the necessary sub-pages created, continue to set up the RSS list/Reddit list, and enjoy the peace of reading experience in the journey.

<img src="https://github.com/finaldie/auto-news/assets/1088543/bb72abf3-2675-4806-92a7-b885edc7a159" width="60%"/>


Any issues, feel free to drop one on [Open Issue](https://github.com/finaldie/auto-news/issues)

## Operations
### Kubernetes Port-Forwarding

| Service | Command |
| ---     | ---     |
| Airflow | kubectl port-forward service/auto-news-webserver 8080:8080 --namespace auto-news --address=0.0.0.0 |
| Milvus  | kubectl port-forward service/auto-news-milvus-attu -n auto-news 9100:3001 --address=0.0.0.0 |
| Adminer | kubectl port-forward service/auto-news-adminer -n auto-news 8070:8080 --address=0.0.0.0 |